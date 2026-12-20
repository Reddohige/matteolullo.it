<script setup lang="ts">
const proxyImages = ref<(File | null)[]>(Array(9).fill(null));
const previewUrls = ref<(string | null)[]>(Array(9).fill(null));
const isGenerating = ref(false);

const filledSlots = computed(() => proxyImages.value.filter(Boolean).length);
const canDownload = computed(() => filledSlots.value === 9 && !isGenerating.value);

const setProxyImage = (event: Event, index: number) => {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  if (!file || !file.type.startsWith("image/")) return;

  const previousUrl = previewUrls.value[index];
  if (previousUrl) URL.revokeObjectURL(previousUrl);

  proxyImages.value[index] = file;
  previewUrls.value[index] = URL.createObjectURL(file);
  input.value = "";
};

const removeProxyImage = (index: number) => {
  const previousUrl = previewUrls.value[index];
  if (previousUrl) URL.revokeObjectURL(previousUrl);
  proxyImages.value[index] = null;
  previewUrls.value[index] = null;
};

const loadImage = (source: string) =>
  new Promise<HTMLImageElement>((resolve, reject) => {
    const image = new Image();
    image.onload = () => resolve(image);
    image.onerror = () => reject(new Error("Impossibile leggere una delle immagini selezionate."));
    image.src = source;
  });

const imageAsJpeg = async (source: string) => {
  const image = await loadImage(source);
  const canvas = document.createElement("canvas");
  canvas.width = 756;
  canvas.height = 1056;

  const context = canvas.getContext("2d");
  if (!context) throw new Error("Il browser non riesce a preparare il PDF.");

  const targetRatio = canvas.width / canvas.height;
  const sourceRatio = image.naturalWidth / image.naturalHeight;
  let sourceX = 0;
  let sourceY = 0;
  let sourceWidth = image.naturalWidth;
  let sourceHeight = image.naturalHeight;

  if (sourceRatio > targetRatio) {
    sourceWidth = image.naturalHeight * targetRatio;
    sourceX = (image.naturalWidth - sourceWidth) / 2;
  } else {
    sourceHeight = image.naturalWidth / targetRatio;
    sourceY = (image.naturalHeight - sourceHeight) / 2;
  }

  context.fillStyle = "#ffffff";
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.drawImage(
    image,
    sourceX,
    sourceY,
    sourceWidth,
    sourceHeight,
    0,
    0,
    canvas.width,
    canvas.height,
  );

  const encoded = canvas.toDataURL("image/jpeg", 0.96).split(",")[1];
  const binary = atob(encoded);
  return Uint8Array.from(binary, (character) => character.charCodeAt(0));
};

