<script setup lang="ts">
const selectedFile = ref<File | null>(null);
const previewUrl = ref("");
const title = ref("");
const quantity = ref(9);
const fileInput = ref<HTMLInputElement | null>(null);

const proxies = computed(() =>
  selectedFile.value ? Array.from({ length: Math.min(36, Math.max(1, quantity.value)) }) : [],
);

const chooseImage = () => fileInput.value?.click();

const loadImage = (event: Event) => {
  const file = (event.target as HTMLInputElement).files?.[0];
  if (!file || !file.type.startsWith("image/")) return;

  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value);
  selectedFile.value = file;
  previewUrl.value = URL.createObjectURL(file);
};

const removeImage = () => {
  if (previewUrl.value) URL.revokeObjectURL(previewUrl.value);
  previewUrl.value = "";
  selectedFile.value = null;
  if (fileInput.value) fileInput.value.value = "";
};

const printProxies = () => {
  if (!selectedFile.value) return;
  window.print();
};

onUnmounted(removeImage);
</script>

<template>
  <main class="proxy-page">
    <nav class="project-topbar" aria-label="Navigazione ProxyStation">
      <a class="project-brand" href="/prj/"><span>&gt;</span>MatteoOS V33</a>
      <a class="project-home" href="/prj/">Tutti i progetti</a>
    </nav>

    <header class="proxy-heading">
      <p class="proxy-eyebrow">&gt; tabletop tools / print station</p>
      <h1>ProxyStation</h1>
      <p>
        Prepara un foglio di proxy stampabili: carica un’immagine, scegli quante copie
        vuoi e stampa il foglio o salvalo come PDF.
      </p>
    </header>

    <section class="proxy-workspace" aria-label="Crea un foglio proxy">
      <form class="proxy-controls" @submit.prevent="printProxies">
        <h2>Prepara le proxy</h2>
        <label class="proxy-label" for="proxy-title">Nome / etichetta</label>
        <input
          id="proxy-title"
          v-model="title"
          class="proxy-input"
          type="text"
          maxlength="80"
          placeholder="es. Nome della carta"
        />

        <span class="proxy-label">Immagine</span>
        <input
          ref="fileInput"
          class="proxy-file-input"
          type="file"
          accept="image/*"
          aria-label="Scegli un’immagine per le proxy"
          @change="loadImage"
        />
        <button class="proxy-upload" type="button" @click="chooseImage">
          {{ selectedFile ? "Sostituisci immagine" : "Carica immagine" }}
        </button>
        <span v-if="selectedFile" class="proxy-file-name">{{ selectedFile.name }}</span>

        <label class="proxy-label" for="proxy-quantity">Numero di copie</label>
        <input
          id="proxy-quantity"
          v-model.number="quantity"
          class="proxy-input"
          type="number"
          min="1"
          max="36"
        />

        <div class="proxy-actions">
          <button class="proxy-print" type="submit" :disabled="!selectedFile">
            Stampa / Salva PDF
          </button>
          <button v-if="selectedFile" class="proxy-remove" type="button" @click="removeImage">
            Rimuovi immagine
          </button>
        </div>
        <p class="proxy-help">
          Nel pannello di stampa scegli “Salva come PDF”. Il foglio usa formato A4 con nove
          proxy per pagina; le copie in più continuano sulle pagine successive.
        </p>
      </form>

      <aside class="proxy-preview-panel" aria-label="Anteprima della proxy">
        <div class="proxy-preview-card">
          <img v-if="previewUrl" :src="previewUrl" alt="Anteprima immagine della proxy" />
          <div v-else class="proxy-empty-image">L’immagine scelta apparirà qui</div>
          <strong>{{ title || "Nome della proxy" }}</strong>
          <small>ANTEPRIMA</small>
        </div>
      </aside>
    </section>

    <section v-if="proxies.length" class="proxy-print-sheet" aria-label="Foglio proxy">
      <article v-for="(_, index) in proxies" :key="index" class="proxy-print-card">
        <img :src="previewUrl" :alt="title || 'Proxy'" />
        <strong>{{ title || "Proxy" }}</strong>
      </article>
    </section>

    <footer class="proxy-footer">ProxyStation · MatteoOS project</footer>
  </main>
</template>
