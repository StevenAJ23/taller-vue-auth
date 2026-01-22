<!--
  Archivo: src/views/ForgotPasswordView.vue
  Propósito: Página de recuperación de contraseña (Reto C)
-->
<template>
  <div class="forgot-container">
    <div class="forgot-card">
      <h1>Recuperar Contraseña</h1>
      
      <div v-if="successMessage" class="success-message">
        {{ successMessage }}
      </div>

      <p class="description">
        Ingresa tu correo electrónico y te enviaremos instrucciones para restablecer tu contraseña.
      </p>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="email">Correo Electrónico</label>
          <input
            id="email"
            v-model="email"
            type="email"
            placeholder="correo@ejemplo.com"
            required
            :disabled="isLoading"
          />
        </div>

        <button type="submit" :disabled="isLoading" class="btn-primary">
          {{ isLoading ? 'Enviando...' : 'Enviar Instrucciones' }}
        </button>
      </form>

      <p class="back-link">
        <router-link to="/login">Volver al Login</router-link>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')
const isLoading = ref(false)
const successMessage = ref('')

const handleSubmit = () => {
  isLoading.value = true
  successMessage.value = ''
  
  // Simulamos una llamada al backend con un timeout
  setTimeout(() => {
    isLoading.value = false
    successMessage.value = `¡Listo! Si el correo ${email.value} existe en nuestra base de datos, recibirás un enlace de recuperación.`
    email.value = '' // Limpiar campo
  }, 1500)
}
</script>

<style scoped>
.forgot-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-color);
  padding: 20px;
}
.forgot-card {
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
}
h1 {
  text-align: center;
  margin-bottom: 16px;
  font-size: 24px;
  color: #333;
}
.description {
  color: var(--text-secondary);
  font-size: 14px;
  margin-bottom: 24px;
  text-align: center;
  line-height: 1.5;
}
.form-group {
  margin-bottom: 20px;
}
label {
  display: block;
  margin-bottom: 8px;
  color: var(--text-secondary);
  font-size: 14px;
  font-weight: 500;
}
input {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--border-color);
  border-radius: 4px;
  font-size: 16px;
  box-sizing: border-box;
  background-color: var(--bg-color);
  color: var(--text-color);
}
input:focus {
  outline: none;
  border-color: var(--primary-color);
}
.btn-primary {
  width: 100%;
  padding: 14px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
}
.btn-primary:hover {
  background-color: #45a049;
}
.success-message {
  background-color: #e8f5e9;
  color: #2e7d32;
  padding: 12px;
  border-radius: 4px;
  margin-bottom: 20px;
  font-size: 14px;
  text-align: center;
}
.back-link {
  text-align: center;
  margin-top: 20px;
  font-size: 14px;
}
.back-link a {
  color: #4CAF50;
  text-decoration: none;
}
.back-link a:hover {
  text-decoration: underline;
}
</style>
