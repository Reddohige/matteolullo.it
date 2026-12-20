<script setup lang="ts">
const proxyImages = ref<Array<{ file: File; url: string }>>([]);
const proxyCountValue = ref(1);
const proxyCount = computed({
  get: () => proxyCountValue.value,
  set: (value: number) => {
    proxyCountValue.value = Math.max(1, Math.min(9, Math.round(Number(value) || 1)));
  },
});
const isGenerating = ref(false);
const isDragging = ref(false);
const fileInput = ref<HTMLInputElement | null>(null);

const outputImages = computed(() => {
  if (!proxyImages.value.length) return [];
  return Array.from(
    { length: proxyCount.value },
    (_, index) => proxyImages.value[index % proxyImages.value.length],
  );
});
const canDownload = computed(() => proxyImages.value.length > 0 && !isGenerating.value);

const addImages = (files: FileList | File[]) => {
  const wasEmpty = proxyImages.value.length === 0;
  const availableSlots = 9 - proxyImages.value.length;
  const imageFiles = Array.from(files)
    .filter((file) => file.type.startsWith("image/"))
    .slice(0, availableSlots);

  proxyImages.value.push(
    ...imageFiles.map((file) => ({ file, url: URL.createObjectURL(file) })),
  );

  if (wasEmpty && imageFiles.length) {
    proxyCount.value = imageFiles.length;
  }
};

const onFilesSelected = (event: Event) => {
  const input = event.target as HTMLInputElement;
  if (input.files) addImages(input.files);
  input.value = "";
};

const onDrop = (event: DragEvent) => {
  isDragging.value = false;
  if (event.dataTransfer?.files) addImages(event.dataTransfer.files);
};

const removeProxyImage = (index: number) => {
  URL.revokeObjectURL(proxyImages.value[index].url);
  proxyImages.value.splice(index, 1);
  if (!proxyImages.value.length) {
    proxyCount.value = 1;
  } else {
    proxyCount.value = Math.min(proxyCount.value, 9);
  }
};

const loadImage = (source: string) =>
  new Promise<HTMLImageElement>((resolve, reject) => {
    const image = new Image();
    image.onload = () => resolve(image);
    image.onerror = () =>
      reject(new Error("Impossibile leggere una delle immagini selezionate."));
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
  const contentObjectIndex = jpegImages.length + 4;
  const objectCount = jpegImages.length + 5;
  const offsets = Array(objectCount).fill(0) as number[];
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

  const imageResources = jpegImages
    .map((_, index) => `/Proxy${index + 1} ${index + 4} 0 R`)
    .join(" ");
  writeObject(
    3,
    `<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595.2756 841.8898] /Resources << /XObject << ${imageResources} >> >> /Contents ${contentObjectIndex} 0 R >>`,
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
      return `q ${width.toFixed(3)} 0 0 ${height.toFixed(3)} ${x.toFixed(3)} ${y.toFixed(3)} cm /Proxy${index + 1} Do Q\n`;
    })
    .join("");
  const gridLeft = leftMargin * mmToPoints;
  const gridRight = (leftMargin + 3 * cardWidth) * mmToPoints;
  const gridBottom = (297 - topMargin - 3 * cardHeight) * mmToPoints;
  const gridTop = (297 - topMargin) * mmToPoints;
  const cutGuides = [
    ...Array.from({ length: 4 }, (_, index) => {
      const x = (leftMargin + index * cardWidth) * mmToPoints;
      return `${x.toFixed(3)} ${gridBottom.toFixed(3)} m ${x.toFixed(3)} ${gridTop.toFixed(3)} l`;
    }),
    ...Array.from({ length: 4 }, (_, index) => {
      const y = (297 - topMargin - index * cardHeight) * mmToPoints;
      return `${gridLeft.toFixed(3)} ${y.toFixed(3)} m ${gridRight.toFixed(3)} ${y.toFixed(3)} l`;
    }),
  ].join("\n");
  const pageCommands = `${drawingCommands}0.45 w 0.55 G\n${cutGuides}\nS\n`;
  const contentBytes = encoder.encode(pageCommands);

  offsets[contentObjectIndex] = byteLength;
  writeText(
    `${contentObjectIndex} 0 obj\n<< /Length ${contentBytes.length} >>\nstream\n`,
  );
  writeBytes(contentBytes);
  writeText("endstream\nendobj\n");

  const xrefOffset = byteLength;
  writeText(`xref\n0 ${objectCount}\n0000000000 65535 f \n`);
  for (let index = 1; index < offsets.length; index += 1) {
    writeText(`${offsets[index].toString().padStart(10, "0")} 00000 n \n`);
  }
  writeText(
    `trailer\n<< /Size ${objectCount} /Root 1 0 R >>\nstartxref\n${xrefOffset}\n%%EOF`,
  );

  return new Blob(chunks, { type: "application/pdf" });
};

