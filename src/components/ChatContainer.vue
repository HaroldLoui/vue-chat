<script setup lang="ts">
import { ref, onMounted, watch } from 'vue';
import ChatMessages from './ChatMessages.vue';
import ChatInput from './ChatInput.vue';

interface Message {
  id: number;
  text: string;
  sender: 'me' | 'other';
  timestamp: string;
  avatar: string;
}

interface Contact {
  id: number;
  name: string;
  avatar: string;
  lastMessage: string;
  time: string;
  unread: number;
}

const props = defineProps<{
  messages: Message[];
  contacts: Contact[];
  selectedContact: number;
}>();

const emit = defineEmits<{
  (e: 'sendMessage', message: string): void;
}>();

const currentContact = ref<Contact | undefined>(undefined);

watch(() => props.selectedContact, () => {
  currentContact.value = props.contacts.find(c => c.id === props.selectedContact);
}, { immediate: true });
</script>

<template>
  <div class="chat-container">
    <!-- 聊天头部 -->
    <div class="chat-header">
      <div class="chat-header-info">
        <h3>{{ currentContact?.name }}</h3>
        <p>在线</p>
      </div>
      <div class="chat-header-icons">
        <span class="icon">...</span>
      </div>
    </div>
    
    <!-- 消息区域 -->
    <ChatMessages :messages="messages" />
    
    <!-- 输入区域 -->
    <ChatInput @send-message="(msg) => emit('sendMessage', msg)" />
  </div>
</template>

<style scoped>
.chat-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  background-color: #f0f0f0;
  height: 100vh;
  overflow: hidden;
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  background-color: #ffffff;
  border-bottom: 1px solid #e0e0e0;
  flex-shrink: 0; /* 防止头部被压缩 */
}

.chat-header-info h3 {
  margin: 0 0 4px 0;
  font-size: 16px;
}

.chat-header-info p {
  margin: 0;
  font-size: 12px;
  color: #666;
}
</style>