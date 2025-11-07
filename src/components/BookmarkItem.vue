<template>
  <div class="bookmark-item" :class="{ 'is-pending': bookmark.isPending }">
    <a :href="bookmark.url" target="_blank" class="bookmark-link">
      <span class="bookmark-title">{{ bookmark.title }}</span>
      <span class="bookmark-url">({{ bookmark.url }})</span>
    </a>

    <button @click="handleDelete" :disabled="isDeleting">
      {{ isDeleting ? 'Deleting...' : 'Delete' }}
    </button>

    <p v-if="deleteError" class="error-message">Error: {{ deleteError }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { supabase } from '../supabase';

const props = defineProps({
  bookmark: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(['deleted', 'revertDelete']);

const isDeleting = ref(false);
const deleteError = ref(null);

const handleDelete = async () => {
  if (!confirm(`Are you sure you want to delete "${props.bookmark.title}"?`))
    return;

  isDeleting.value = true;
  deleteError.value = null;

  emit('deleted', props.bookmark.id);

  try {
    const { error } = await supabase
      .from('bookmarks')
      .delete()
      .eq('id', props.bookmark.id);

    if (error) {
      throw error;
    }
  } catch (err) {
    emit('revertDelete', { id: props.bookmark.id, message: err.message });
    deleteError.value = 'Failed to delete. State reverted';
  } finally {
    isDeleting.value = false;
  }
};
</script>

<style scoped>
.bookmark-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 15px;
  border-bottom: 1px solid #eee;
  transition: opacity 0.3s;
}
.bookmark-item:last-child {
  border-bottom: none;
}
.bookmark-link {
  flex-grow: 1;
  text-decoration: none;
  color: #333;
}
.bookmark-title {
  font-weight: bold;
}
.bookmark-url {
  font-size: 0.9em;
  color: #666;
  margin-left: 8px;
}
button {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.is-pending {
  opacity: 0.5;
  background-color: #fffde7;
}
.error-message {
  color: #f44336;
  margin-left: 10px;
  font-size: 0.8em;
}
</style>
