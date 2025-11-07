<template>
  <div class="auth-form">
    <h2>{{ isLogin ? 'Login' : 'Register' }}</h2>

    <form @submit.prevent="handleSubmit">
      <div>
        <label>Email:</label>
        <input v-model="email" type="email" required />
      </div>

      <div>
        <label>Password:</label>
        <input v-model="password" type="password" required />
      </div>

      <div v-if="!isLogin">
        <label>Display Name:</label>
        <input v-model="displayName" type="text" required />
      </div>

      <button type="submit">{{ isLogin ? 'Login' : 'Register' }}</button>
    </form>

    <p @click="toggleMode" class="toggle">
      {{
        isLogin
          ? "Don't have an account? Register"
          : 'Already have an account? Login'
      }}
    </p>

    <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
    <p v-if="successMessage" class="success">{{ successMessage }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { supabase } from '../supabase';

const emit = defineEmits(['auth-success']);

const email = ref('');
const password = ref('');
const displayName = ref('');
const isLogin = ref(true);
const errorMessage = ref('');
const successMessage = ref('');

const toggleMode = () => {
  isLogin.value = !isLogin.value;
  errorMessage.value = '';
  successMessage.value = '';
};

const handleSubmit = async () => {
  errorMessage.value = '';
  successMessage.value = '';

  if (isLogin.value) {
    const { data, error } = await supabase.auth.signInWithPassword({
      email: email.value,
      password: password.value,
    });

    if (error) {
      errorMessage.value = error.message;
    } else {
      emit('auth-success');
    }
  } else {
    const { data, error } = await supabase.auth.signUp({
      email: email.value,
      password: password.value,
      options: {
        data: {
          display_name: displayName.value,
        },
      },
    });

    if (error) {
      errorMessage.value = error.message;
    } else {
      successMessage.value = 'Registration successful!';
      isLogin.value = true;
    }
  }
};
</script>

<style scoped>
.auth-form {
  max-width: 400px;
  margin: auto;
  padding: 2rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  background-color: #f9f9f9;
}
.auth-form h2 {
  text-align: center;
}
.auth-form form {
  display: flex;
  flex-direction: column;
}
.auth-form input {
  margin-bottom: 1rem;
  padding: 0.5rem;
}
.auth-form button {
  padding: 0.5rem;
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 4px;
}
.toggle {
  margin-top: 1rem;
  text-align: center;
  color: #3b82f6;
  cursor: pointer;
}
.error {
  color: red;
  text-align: center;
  margin-top: 1rem;
}
.success {
  color: green;
  text-align: center;
  margin-top: 1rem;
}
</style>
