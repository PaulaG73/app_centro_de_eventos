<template>
  <div
    v-if="modelValue"
    class="modal__backdrop"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modal-info-titulo"
    @click.self="cerrar"
  >
    <div class="modal__caja">
      <h2 id="modal-info-titulo" class="modal__titulo">Centro de Eventos</h2>
      <p class="modal__texto">
        Esta mini-app forma parte de un ejercicio con Vue 3 (Composition API):
        manejo de eventos del DOM, modificadores (<code>.prevent</code>,
        <code>.stop</code>, <code>.passive</code>, <code>.once</code>,
        <code>.capture</code>), propagación y un registro de auditoría en tiempo
        real. Los datos mostrados son demostrativos.
      </p>
      <button type="button" class="modal__cerrar" @click="cerrar">
        Cerrar
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  modelValue: {
    type: Boolean,
    required: true,
  },
})

const emit = defineEmits(['update:modelValue'])

function cerrar () {
  emit('update:modelValue', false)
}
</script>

<style scoped>
.modal__backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 16px;
}

.modal__caja {
  background: #fff;
  border-radius: 10px;
  max-width: 420px;
  padding: 20px 22px;
  text-align: left;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.2);
}

.modal__titulo {
  margin: 0 0 12px;
  font-size: 1.15rem;
}

.modal__texto {
  margin: 0 0 18px;
  font-size: 0.95rem;
  line-height: 1.5;
  color: #444;
}

.modal__texto code {
  font-size: 0.85em;
  background: #f0f0f0;
  padding: 1px 4px;
  border-radius: 3px;
}

.modal__cerrar {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background: #2c3e50;
  color: #fff;
  cursor: pointer;
  font-size: 0.95rem;
}

.modal__cerrar:hover {
  background: #42b983;
}
</style>