const createPdf = async (jpegImages: Uint8Array[]) => {
  const encoder = new TextEncoder();
  const chunks: Uint8Array[] = [];
  const offsets = Array(14).fill(0) as number[];
  let byteLength = 0;

  const writeBytes = (bytes: Uint8Array) => {
    chunks.push(bytes);
    byteLength += bytes.length;
  };
  const writeText = (value: string) => writeBytes(encoder.encode(value));
  const writeObject = (index: number, body: string) => {
    offsets[index] = byteLength;
    writeText(`${index} 0 obj\n${body}\nendobj\n`);
  };

  writeText("%PDF-1.4\n");
  writeObject(1, "<< /Type /Catalog /Pages 2 0 R >>");
  writeObject(2, "<< /Type /Pages /Kids [3 0 R] /Count 1 >>");

  const imageResources = jpegImages.map((_, index) => `/Proxy${index + 1} ${index + 4} 0 R`).join(" ");
  writeObject(
    3,
    `<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595.2756 841.8898] /Resources << /XObject << ${imageResources} >> >> /Contents 13 0 R >>`,
  );

  for (const [index, bytes] of jpegImages.entries()) {
    offsets[index + 4] = byteLength;
    writeText(
      `${index + 4} 0 obj\n<< /Type /XObject /Subtype /Image /Width 756 /Height 1056 /ColorSpace /DeviceRGB /BitsPerComponent 8 /Filter /DCTDecode /Length ${bytes.length} >>\nstream\n`,
    );
    writeBytes(bytes);
    writeText("\nendstream\nendobj\n");
  }

  const mmToPoints = 72 / 25.4;
  const leftMargin = 10.5;
  const topMargin = 16.5;
  const cardWidth = 63;
  const cardHeight = 88;
  const drawingCommands = jpegImages
    .map((_, index) => {
      const column = index % 3;
      const row = Math.floor(index / 3);
      const x = (leftMargin + column * cardWidth) * mmToPoints;
      const y = (297 - topMargin - (row + 1) * cardHeight) * mmToPoints;
      const width = cardWidth * mmToPoints;
      const height = cardHeight * mmToPoints;
      return `q ${width.toFixed(3)} 0 0 ${height.toFixed(3)} ${x.toFixed(3)} ${y.toFixed(3)} cm /Proxy${index + 1} Do Q\n0.45 w 0.55 G ${x.toFixed(3)} ${y.toFixed(3)} ${width.toFixed(3)} ${height.toFixed(3)} re S\n`;
    })
    .join("");
  const contentBytes = encoder.encode(drawingCommands);

  offsets[13] = byteLength;
  writeText(`13 0 obj\n<< /Length ${contentBytes.length} >>\nstream\n`);
  writeBytes(contentBytes);
  writeText("endstream\nendobj\n");

  const xrefOffset = byteLength;
  writeText("xref\n0 14\n0000000000 65535 f \n");
  for (let index = 1; index < offsets.length; index += 1) {
    writeText(`${offsets[index].toString().padStart(10, "0")} 00000 n \n`);
  }
  writeText(`trailer\n<< /Size 14 /Root 1 0 R >>\nstartxref\n${xrefOffset}\n%%EOF`);

  return new Blob(chunks, { type: "application/pdf" });
};

const downloadPdf = async () => {
  if (!canDownload.value) return;

  isGenerating.value = true;
  try {
    const imageSources = previewUrls.value.filter((source): source is string => source !== null);
    const jpegImages = await Promise.all(imageSources.map(imageAsJpeg));
    const pdf = await createPdf(jpegImages);
    const downloadUrl = URL.createObjectURL(pdf);
    const anchor = document.createElement("a");
    anchor.href = downloadUrl;
    anchor.download = "proxystation-a4-9-proxy.pdf";
    anchor.click();
    window.setTimeout(() => URL.revokeObjectURL(downloadUrl), 1000);
  } catch (error) {
    window.alert(error instanceof Error ? error.message : "Non è stato possibile generare il PDF.");
  } finally {
    isGenerating.value = false;
  }
};

onUnmounted(() => {
  previewUrls.value.forEach((url) => {
    if (url) URL.revokeObjectURL(url);
  });
});
</script>

