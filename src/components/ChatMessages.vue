<script setup lang="ts">
import { onMounted, ref, watch, nextTick } from 'vue';

interface Message {
  id: number;
  text: string;
  sender: 'me' | 'other';
  timestamp: string;
  avatar: string;
}

const props = defineProps<{
  messages: Message[];
}>();

const messagesContainer = ref<HTMLElement | null>(null);

const scrollToBottom = () => {
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
  }
};

onMounted(() => {
  scrollToBottom();
});

// 当消息更新时也滚动到底部
watch(() => props.messages, () => {
  nextTick(() => {
    scrollToBottom();
  });
}, { deep: true });
</script>

<template>
  <div ref="messagesContainer" class="chat-messages">
    <div 
      v-for="message in messages" 
      :key="message.id"
      :class="['message', message.sender]"
    >
      <img :src="message.avatar" :alt="message.sender" class="avatar" width="50" height="50">
      <div class="message-content">
        <div class="text">{{ message.text }}</div>
        <div class="timestamp">{{ message.timestamp }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.chat-messages {
  flex: 1;
  padding: 20px 10px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  min-height: 200px;
  /* 隐藏滚动条但保持滚动功能 */
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE 10+ */
}

.chat-messages::-webkit-scrollbar {
  width: 0px;
  background: transparent; /* Chrome Safari */
}

/* 其他样式保持不变 */
.message {
  display: flex;
  margin-bottom: 15px;
  max-width: 70%;
}

.message.other {
  align-self: flex-start;
  margin-left: 5px; /* 减小"别人"消息与左边界的间距 */
}

.message.me {
  align-self: flex-end;
  flex-direction: row-reverse;
  margin-right: 5px; /* 减小"我"的消息与右边界的间距 */
}

.message .avatar {
  margin: 0 5px;
}

.message .avatar img {
  width: 30px;
  height: 30px;
  border-radius: 50%;
}

.message-content {
  display: flex;
  flex-direction: column;
}

.message.other .message-content {
  align-items: flex-start;
}

.message.me .message-content {
  align-items: flex-end;
}

.message .text {
  padding: 10px 15px;
  border-radius: 8px;
  word-wrap: break-word;
  max-width: 100%;
}

.message.other .text {
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
}

.message.me .text {
  background-color: #95ec69;
}

.timestamp {
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}
</style>