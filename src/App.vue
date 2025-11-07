<template>
  <div id="app">
    <p v-if="displayName">Welcome, {{ displayName }}!</p>
    <h1>📚 Bookmark Manager</h1>

    <button v-if="session" @click="handleLogout" class="logout-button">
      Logout
    </button>

    <AuthForm v-if="currentView === 'auth'" @auth-success="handleAuthSuccess" />

    <div v-else>
      <BookmarkForm
        @added="handleOptimisticAdd"
        @error="handleOptimisticRevertAdd"
      />

      <hr />

      <section class="controls">
        <input
          v-model="filterText"
          placeholder="Filter by title or URL..."
          class="filter-input"
        />

        <label>
          Sort by:
          <select v-model="sortOrder">
            <option value="desc">Newest First (created_at DESC)</option>
            <option value="asc">Oldest First (created_at ASC)</option>
          </select>
        </label>
      </section>

      <p v-if="isLoading" class="feedback-message">Loading bookmarks...</p>
      <p v-if="fetchError" class="error-message">
        Error loading bookmarks: {{ fetchError }}
      </p>

      <BookmarkList
        v-else
        :bookmarks="filteredAndSortedBookmarks"
        @deleted="handleOptimisticDelete"
        @revertDelete="handleOptimisticRevertDelete"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { supabase } from './supabase';
import AuthForm from './components/AuthForm.vue';
import BookmarkForm from './components/BookmarkForm.vue';
import BookmarkList from './components/BookmarkList.vue';

// --- Auth State ---
const session = ref(null);
const currentView = ref('auth');
const displayName = ref('');

// --- Bookmark State ---
const bookmarks = ref([]);
const isLoading = ref(false);
const fetchError = ref(null);
const filterText = ref('');
const sortOrder = ref('desc');

// --- Auth Logic ---
const initializeAuth = async () => {
  const { data } = await supabase.auth.getSession();
  session.value = data.session;
  currentView.value = session.value ? 'app' : 'auth';
};

const handleAuthSuccess = async () => {
  await initializeAuth();

  const { data: userData } = await supabase.auth.getUser();
  const user = userData?.user;
  const displayNameFromMeta = user?.user_metadata?.display_name;

  if (!displayNameFromMeta || displayNameFromMeta.trim() === '') {
    alert('Your account is missing a display name. Please register again.');
    await supabase.auth.signOut();
    currentView.value = 'auth';
    return;
  }

  displayName.value = displayNameFromMeta;
  fetchBookmarks();
};

const handleLogout = async () => {
  await supabase.auth.signOut();
  session.value = null;
  currentView.value = 'auth';
};

// --- Bookmark Fetching ---
const fetchBookmarks = async () => {
  isLoading.value = true;
  fetchError.value = null;

  try {
    const { data, error } = await supabase
      .from('Bookmarks')
      .select('*')
      .order('created_at', { ascending: false });

    if (error) throw error;
    bookmarks.value = data || [];
  } catch (err) {
    fetchError.value = err.message;
  } finally {
    isLoading.value = false;
  }
};

onMounted(async () => {
  await initializeAuth();

  const { data: userData } = await supabase.auth.getUser();
  const user = userData?.user;
  const displayNameFromMeta = user?.user_metadata?.display_name;

  if (!user || !displayNameFromMeta || displayNameFromMeta.trim() === '') {
    await supabase.auth.signOut();
    currentView.value = 'auth';
    return;
  }

  displayName.value = displayNameFromMeta;
  fetchBookmarks();
});

// --- Filtering and Sorting ---
const filteredBookmarks = computed(() => {
  const filter = filterText.value.toLowerCase();
  if (!filter) return bookmarks.value;

  return bookmarks.value.filter(
    (b) =>
      b.title.toLowerCase().includes(filter) ||
      b.url.toLowerCase().includes(filter)
  );
});

const filteredAndSortedBookmarks = computed(() => {
  const sorted = [...filteredBookmarks.value];
  sorted.sort((a, b) => {
    const dateA = new Date(a.created_at).getTime();
    const dateB = new Date(b.created_at).getTime();
    return sortOrder.value === 'asc' ? dateA - dateB : dateB - dateA;
  });
  return sorted;
});

// --- Optimistic UI Handlers ---
const handleOptimisticAdd = (item) => {
  if (item.tempId && item.id) {
    const index = bookmarks.value.findIndex((b) => b.id === item.tempId);
    if (index !== -1) {
      bookmarks.value[index] = { ...item, isPending: false, id: item.id };
    }
  } else {
    bookmarks.value.unshift(item);
  }
};

const handleOptimisticRevertAdd = ({ tempId }) => {
  bookmarks.value = bookmarks.value.filter((b) => b.id !== tempId);
  alert('Form simulation: Add failed and was reverted.');
};

const handleOptimisticDelete = (id) => {
  bookmarks.value = bookmarks.value.filter((b) => b.id !== id);
};

const handleOptimisticRevertDelete = ({ id }) => {
  alert('Error: Delete failed and item was restored.');
  fetchBookmarks();
};
</script>

<style scoped>
.logout-button {
  float: right;
  margin-top: -2rem;
  background-color: #ef4444;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
}
</style>
