<template>
  <article class="tarjeta" :class="{ 'tarjeta--favorita': esFavorita }">
    <header class="tarjeta__cabecera">
      <h3 class="tarjeta__titulo">{{ evento.nombre }}</h3>
      <button
        type="button"
        class="tarjeta__favorito"
        @click.stop="$emit('favorito', evento.id)"
      >
        Favorito
      </button>
    </header>
    <dl class="tarjeta__datos">
      <div><dt>Fecha</dt><dd>{{ evento.fecha }}</dd></div>
      <div><dt>Lugar</dt><dd>{{ evento.lugar }}</dd></div>
      <div><dt>Asistentes</dt><dd>{{ evento.numeroAsistentes }}</dd></div>
      <div><dt>Motivo</dt><dd>{{ evento.motivo }}</dd></div>
      <div><dt>Tipo</dt><dd>{{ evento.tipo }}</dd></div>
    </dl>
  </article>
</template>

<script setup>
defineProps({
  evento: {
    type: Object,
    required: true,
  },
  esFavorita: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['favorito'])
</script>

<style scoped>
.tarjeta {
  border: 1px solid #c5d5e4;
  border-radius: 8px;
  padding: 12px 14px;
  text-align: left;
  background: #fff;
  cursor: pointer;
  transition: box-shadow 0.15s ease;
}

.tarjeta:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.tarjeta--favorita {
  border-color: #42b983;
  box-shadow: 0 0 0 2px rgba(66, 185, 131, 0.25);
}

.tarjeta__cabecera {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 10px;
}

.tarjeta__titulo {
  margin: 0;
  font-size: 1rem;
  line-height: 1.3;
  flex: 1;
}

.tarjeta__favorito {
  flex-shrink: 0;
  padding: 6px 10px;
  font-size: 0.8rem;
  cursor: pointer;
  border: 1px solid #42b983;
  background: #f0faf5;
  color: #2c7a5b;
  border-radius: 4px;
}

.tarjeta__favorito:hover {
  background: #42b983;
  color: #fff;
}

.tarjeta__datos {
  margin: 0;
  display: grid;
  gap: 6px;
  font-size: 0.85rem;
}

.tarjeta__datos dt {
  margin: 0;
  font-weight: 600;
  color: #555;
}

.tarjeta__datos dd {
  margin: 0;
  color: #333;
}

.tarjeta__datos > div {
  display: grid;
  grid-template-columns: 100px 1fr;
  gap: 8px;
}
</style>
