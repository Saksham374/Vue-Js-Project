<template>
  <div class="bookmark-list-container">
    <h4>Your Bookmarks ({{ bookmarks.length }})</h4>
    <div class="bookmark-list">
      <BookmarkItem
        v-for="bookmark in bookmarks"
        :key="bookmark.id"
        :bookmark="bookmark"
        @deleted="(id) => $emit('deleted', id)"
        @revertDelete="(payload) => $emit('revertDelete', payload)"
      />

      <p v-if="!bookmarks.length" class="empty-state">
        No bookmarks found. Try adding one or adjusting your filter!
      </p>
    </div>
  </div>
</template>

<script setup>
import BookmarkItem from './BookmarkItem.vue';
// NOTE: You must also ensure BookmarkItem.vue exists in the same directory!

defineProps({
  bookmarks: {
    type: Array,
    required: true,
  },
});

// Re-emits the events from BookmarkItem up to App.vue
defineEmits(['deleted', 'revertDelete']);
</script>

<style scoped>
.bookmark-list-container {
  margin-top: 20px;
}
.bookmark-list {
  border: 1px solid #ddd;
  border-radius: 5px;
  min-height: 50px;
}
.empty-state {
  padding: 20px;
  text-align: center;
  color: #999;
}
h4 {
  margin-bottom: 5px;
}
</style>
