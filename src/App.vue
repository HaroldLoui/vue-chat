<script setup lang="ts">
import { ref } from "vue";
import Sidebar from './components/Sidebar.vue';
import ChatContainer from './components/ChatContainer.vue';

// 定义聊天数据结构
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

// Sidebar宽度
const sidebarWidth = ref<number>(300);

// 当前选中的联系人
const selectedContact = ref<number>(1);

// 联系人列表
const contacts = ref<Contact[]>([
  { id: 1, name: '张三', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=张三', lastMessage: '在吗？', time: '10:30', unread: 2 },
  { id: 2, name: '李四', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=李四', lastMessage: '好的，谢谢！', time: '昨天', unread: 0 },
  { id: 3, name: '王五', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=王五', lastMessage: '明天见', time: '昨天', unread: 0 },
  { id: 4, name: '工作群', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=群组', lastMessage: '张三: 好的', time: '前天', unread: 3 },
  { id: 5, name: '赵六', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=赵六', lastMessage: '这个项目怎么样？', time: '前天', unread: 0 },
]);

// 消息列表
const messages = ref<Message[]>([
  { id: 1, text: '你好，在吗？', sender: 'other', timestamp: '10:25', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=张三' },
  { id: 2, text: '在的，有什么可以帮助你的吗？', sender: 'me', timestamp: '10:26', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Me' },
  { id: 3, text: '我想咨询一下关于项目的事情', sender: 'other', timestamp: '10:27', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=张三' },
  { id: 4, text: '好的，请详细说说', sender: 'me', timestamp: '10:28', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Me' },
  { id: 5, text: '就是关于新功能的设计问题', sender: 'other', timestamp: '10:29', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=张三' },
  { id: 6, text: '明白了，这个我们可以详细讨论一下', sender: 'me', timestamp: '10:30', avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Me' },
]);

// 选择联系人
const selectContact = (contactId: number) => {
  selectedContact.value = contactId;
  // 在实际应用中，这里会加载该联系人的消息记录
};

// 发送消息
const sendMessage = (message: string) => {
  if (message.trim() === '') return;
  
  const newMessage: Message = {
    id: messages.value.length + 1,
    text: message,
    sender: 'me',
    timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
    avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Me'
  };
  
  messages.value.push(newMessage);
  
  // 更新联系人最后消息
  const contact = contacts.value.find(c => c.id === selectedContact.value);
  if (contact) {
    contact.lastMessage = '我: ' + newMessage.text;
    contact.time = '刚刚';
  }
};
</script>

<template>
  <div class="chat-app">
    <Sidebar 
      v-model:width="sidebarWidth"
      :contacts="contacts" 
      :selected-contact="selectedContact"
      @select-contact="selectContact"
    />
    <ChatContainer 
      :messages="messages"
      :contacts="contacts"
      :selected-contact="selectedContact"
      @send-message="sendMessage"
    />
  </div>
</template>

<style scoped>
.chat-app {
  display: flex;
  height: 100vh;
  background-color: #f0f0f0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
</style>