<template>
  <main class="proxy-page">
    <nav class="project-topbar" aria-label="Navigazione ProxyStation">
      <a class="project-brand" href="/prj/"><span>&gt;</span>MatteoOS V33</a>
      <a class="project-home" href="/prj/">Tutti i progetti</a>
    </nav>

    <header class="proxy-heading">
      <p class="proxy-eyebrow">&gt; tabletop tools / A4 cutting station</p>
      <h1>ProxyStation <span>A4 · V2.1</span></h1>
      <p>
        Nove proxy, una pagina A4, dimensioni reali. Prepara la griglia, scarica il PDF e
        rifinisci le carte con la stazione modulare.
      </p>
    </header>

    <section class="proxy-project-intro">
      <figure class="proxy-project-visual">
        <img
          src="/img/proxystation-a4-v2-1.png"
          alt="Anteprima della ProxyStation A4 V2.1: telaio modulare e guide di taglio verticali e orizzontali"
        />
        <figcaption>Ricostruzione V2.1 · telaio e guide riposizionabili</figcaption>
      </figure>
      <div class="proxy-project-copy">
        <p class="proxy-eyebrow">&gt; progetto</p>
        <h2>Una griglia precisa per preparare le proxy</h2>
        <p>
          ProxyStation è una stazione modulare da banco progettata per rifilare nove carte
          su un singolo foglio A4. Le guide si spostano sulle linee della griglia e
          accompagnano il taglio con una lama su un tappetino.
        </p>
        <p>
          La versione A4 V2.1 ricostruisce il progetto in OpenSCAD: quattro angoli e guide
          componibili, stampabili in parti per un piano fino a 180 × 180 mm. Il montaggio
          è a incastro e non richiede colla.
        </p>
        <a class="proxy-manual-link" href="/doc/Manuale_ProxyStation_A4_V2_1.pdf" target="_blank" rel="noreferrer">
          Apri il manuale PDF <span aria-hidden="true">↗</span>
        </a>
      </div>
    </section>

    <section class="proxy-spec-grid" aria-label="Specifiche ProxyStation">
      <article><strong>210 × 297 mm</strong><span>foglio A4</span></article>
      <article><strong>3 × 3</strong><span>griglia proxy</span></article>
      <article><strong>63 × 88 mm</strong><span>formato carta</span></article>
      <article><strong>3 mm</strong><span>spessore nominale</span></article>
    </section>

    <section class="proxy-builder" aria-labelledby="proxy-builder-title">
      <div class="proxy-builder-heading">
        <div>
          <p class="proxy-eyebrow">&gt; sheet builder</p>
          <h2 id="proxy-builder-title">Componi il foglio A4</h2>
          <p>Carica un’immagine in ciascuno slot. L’anteprima ritaglia al formato 63 × 88 mm.</p>
        </div>
        <span class="proxy-count">{{ filledSlots }} / 9 immagini</span>
      </div>

      <div class="proxy-slot-grid">
        <article v-for="index in 9" :key="index" class="proxy-slot">
          <label class="proxy-slot-image" :for="`proxy-upload-${index}`">
            <img
              v-if="previewUrls[index - 1]"
              :src="previewUrls[index - 1] || undefined"
              :alt="`Anteprima proxy ${index}`"
            />
            <span v-else class="proxy-slot-empty"><strong>+</strong>Carica immagine</span>
            <input
              :id="`proxy-upload-${index}`"
              class="proxy-file-input"
              type="file"
              accept="image/*"
              :aria-label="`Carica immagine proxy ${index}`"
              @change="setProxyImage($event, index - 1)"
            />
          </label>
          <span class="proxy-slot-number">PROXY {{ String(index).padStart(2, "0") }}</span>
          <button
            v-if="previewUrls[index - 1]"
            class="proxy-slot-remove"
            type="button"
            :aria-label="`Rimuovi immagine proxy ${index}`"
            @click="removeProxyImage(index - 1)"
          >
            Rimuovi
          </button>
        </article>
      </div>

      <div class="proxy-download-row">
        <p>
          Il PDF contiene una pagina A4 con nove immagini, ciascuna a misura reale. Per
          mantenere le dimensioni, stampa al 100% senza “adatta alla pagina”.
        </p>
        <button class="proxy-print" type="button" :disabled="!canDownload" @click="downloadPdf">
          {{ isGenerating ? "Creo il PDF…" : "Scarica PDF A4" }}
        </button>
      </div>
    </section>

    <aside class="proxy-project-note">
      <strong>Nota sulla V2.1</strong>
      <p>
        Questa versione è una ricostruzione parametrica da collaudare, non una replica
        binaria della V2 precedente. Le misure sono nominali: tolleranze di stampa, lama
        e carta possono influire sul risultato. Prima di stampare tutto, il manuale
        consiglia di provare gli incastri e verificare la griglia su carta al 100%.
      </p>
    </aside>

    <footer class="proxy-footer">ProxyStation A4 V2.1 · MatteoOS project</footer>
  </main>
</template>
