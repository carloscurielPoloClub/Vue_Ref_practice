<template>
  <div class="chat-wrapper">
    <div
      class="chat-messages"
      ref="messagesContainer"
    >
      <div
        v-for="(message, index) in messages"
        :key="index"
        class="chat-message"
      >
        <strong>{{ message.time }}</strong> - {{ message.text }}
      </div>
    </div>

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
</style>

<script setup lang="ts">
// TODO: importar lo que necesites de 'vue' (ref, onMounted, etc.)
import {ref, onMounted, nextTick} from 'vue';

 // TODO: array reactivo de mensajes
// const messages = ...
interface ChatMessage {
  text: string;
  time: string;
}

const messages = ref<ChatMessage[]>([]);
const currentMessage= ref<string>('');

const messageInput= ref<HTMLInputElement | null>(null);
const messagesContainer = ref<HTMLDivElement | null>(null);


onMounted(() => {
  messageInput.value?.focus();
});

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

  if (messages.value.length > 20) {
    messages.value = messages.value.slice(-20);
  }

  currentMessage.value = '';

  await nextTick();
  scrollToBottom();

  messageInput.value?.focus();
};

// TODO: mensaje actual del input

// const currentMessage = ...

// TODO: refs del DOM
// const messageInput = ...
// const messagesContainer = ...

// TODO: onMounted -> hacer focus en el input

// TODO: función sendMessage():
// - si currentMessage está vacío -> return
// - pushear al array de mensajes
// - limpiar currentMessage
// - hacer focus de nuevo en el input
// - hacer scroll hacia abajo del contenedor de mensajes (scrollTop = scrollHeight o scrollIntoView sobre el último mensaje)

// BONUS: puedes usar watch sobre messages para hacer el scroll automático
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
</style>
