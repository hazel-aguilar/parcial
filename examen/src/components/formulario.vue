<template>
  <div class="container">
    <h2>Formulario de Registro</h2>

    <form @submit.prevent="handleSubmit" novalidate>
      <!-- Campo: Nombre -->
      <div class="form-group">
        <label for="nombre">Nombre:</label>
        <input
          id="nombre"
          type="text"
          v-model.trim="nombre"
          placeholder="Escribe tu nombre"
        />
        <p v-if="errores.nombre" class="error">{{ errores.nombre }}</p>
      </div>

      <!-- Campo: Dirección -->
      <div class="form-group">
        <label for="direccion">Dirección:</label>
        <input
          id="direccion"
          type="text"
          v-model.trim="direccion"
          placeholder="Escribe tu dirección"
        />
        <p v-if="errores.direccion" class="error">{{ errores.direccion }}</p>
      </div>

      <!-- Campo: Edad -->
      <div class="form-group">
        <label for="edad">Edad:</label>
        <input
          id="edad"
          type="number"
          v-model.number="edad"
          placeholder="Ingresa tu edad"
        />
        <p v-if="errores.edad" class="error">{{ errores.edad }}</p>
      </div>

      <!-- Botón -->
      <button type="submit">Registrar</button>
    </form>

    <!-- Resultado -->
    <div v-if="enviado" class="resultado">
      <h3>✅ Datos enviados correctamente:</h3>
      <ul>
        <li><strong>Nombre:</strong> {{ nombre }}</li>
        <li><strong>Dirección:</strong> {{ direccion }}</li>
        <li><strong>Edad:</strong> {{ edad }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// variables reactivas
const nombre = ref('')
const direccion = ref('')
const edad = ref(null)
const errores = ref({})
const enviado = ref(false)

// función de validación
const validar = () => {
  errores.value = {}

  if (!nombre.value) {
    errores.value.nombre = 'El nombre es obligatorio.'
  } else if (!/^[A-Za-zÁÉÍÓÚáéíóúÑñ ]+$/.test(nombre.value)) {
    errores.value.nombre = 'El nombre solo debe contener letras.'
  }

  if (!direccion.value) {
    errores.value.direccion = 'La dirección es obligatoria.'
  } else if (direccion.value.length < 5) {
    errores.value.direccion = 'Debe tener al menos 5 caracteres.'
  }

  if (edad.value === null || edad.value === '') {
    errores.value.edad = 'La edad es obligatoria.'
  } else if (!Number.isInteger(edad.value)) {
    errores.value.edad = 'Debe ser un número entero.'
  } else if (edad.value < 0 || edad.value > 120) {
    errores.value.edad = 'Debe estar entre 0 y 120 años.'
  }

  return Object.keys(errores.value).length === 0
}

// manejar envío
const handleSubmit = () => {
  if (validar()) {
    enviado.value = true
  } else {
    enviado.value = false
  }
}
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 2rem auto;
  padding: 1.5rem;
  border: 2px solid #ccc;
  border-radius: 10px;
  background-color: #fafafa;
}
h2 {
  text-align: center;
  color: #2c3e50;
}
.form-group {
  margin-bottom: 1rem;
}
label {
  font-weight: bold;
}
input {
  width: 100%;
  padding: 8px;
  margin-top: 4px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
button {
  width: 100%;
  padding: 10px;
  background-color: #0077cc;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}
button:hover {
  background-color: #005fa3;
}
.error {
  color: red;
  font-size: 0.85rem;
  margin-top: 4px;
}
.resultado {
  margin-top: 1.5rem;
  background-color: #e8f8e8;
  padding: 1rem;
  border-radius: 8px;
}
</style>