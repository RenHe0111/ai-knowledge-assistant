<script setup lang="ts">
import { computed } from 'vue'
import { type Message } from '@/types/chat'
import { renderMarkdown } from '@/utils/markdown'

const props = defineProps<{ message: Message }>()
const emit = defineEmits<{
  (e: 'delete', id: number): void
  (e: 'retry', msg: Message): void
}>()

const safeHtml = computed(() =>
  props.message.role === 'assistant' ? renderMarkdown(props.message.content) : '',
)
</script>

<template>
  <li>
    <div class="details">
      <p class="role">{{ message.role }}</p>
      <p v-if="message.role === 'assistant'" class="content" v-html="safeHtml"></p>
      <p v-else class="content">{{ message.content }}</p>
      <button @click="emit('delete', message.id)">删除</button>
    </div>
    <div v-if="message.status">
      <p class="status">{{ message.status }}</p>
    </div>
    <div v-if="message.status === 'error'">
      <button @click="emit('retry', message)">重新发送</button>
    </div>
  </li>
</template>
