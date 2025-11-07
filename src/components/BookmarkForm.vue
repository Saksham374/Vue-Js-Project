<template>
  <form @submit.prevent="handleSubmit" class="bookmark-form">
    <h3>➕ Add New Bookmark</h3>

    <input
      v-model="newBookmark.title"
      placeholder="Title (Required)"
      type="text"
    />

    <input
      v-model="newBookmark.url"
      placeholder="URL (e.g., https://example.com)"
      type="text"
    />

    <button type="submit" :disabled="isSubmitting">
      {{ isSubmitting ? 'Adding...' : 'Add Bookmark' }}
    </button>

    <p v-if="clientError" class="error-message">⚠️ {{ clientError }}</p>
    <p v-if="submitError" class="error-message">
      ❌ Server Error: {{ submitError }}
    </p>
  </form>
</template>

<script setup>
import { reactive, ref } from 'vue';
import { supabase } from '../supabase';

const emit = defineEmits(['added', 'error']);

const newBookmark = reactive({
  title: '',
  url: '',
});

const isSubmitting = ref(false);
const clientError = ref(null);
const submitError = ref(null);

// --- Client-Side Validation ---
const isValidUrl = (url) => {
  try {
    const parsedUrl = new URL(url);
    return parsedUrl.protocol === 'http:' || parsedUrl.protocol === 'https:';
  } catch {
    return false;
  }
};

const validate = () => {
  clientError.value = null;

  if (!newBookmark.title.trim()) {
    clientError.value = 'Title is required.';
    return false;
  }

  if (!newBookmark.url.trim()) {
    clientError.value = 'URL is required.';
    return false;
  }

  if (!isValidUrl(newBookmark.url)) {
    clientError.value =
      'Please enter a valid URL, including http:// or https://.';
    return false;
  }

  return true;
};

// --- Submit Handler ---
const handleSubmit = async () => {
  if (!validate()) return;

  isSubmitting.value = true;
  submitError.value = null;

  const tempId = `temp-${Date.now()}`;
  const optimisticItem = {
    ...newBookmark,
    id: tempId,
    created_at: new Date().toISOString(),
    isPending: true,
  };

  emit('added', optimisticItem);

  try {
    const { data: userData } = await supabase.auth.getUser();
    const userId = userData?.user?.id;

    if (!userId) {
      throw new Error('User not authenticated');
    }

    const bookmarkToInsert = {
      title: newBookmark.title,
      url: newBookmark.url,
      user_id: userId,
    };

    const { data, error } = await supabase
      .from('Bookmarks')
      .insert(bookmarkToInsert)
      .select('id,created_at,title,url')
      .single();

    if (error) throw error;

    emit('added', { ...data, tempId });

    newBookmark.title = '';
    newBookmark.url = '';
  } catch (err) {
    emit('error', { tempId, message: err.message });
    submitError.value = err.message || 'Failed to save bookmark.';
  } finally {
    isSubmitting.value = false;
  }
};
</script>

<style scoped>
.bookmark-form {
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  margin-bottom: 20px;
  background-color: #f9f9f9;
}
.bookmark-form input {
  display: block;
  width: 100%;
  padding: 12px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
.bookmark-form button {
  padding: 10px 15px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}
.bookmark-form button:hover:not(:disabled) {
  background-color: #38a169;
}
.bookmark-form button:disabled {
  background-color: #a5d6a7;
  cursor: not-allowed;
}
.error-message {
  color: #d32f2f;
  margin-top: 10px;
  font-size: 0.9em;
  font-weight: 500;
}
</style>
