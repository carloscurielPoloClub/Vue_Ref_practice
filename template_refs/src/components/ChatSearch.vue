<template>
  <div class="chat-search">
    <input
      type="text"
      :value="modelValue"
      @input="onInput"
      @keyup.enter="emit('search')"
      placeholder="Buscar en los mensajes..."
    />

    <button type="button" @click="emit('search')">
      Buscar
    </button>

    <span v-if="modelValue" class="search-info">
      {{ resultsCount }} resultado<span v-if="resultsCount !== 1">s</span>
    </span>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  modelValue: string;
  resultsCount?: number;
}>();

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void;
  (e: 'search'): void;
}>();  //un emit declara qué eventos puede “emitir” (disparar) este componente, lanza eventos hacia el padre.

const onInput = (event: Event) => {
  const target = event.target as HTMLInputElement;
  emit('update:modelValue', target.value);
};
</script>

<style scoped>
.chat-search {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 8px;
}

.chat-search input {
  flex: 1;
}

.search-info {
  font-size: 12px;
  opacity: 0.7;
}
</style>