const downloadPdf = async () => {
  if (!canDownload.value) return;

  isGenerating.value = true;
  try {
    const imageSources = outputImages.value.map((proxy) => proxy.url);
    const jpegImages = await Promise.all(imageSources.map(imageAsJpeg));
    const pdf = await createPdf(jpegImages);
    const downloadUrl = URL.createObjectURL(pdf);
    const anchor = document.createElement("a");
    anchor.href = downloadUrl;
    anchor.download = `proxystation-a4-${proxyCount.value}-proxy${proxyCount.value === 1 ? "" : "e"}.pdf`;
    anchor.click();
    window.setTimeout(() => URL.revokeObjectURL(downloadUrl), 1000);
  } catch (error) {
    window.alert(
      error instanceof Error ? error.message : "Non è stato possibile generare il PDF.",
    );
  } finally {
    isGenerating.value = false;
  }
};

onUnmounted(() => {
  proxyImages.value.forEach((proxy) => URL.revokeObjectURL(proxy.url));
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
        Da una a nove proxy su A4, in dimensioni reali. Componi la griglia, scarica il PDF
        e rifinisci le carte con la stazione modulare.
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
          componibili, stampabili in parti per un piano fino a 180 × 180 mm. Il telaio
          assemblato misura 239 × 326 mm e la fessura nominale per la lama è di 1,4 mm. Il
          montaggio è a incastro e non richiede colla.
        </p>
        <a
          class="proxy-manual-link"
          href="/doc/Manuale_ProxyStation_A4_V2_1.pdf"
          target="_blank"
          rel="noreferrer"
        >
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
          <p>Trascina le immagini qui sotto o scegli i file dal dispositivo.</p>
        </div>
        <span class="proxy-count">{{ outputImages.length }} / 9 proxy</span>
      </div>

      <label
        class="proxy-dropzone"
        :class="{ 'is-dragging': isDragging }"
        @dragenter.prevent="isDragging = true"
        @dragover.prevent="isDragging = true"
        @dragleave.prevent="isDragging = false"
        @drop.prevent="onDrop"
      >
        <input
          ref="fileInput"
          class="proxy-file-input"
          type="file"
          accept="image/*"
          multiple
          aria-label="Scegli una o più immagini per le proxy"
          @change="onFilesSelected"
        />
        <span class="proxy-drop-icon">⇧</span>
        <strong>Trascina qui le immagini</strong>
        <span>oppure clicca per selezionarle · massimo 9 immagini diverse</span>
      </label>

      <div v-if="proxyImages.length" class="proxy-source-list">
        <article
          v-for="(proxy, index) in proxyImages"
          :key="proxy.url"
          class="proxy-source-item"
        >
          <img :src="proxy.url" :alt="`Immagine sorgente ${index + 1}`" />
          <span :title="proxy.file.name">{{ proxy.file.name }}</span>
          <button
            type="button"
            :aria-label="`Rimuovi ${proxy.file.name}`"
            @click="removeProxyImage(index)"
          >
            ×
          </button>
        </article>
      </div>

      <div class="proxy-quantity-row">
        <label for="proxy-count">Quante proxy vuoi nel PDF?</label>
        <input
          id="proxy-count"
          v-model.number="proxyCount"
          type="number"
          min="1"
          max="9"
        />
        <span>
          Se chiedi più copie delle immagini caricate, vengono ripetute in sequenza.
        </span>
      </div>

      <div
        v-if="outputImages.length"
        class="proxy-output-grid"
        aria-label="Anteprima delle proxy nel PDF"
      >
        <article v-for="(proxy, index) in outputImages" :key="index" class="proxy-slot">
          <img :src="proxy.url" :alt="`Anteprima proxy ${index + 1}`" />
          <span class="proxy-slot-number"
            >PROXY {{ String(index + 1).padStart(2, "0") }}</span
          >
        </article>
      </div>

      <div class="proxy-download-row">
        <p>
          Il PDF include tutte le guide di taglio della griglia 3 × 3. Le proxy occupano
          le prime celle e quelle non usate restano vuote. Ogni carta misura 63 × 88 mm;
          stampa al 100% senza “adatta alla pagina”.
        </p>
        <button
          class="proxy-print"
          type="button"
          :disabled="!canDownload"
          @click="downloadPdf"
        >
          {{ isGenerating ? "Creo il PDF…" : "Scarica PDF A4" }}
        </button>
      </div>
    </section>

    <aside class="proxy-project-note">
      <strong>Nota sulla V2.1</strong>
      <p>
        Questa versione è una ricostruzione parametrica da collaudare, non una replica
        binaria della V2 precedente. Le misure sono nominali: tolleranze di stampa, lama e
        carta possono influire sul risultato. Prima di stampare tutto, il manuale
        consiglia di provare gli incastri e verificare la griglia su carta al 100%.
      </p>
    </aside>

    <footer class="proxy-footer">ProxyStation A4 V2.1 · MatteoOS project</footer>
  </main>
</template>
