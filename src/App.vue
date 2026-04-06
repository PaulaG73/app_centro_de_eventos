<template>
  <div class="app">
    <header class="app__header">
      <h1 class="app__titulo">Centro de Eventos</h1>
      <p class="app__sub">
        Mini-app Vue 3 — eventos, modificadores y registro en vivo
      </p>
    </header>

    <main class="app__main">
      <!-- 1. Búsqueda -->
      <section class="bloque" aria-labelledby="busqueda-titulo">
        <h2 id="busqueda-titulo" class="bloque__titulo">Búsqueda</h2>
        <form class="busqueda" @submit.prevent="buscar">
          <label class="busqueda__label" for="consulta">Buscar eventos</label>
          <div class="busqueda__fila">
            <input
              id="consulta"
              v-model="consulta"
              type="search"
              class="busqueda__input"
              placeholder="Nombre, lugar, motivo o tipo…"
              autocomplete="off"
              @keyup.enter="buscar"
              @keydown.esc="limpiar"
            />
            <button type="submit" class="busqueda__btn">Buscar</button>
          </div>
        </form>
        <p v-if="mensajeBusqueda" class="busqueda__mensaje" role="status">
          {{ mensajeBusqueda }}
        </p>
        <ul v-else-if="eventosVisibles.length" class="busqueda__lista">
          <li
            v-for="e in eventosVisibles"
            :key="e.id"
            class="busqueda__item"
          >
            <strong>{{ e.nombre }}</strong> — {{ e.fecha }}, {{ e.lugar }}
            ({{ e.tipo }})
          </li>
        </ul>
      </section>

      <!-- 2. Tarjetas: captura + bubbling -->
      <section class="bloque" aria-labelledby="tarjetas-titulo">
        <h2 id="tarjetas-titulo" class="bloque__titulo">Eventos (tarjetas)</h2>
        <p class="bloque__hint">
          Clic en la tarjeta selecciona; “Favorito” usa
          <code>.stop</code>. El contenedor registra
          <code>@click.capture</code> antes que el clic en la tarjeta.
        </p>
        <section
          class="tarjetas"
          @click.capture="logCaptura"
        >
          <TarjetaComponent
            v-for="ev in eventos"
            :key="ev.id"
            :evento="ev"
            :es-favorita="favoritos.has(ev.id)"
            @click="seleccionarTarjeta(ev.id)"
            @favorito="marcarFavorito"
          />
        </section>
      </section>

      <!-- 3. Acción única -->
      <section class="bloque" aria-labelledby="tips-titulo">
        <h2 id="tips-titulo" class="bloque__titulo">Panel de acción única</h2>
        <button
          type="button"
          class="btn"
          :disabled="tipsYaMostrados"
          @click.once="mostrarTips"
        >
          {{ tipsYaMostrados ? 'Tips ya mostrados' : 'Mostrar tips' }}
        </button>
      </section>

      <!-- 4. Scroll pasivo -->
      <section class="bloque" aria-labelledby="scroll-titulo">
        <h2 id="scroll-titulo" class="bloque__titulo">Área con scroll pasivo</h2>
        <p class="scroll__indicador" aria-live="polite">
          Posición de scroll: <strong>{{ scrollPx }}px</strong>
        </p>
        <div
          class="scroll__caja"
          @scroll.passive="onScroll"
        >
          <p
            v-for="n in lineasScroll"
            :key="n"
            class="scroll__linea"
          >
            Línea de contenido {{ n }} — desplazá para actualizar el indicador
            (listener <code>passive</code>; no se usa
            <code>preventDefault()</code>).
          </p>
        </div>
      </section>

      <!-- 5. Enlace sin navegar -->
      <section class="bloque" aria-labelledby="info-titulo">
        <h2 id="info-titulo" class="bloque__titulo">Más información</h2>
        <a
          class="enlace"
          href="https://example.com"
          @click.prevent="abrirModalInfo"
        >
          Abrir información (no navega a example.com)
        </a>
      </section>

      <!-- 6. Registro -->
      <section class="bloque bloque--registro" aria-labelledby="registro-titulo">
        <div class="registro__cabecera">
          <h2 id="registro-titulo" class="bloque__titulo">Registro de eventos</h2>
          <button type="button" class="btn btn--sec" @click="limpiarRegistro">
            Limpiar registro
          </button>
        </div>
        <ol class="registro__lista" reversed>
          <li
            v-for="(entrada, i) in registroOrdenado"
            :key="`${registro.length - i}-${entrada}`"
            class="registro__item"
          >
            {{ entrada }}
          </li>
        </ol>
        <p v-if="!registro.length" class="registro__vacio">
          Aún no hay entradas. Interactuá con la app.
        </p>
      </section>
    </main>

    <ModalComponent v-model="modalAbierto" />
  </div>
</template>

<script setup>
import { computed, onUnmounted, ref } from 'vue'
import { eventos } from './eventos.js'
import TarjetaComponent from './components/TarjetaComponent.vue'
import ModalComponent from './components/ModalComponent.vue'

const REGISTRO_MAX = 20

const consulta = ref('')
const criterioActivo = ref('')
const favoritos = ref(new Set())
const tipsYaMostrados = ref(false)
const scrollPx = ref(0)
const modalAbierto = ref(false)
const registro = ref([])

let scrollLogTimer = null
const SCROLL_LOG_MS = 400

const lineasScroll = Array.from({ length: 24 }, (_, i) => i + 1)

const eventosVisibles = computed(() => {
  const q = criterioActivo.value.trim().toLowerCase()
  if (!q) {
    return []
  }
  return eventos.filter((e) => {
    const blob = [
      e.nombre,
      e.lugar,
      e.motivo,
      e.tipo,
      String(e.numeroAsistentes),
      e.fecha,
    ]
      .join(' ')
      .toLowerCase()
    return blob.includes(q)
  })
})

