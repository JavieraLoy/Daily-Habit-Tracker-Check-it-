<script setup>
import { onMounted, ref, watch, computed } from 'vue';

const nuevoHabito = ref('');
const habitos = ref([]);

const agregarHabito = () => {
  if (nuevoHabito.value.trim() === '') return;
  
  habitos.value.push({
    id: Date.now(),
    texto: nuevoHabito.value,
    completado: false
  });
  
  nuevoHabito.value = ''; 
};

const eliminarHabito= (id)=>{
  habitos.value= habitos.value.filter(h=> h.id !== id);
};
const completados= computed(()=> habitos.value.filter(h=> h.completado).length);
const total= computed(()=> habitos.value.length);

watch(habitos, (nuevoValor)=>{
  localStorage.setItem('mis-habitos', JSON.stringify(nuevoValor));
}, {deep: true});

onMounted(()=>{
  const guardados= localStorage.getItem('mis-habitos');
  if(guardados){
    habitos.value= JSON.parse(guardados);
  }
});

const porcentaje= computed(()=>{
  return total.value > 0 ? Math.round((completados.value / total.value)* 100) : 0;
});
</script>

<template>
  <div class="app-container">
    <div class="card">
      <header>
        <h1>Habit Tracker 📝</h1>
        <p class="card-subtitle">Construye tu rutina, paso a paso.</p>
      </header>
      <section class="stats" v-if="total > 0 ">
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: porcentaje + '%' }"></div>
        </div>
        <p>Has completado <strong>{{ completados }}</strong> de <strong>{{ total }}</strong> hábitos hoy.</p>
      </section>
      
      <div class="input-group">
        <input 
          v-model="nuevoHabito" 
          @keyup.enter="agregarHabito"
          placeholder="Ej: Meditar 10 min"
        >
        <button @click="agregarHabito" class="btn-add">Añadir</button>
      </div>

      <ul class="habit-list">
        <li v-for="habito in habitos" :key="habito.id" class="habit-item">
          <label class="checkbox-container">
            <input type="checkbox" v-model="habito.completado">
            <span class="checkmark"></span>
          </label>
          <span :class="{'text-completed': habito.completado }" class="habit-text">
            {{ habito.texto }}
          </span>
          <button @click="eliminarHabito(habito.id)" class="btn-delete" title="Eliminar">🗑️</button>
        </li>
      </ul>
      <div v-if="total === 0" class="empty-state">
        🍃 No hay hábitos hoy. ¡Agrega uno arriba!
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f8fafc;
  padding: 20px;
  font-family: 'Inter', system-ui, sans-serif;
}
.card {
  background: #ffffff;
  width: 100%;
  max-width: 450px;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.05);
}
header h1 {
  margin-bottom: 1rem;
  font-size: 1.8rem;
  color: #213547;

}
.card-subtitle {
  color: #64748b;
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}
.stats { 
  margin-bottom: 1.5rem; 
}
.progress-bar {
  height: 8px;
  background: #f1f5f9;
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 8px;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #646cff, #4ade80);
  transition: width 0.4s ease;
}
.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 1.5rem;
}
input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  outline: none;
  transition: border-color 0.3s;
}
input:focus {
  border-color:#646cff;
}
.btn-add {
  background: #646cff;
  color: white;
  border: none;
  padding: 0 20px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}
.btn-add:hover { 
  background: #535bf2; 
}
.habit-item {
  display: flex;
  align-items: center;
  padding: 12px;
  border-bottom: 1px solid #f1f5f9;
}
.habit-item:hover { 
  background: #f8fafc; 
}
.habit-text {
  flex: 1;
  margin-left: 12px;
  color: #213547;
}
.text-completed {
  text-decoration: line-through;
  color: #94a3b8;
}
.btn-delete {
  background: transparent;
  border: none;
  cursor: pointer;
  opacity: 0.3;
  transition: opacity 0.2s;
}
.habit-item:hover .btn-delete { 
  opacity: 1; 
}


</style>

