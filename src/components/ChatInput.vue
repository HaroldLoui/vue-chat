<script setup lang="ts">
import {nextTick, ref} from 'vue';
import EmojiPicker from 'vue3-emoji-picker'
import VuePopper from "@kalimahapps/vue-popper";

const messageInput = ref<string>('');
const textareaRef = ref<HTMLTextAreaElement | null>(null);

const emit = defineEmits<{
  (e: 'sendMessage', message: string): void;
}>();

// 拖拽相关
const isResizing = ref(false);
const startPos = ref({y: 0, height: 0});

// emoji
const showEmojiPicker = ref(false);
const emojiButtonRef = ref<HTMLSpanElement | null>(null);

const startResizing = (e: MouseEvent) => {
  e.preventDefault();
  isResizing.value = true;
  const chatInputArea = e.currentTarget?.closest('.chat-input-area');
  if (chatInputArea) {
    const computedStyle = window.getComputedStyle(chatInputArea);
    const height = parseInt(computedStyle.height);
    startPos.value = {
      y: e.clientY,
      height: height
    };
  }

  document.addEventListener('mousemove', resize);
  document.addEventListener('mouseup', stopResizing);
};

const resize = (e: MouseEvent) => {
  if (!isResizing.value) return;

  const chatInputArea = document.querySelector('.chat-input-area');
  if (!chatInputArea) return;

  const dy = startPos.value.y - e.clientY; // 向上拖动增加高度
  let newHeight = startPos.value.height + dy;

  // 限制高度范围
  newHeight = Math.max(100, Math.min(400, newHeight));

  chatInputArea.style.height = newHeight + 'px';
};

const stopResizing = () => {
  isResizing.value = false;
  document.removeEventListener('mousemove', resize);
  document.removeEventListener('mouseup', stopResizing);
};

const sendMessage = () => {
  if (messageInput.value.trim() === '') return;

  emit('sendMessage', messageInput.value);
  messageInput.value = '';
};

const handleKeydown = (event: KeyboardEvent) => {
  if (event.key === 'Enter' && !event.shiftKey) {
    event.preventDefault();
    sendMessage();
  }
};

// 插入表情到光标位置
const insertEmoji = (emojiData: { i: string }) => {
  const emoji = emojiData.i;
  console.log(emoji);
  const textarea = textareaRef.value;
  console.log(emoji, emoji.length)
  if (!textarea) return;

  const start = textarea.selectionStart;
  const end = textarea.selectionEnd;
  console.log(start, end)

  // 在光标位置插入表情
  messageInput.value = messageInput.value.substring(0, start) +
      emoji +
      messageInput.value.substring(end);

  // 将光标移动到插入表情后的位置
  nextTick(() => {
    textarea.selectionStart = start + emoji.length;
    textarea.selectionEnd = start + emoji.length;
    textarea.focus();
  })

  showEmojiPicker.value = false;
};

</script>

<template>
  <div class="chat-input-area">
    <!-- 上方工具栏 -->
    <div class="input-tools">
      <VuePopper :hover="false" strategy="fixed" placement="top-start">
        <template #default>
          <span
              ref="emojiButtonRef"
              class="tool-icon"
          > 😊
          </span>
        </template>

        <template #content>
          <EmojiPicker :navive="true" @select="insertEmoji"/>
        </template>
      </VuePopper>

      <span class="tool-icon">📎</span>
    </div>

    <!-- 输入区域 -->
    <div class="input-container">
      <textarea
          ref="textareaRef"
          v-model="messageInput"
          placeholder="输入消息..."
          @keydown="handleKeydown"
      ></textarea>
      <button class="send-button" @click="sendMessage">发送</button>
    </div>

    <!-- 表情选择器 -->
    <div
        v-show="showEmojiPicker"
        class="emoji-picker-container"
        :style="{ top: emojiButtonRef ? emojiButtonRef.offsetTop + emojiButtonRef.offsetHeight + 'px' : '30px' }"
    >
      <EmojiPicker :navive="true" @select="insertEmoji"/>
    </div>

    <!-- 垂直拖拽手柄 -->
    <div class="resize-handle" @mousedown="startResizing"></div>
  </div>
</template>

<style scoped>
.chat-input-area {
  display: flex;
  flex-direction: column;
  padding: 10px;
  background-color: #ffffff;
  border-top: 1px solid #e0e0e0;
  height: 180px;
  position: relative;
}

.input-tools {
  display: flex;
  margin-bottom: 10px;
}

.tool-icon {
  font-size: 20px;
  margin-right: 10px;
  cursor: pointer;
}

.input-container {
  flex: 1;
  position: relative;
}

.input-container textarea {
  width: 100%;
  height: 100%;
  padding: 10px 15px;
  padding-right: 60px; /* 为发送按钮留出空间 */
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  outline: none;
  resize: none;
  box-sizing: border-box;
  font-family: inherit;
}

.send-button {
  position: absolute;
  right: 10px;
  bottom: 10px;
  padding: 6px 16px;
  background-color: #1aad19;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.send-button:hover {
  background-color: #179c16;
}

.emoji-picker-container {
  position: absolute;
  left: 10px;
  z-index: 1000;
}

.resize-handle {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 1px;
  background-color: #e0e0e0;
  cursor: row-resize;
  user-select: none;
}

.resize-handle:hover {
  background-color: #d0d0d0;
}
</style>