const mensajeBusqueda = computed(() => {
  const q = criterioActivo.value.trim()
  if (q === '') {
    return 'El criterio está vacío: escribí texto y usá Buscar o Enter. Escape limpia el campo.'
  }
  if (!eventosVisibles.value.length) {
    return 'No hay resultados para esa búsqueda.'
  }
  return null
})

const registroOrdenado = computed(() => [...registro.value].reverse())

function agregarRegistro (mensaje) {
  registro.value = [mensaje, ...registro.value].slice(0, REGISTRO_MAX)
}

function buscar () {
  const q = consulta.value.trim()
  criterioActivo.value = consulta.value
  if (q === '') {
    agregarRegistro('buscar (vacío): mostrá resultados al escribir y buscar')
  } else {
    agregarRegistro(`buscar: "${q}"`)
  }
}

function limpiar () {
  consulta.value = ''
  criterioActivo.value = ''
  agregarRegistro('limpiar (Escape)')
}

function logCaptura () {
  agregarRegistro('[captura] contenedor de tarjetas')
}

function seleccionarTarjeta (id) {
  agregarRegistro(`[burbuja] click tarjeta ${id}`)
}

function marcarFavorito (id) {
  const next = new Set(favoritos.value)
  if (next.has(id)) {
    next.delete(id)
    agregarRegistro(`favorito quitar ${id}`)
  } else {
    next.add(id)
    agregarRegistro(`favorito ${id}`)
  }
  favoritos.value = next
}

function mostrarTips () {
  tipsYaMostrados.value = true
  agregarRegistro(
    'tips: usa el registro para ver orden captura → burbuja al clic en tarjetas',
  )
}

function onScroll (e) {
  const top = Math.round(e.target.scrollTop)
  scrollPx.value = top
  if (scrollLogTimer != null) {
    return
  }
  scrollLogTimer = window.setTimeout(() => {
    agregarRegistro(`scroll: ${scrollPx.value}px`)
    scrollLogTimer = null
  }, SCROLL_LOG_MS)
}

function abrirModalInfo () {
  modalAbierto.value = true
  agregarRegistro('modal: abrir información (enlace .prevent)')
}

function limpiarRegistro () {
  registro.value = []
}

onUnmounted(() => {
  if (scrollLogTimer != null) {
    clearTimeout(scrollLogTimer)
  }
})
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}
</style>

<style scoped>
.app {
  max-width: 720px;
  margin: 0 auto;
  padding: 20px 16px 48px;
  text-align: left;
}

.app__header {
  text-align: center;
  margin-bottom: 28px;
}

.app__titulo {
  margin: 0 0 8px;
  font-size: 1.6rem;
}

.app__sub {
  margin: 0;
  color: #5a6c7d;
  font-size: 0.95rem;
}

.app__main {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.bloque {
  border: 1px solid #dce4ec;
  border-radius: 10px;
  padding: 16px 18px;
  background: #fafbfc;
}

.bloque__titulo {
  margin: 0 0 12px;
  font-size: 1.05rem;
}

.bloque__hint {
  margin: 0 0 12px;
  font-size: 0.85rem;
  color: #5a6c7d;
  line-height: 1.45;
}

.bloque__hint code {
  font-size: 0.8em;
  background: #eef2f6;
  padding: 1px 4px;
  border-radius: 3px;
}

.busqueda__label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 6px;
}

.busqueda__fila {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.busqueda__input {
  flex: 1;
  min-width: 200px;
  padding: 10px 12px;
  border: 1px solid #b8c5d0;
  border-radius: 6px;
  font-size: 1rem;
}

.busqueda__btn {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  background: #42b983;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
}

.busqueda__btn:hover {
  filter: brightness(1.05);
}

.busqueda__mensaje {
  margin: 14px 0 0;
  padding: 12px;
  background: #fff8e6;
  border-radius: 6px;
  border: 1px solid #e8d9a9;
}

.busqueda__lista {
  margin: 14px 0 0;
  padding-left: 1.2rem;
}

.busqueda__item {
  margin-bottom: 8px;
}

.tarjetas {
  display: grid;
  gap: 14px;
}

.btn {
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  background: #2c3e50;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
}

.btn:hover:not(:disabled) {
  background: #42b983;
}

.btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.btn--sec {
  background: #5a6c7d;
  font-size: 0.85rem;
  padding: 8px 14px;
}

.btn--sec:hover {
  background: #3d4a57;
}

.scroll__indicador {
  margin: 0 0 10px;
  font-size: 0.9rem;
}

.scroll__caja {
  overflow: auto;
  height: 200px;
  padding: 12px 14px;
  background: #fff;
  border: 1px solid #c5d5e4;
  border-radius: 8px;
}

.scroll__linea {
  margin: 0 0 10px;
  font-size: 0.85rem;
  line-height: 1.4;
  color: #444;
}

.scroll__linea code {
  font-size: 0.85em;
}

.enlace {
  color: #2980b9;
  font-weight: 600;
  text-decoration: underline;
  cursor: pointer;
}

.enlace:hover {
  color: #42b983;
}

.registro__cabecera {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 10px;
}

.registro__cabecera .bloque__titulo {
  margin: 0;
}

.registro__lista {
  margin: 0;
  padding-left: 1.4rem;
  max-height: 220px;
  overflow: auto;
  font-size: 0.85rem;
  line-height: 1.5;
}

.registro__item {
  margin-bottom: 6px;
}

.registro__vacio {
  margin: 8px 0 0;
  font-size: 0.9rem;
  color: #7a8794;
}

.bloque--registro {
  background: #f4f6f8;
}
</style>
