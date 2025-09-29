<script setup lang="ts">
import { ref } from 'vue';

interface Contact {
  id: number;
  name: string;
  avatar: string;
  lastMessage: string;
  time: string;
  unread: number;
}

const props = defineProps<{
  contacts: Contact[];
  selectedContact: number;
}>();

const emit = defineEmits<{
  (e: 'selectContact', contactId: number): void;
}>();

const sidebarWidth = defineModel<number>('width', { default: 300 });

// 拖拽相关
const isResizing = ref(false);
const startPos = ref({ x: 0, width: 0 });

const startResizing = (e: MouseEvent) => {
  isResizing.value = true;
  startPos.value = {
    x: e.clientX,
    width: sidebarWidth.value
  };
  
  document.addEventListener('mousemove', resize);
  document.addEventListener('mouseup', stopResizing);
};

const resize = (e: MouseEvent) => {
  if (isResizing.value) {
    const dx = e.clientX - startPos.value.x;
    let newWidth = startPos.value.width + dx;
    
    // 限制宽度范围
    newWidth = Math.max(200, Math.min(500, newWidth));
    sidebarWidth.value = newWidth;
  }
};

const stopResizing = () => {
  isResizing.value = false;
  document.removeEventListener('mousemove', resize);
  document.removeEventListener('mouseup', stopResizing);
};

const selectContact = (contactId: number) => {
  emit('selectContact', contactId);
};
</script>

<template>
  <div class="sidebar" :style="{ width: sidebarWidth + 'px' }">
    <!-- 头部 -->
    <div class="sidebar-header">
      <div class="header-avatar">
        <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=Me" alt="我">
      </div>
      <div class="header-icons">
        <span class="icon">➕</span>
        <span class="icon">⚙️</span>
      </div>
    </div>
    
    <!-- 搜索框 -->
    <div class="search-box">
      <input type="text" placeholder="搜索">
    </div>
    
    <!-- 联系人列表 -->
    <div class="contacts-list">
      <div 
        v-for="contact in contacts" 
        :key="contact.id"
        :class="['contact-item', { active: contact.id === selectedContact }]"
        @click="selectContact(contact.id)"
      >
        <div class="avatar">
          <img :src="contact.avatar" :alt="contact.name">
          <div v-if="contact.unread > 0" class="unread-badge">{{ contact.unread }}</div>
        </div>
        <div class="contact-info">
          <h3>{{ contact.name }}</h3>
          <p>{{ contact.lastMessage }}</p>
        </div>
        <div class="contact-time">
          {{ contact.time }}
        </div>
      </div>
    </div>
    
    <!-- 拖拽手柄 -->
    <div class="resize-handle" @mousedown="startResizing"></div>
  </div>
</template>

<style scoped>
.sidebar {
  background-color: #343541;
  color: white;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #444;
  min-width: 200px;
  max-width: 500px;
  position: relative;
}

.sidebar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 15px;
  border-bottom: 1px solid #444;
}

.header-avatar img {
  width: 40px;
  height: 40px;
  border-radius: 5px;
  border: 1px solid #e0e0e0;
}

.header-icons .icon {
  margin-left: 15px;
  cursor: pointer;
}

.search-box {
  padding: 10px;
  box-sizing: border-box;
}

.search-box input {
  width: 100%;
  padding: 8px 12px;
  border-radius: 4px;
  border: none;
  background-color: #40414f;
  color: white;
  box-sizing: border-box;
}

.contacts-list {
  flex: 1;
  overflow-y: auto;
}

.contact-item {
  display: flex;
  align-items: center;
  padding: 12px 15px;
  cursor: pointer;
  border-bottom: 1px solid #444;
}

.contact-item:hover {
  background-color: #40414f;
}

.contact-item.active {
  background-color: #40414f;
}

.avatar {
  position: relative;
  margin-right: 12px;
}

.avatar img {
  width: 30px;
  height: 30px;
  border-radius: 50%;
}

.unread-badge {
  position: absolute;
  top: -5px;
  right: -5px;
  background-color: #ff4d4f;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
}

.contact-info {
  flex: 1;
  overflow: hidden;
}

.contact-info h3 {
  margin: 0 0 4px 0;
  font-size: 14px;
  font-weight: normal;
}

.contact-info p {
  margin: 0;
  font-size: 12px;
  color: #aaa;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.contact-time {
  font-size: 12px;
  color: #aaa;
}

.resize-handle {
  position: absolute;
  top: 0;
  right: 0;
  width: 1px;
  height: 100%;
  background-color: #444;
  cursor: col-resize;
  user-select: none;
}

.resize-handle:hover {
  background-color: #555;
}
</style>