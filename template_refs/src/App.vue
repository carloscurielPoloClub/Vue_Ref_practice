<template>
  <div class="chat-wrapper">
    <!-- 🔍 Buscador -->
    <ChatSearch
      v-model="searchTerm"
      :results-count="filteredMessages.length"
      @search="goToFirstMatch"
    />

    <!-- Lista de mensajes -->
    <div
      class="chat-messages"
      ref="messagesContainer"
    >
      <div
        v-for="(message, index) in filteredMessages"
        :key="index"
        class="chat-message"
        :ref="el => setMessageRef(el, index)"
      >
        <strong>{{ message.time }}</strong> -
        <span v-html="highlightMatch(message.text)"></span>
      </div>
    </div>

    <!-- Input de envío -->
    <div class="chat-input">
      <input
        type="text"
        placeholder="Escribe un mensaje..."
        ref="messageInput"
        v-model="currentMessage"
        @keyup.enter="sendMessage"
      />
      <button
        type="button"
        @click="sendMessage"
      >
        Enviar
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick, computed } from 'vue';
import type { ComponentPublicInstance } from 'vue';
import ChatSearch from './components/ChatSearch.vue';

interface ChatMessage {
  text: string;
  time: string;
}

const messages = ref<ChatMessage[]>([]);
const currentMessage = ref<string>('');
const searchTerm = ref<string>('');

// refs DOM
const messageInput = ref<HTMLInputElement | null>(null);
const messagesContainer = ref<HTMLDivElement | null>(null);

// refs de cada mensaje (para hacer scroll a uno concreto)
const messageRefs = ref<(HTMLElement | null)[]>([]);

onMounted(() => {
  messageInput.value?.focus();
});

// mensajes filtrados según el término de búsqueda
const filteredMessages = computed<ChatMessage[]>(() => {
  const term = searchTerm.value.trim().toLowerCase();
  if (!term) return messages.value;
  return messages.value.filter((m) =>
    m.text.toLowerCase().includes(term),
  );
});

// guardar la referencia de cada mensaje renderizado
const setMessageRef = (
  el: Element | ComponentPublicInstance | null,
  index: number,
) => {
  // Solo nos interesan elementos del DOM
  if (el instanceof HTMLElement || el === null) {
    messageRefs.value[index] = el;
  }
};

// resaltar coincidencias usando <mark>
const highlightMatch = (text: string): string => {
  const term = searchTerm.value.trim();
  if (!term) return text;

  // escapamos caracteres especiales para construir el regex
  const escaped = term.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const regex = new RegExp(`(${escaped})`, 'gi');

  return text.replace(regex, '<mark>$1</mark>');
};

const scrollToBottom = () => {
  const container = messagesContainer.value;
  if (!container) return;
  container.scrollTop = container.scrollHeight;
};

const sendMessage = async (): Promise<void> => {
  const text = currentMessage.value.trim();
  if (!text) return;

  const newMessage: ChatMessage = {
    text,
    time: new Date().toLocaleTimeString(),
  };

  messages.value.push(newMessage);

  // limitar a los últimos 20 mensajes
  if (messages.value.length > 20) {
    messages.value = messages.value.slice(-20);
  }

  currentMessage.value = '';

  await nextTick();
  scrollToBottom();
  messageInput.value?.focus();
};

// ir al primer resultado de búsqueda y hacer scroll hasta él
const goToFirstMatch = async (): Promise<void> => {
  const term = searchTerm.value.trim();
  if (!term) return;
  if (filteredMessages.value.length === 0) return;

  await nextTick(); // aseguramos DOM actualizado con los filtrados

  const firstMessageEl = messageRefs.value[0];
  if (firstMessageEl) {
    firstMessageEl.scrollIntoView({
      behavior: 'smooth',
      block: 'center',
    });
  }
};
</script>

<style scoped>
.chat-wrapper {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 8px;
  max-width: 400px;
}

.chat-messages {
  border: 1px solid #eee;
  border-radius: 6px;
  padding: 8px;
  height: 200px;
  overflow-y: auto;
  margin-bottom: 8px;
  font-size: 14px;
}

.chat-input {
  display: flex;
  gap: 8px;
}

.chat-input input {
  flex: 1;
}

.chat-message {
  margin-bottom: 4px;
}

mark {
  background: #ffe08a;
  padding: 0 2px;
}
</style>
