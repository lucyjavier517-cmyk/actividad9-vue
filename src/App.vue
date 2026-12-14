 <script setup>
import { ref } from 'vue'

const nombre = ref('')
const apellido = ref('')
const genero = ref('')
const carrera = ref('')
const registros = ref([])

function agregarRegistro() {
  if (!nombre.value.trim() || !apellido.value.trim() || !genero.value || !carrera.value) {
    alert('Por favor, completa todos los campos.')
    return
  }

  registros.value.push({
    id: Date.now(),
    nombre: nombre.value.trim(),
    apellido: apellido.value.trim(),
    genero: genero.value,
    carrera: carrera.value
  })

  nombre.value = ''
  apellido.value = ''
  genero.value = ''
  carrera.value = ''
}
</script>

<template>
  <main class="contenedor">
    <h1>Formulario de Registro</h1>
    <p class="descripcion">Completa tus datos para registrarte.</p>

    <form @submit.prevent="agregarRegistro">
      <label for="nombre">Nombre</label>
      <input
        id="nombre"
        v-model="nombre"
        type="text"
        placeholder="Escribe tu nombre"
      />

      <label for="apellido">Apellido</label>
      <input
        id="apellido"
        v-model="apellido"
        type="text"
        placeholder="Escribe tu apellido"
      />

      <label>Género</label>
      <div class="opciones">
        <label>
          <input type="radio" v-model="genero" value="Femenino" />
          Femenino
        </label>

        <label>
          <input type="radio" v-model="genero" value="Masculino" />
          Masculino
        </label>
      </div>

      <label for="carrera">Carrera</label>
      <select id="carrera" v-model="carrera">
        <option value="">Selecciona una carrera</option>
        <option>Ingeniería en Software</option>
        <option>Contabilidad</option>
        <option>Administración de Empresas</option>
        <option>Psicología</option>
        <option>Derecho</option>
      </select>

      <button type="submit">Agregar registro</button>
    </form>

    <section class="tabla">
      <h2>Registros agregados</h2>

      <p v-if="registros.length === 0">
        Todavía no hay registros.
      </p>

      <table v-else>
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Apellido</th>
            <th>Género</th>
            <th>Carrera</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="registro in registros" :key="registro.id">
            <td>{{ registro.nombre }}</td>
            <td>{{ registro.apellido }}</td>
            <td>{{ registro.genero }}</td>
            <td>{{ registro.carrera }}</td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f2f4f8;
}

.contenedor {
  max-width: 850px;
  margin: 40px auto;
  padding: 30px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

h1, h2 {
  color: #263b5e;
}

.descripcion {
  color: #666;
}

form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

form > label {
  font-weight: bold;
}

input[type="text"], select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.opciones {
  display: flex;
  gap: 25px;
}

.opciones label {
  display: flex;
  align-items: center;
  gap: 6px;
}

button {
  margin-top: 10px;
  padding: 13px;
  border: none;
  border-radius: 6px;
  background: #315da8;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #24477f;
}

.tabla {
  margin-top: 35px;
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 12px;
  border: 1px solid #ddd;
  text-align: left;
}

th {
  background: #315da8;
  color: white;
}
</style>