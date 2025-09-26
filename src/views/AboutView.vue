<<template>
  <h1>ejercicio 2</h1>

  <h2>Ingreso a Ingenieria en Sistemas</h2>
  <form action=""> 
    <label for="fisica">Física</label>
    <input type="number" id="fisica" v-model="fisica" min="0" max="10"><br>

    <label for="quimica">Química</label>
    <input type="number"  v-model="quimica" min="0" max="10"><br>

    <label for="matematica">Matemática</label>
    <input type="number"  v-model="matematica" min="0" max="10"><br>

    <input type="button" value="Registrar" @click="Registrar()">
  </form>


  <h2>Resultados de Intentos de Ingreso</h2>
  <div v-if="estudiantes === 0">
    <p>Aún no se han registrado intentos de ingreso. </p>
  </div>
  <ul v-else>
    <li v-for="(estudiante, index) in estudiantes" :key="index">
      Intento {{ estudiante,index + 1 }}: Notas (Fisica: {{ estudiante.fisica }}, Quimica: {{ estudiante.quimica }}, Matematica: {{ estudiante.matematica }}) - 
      
      <p v-if="estudiante.admitido">ADMITIDO </p>
      <p v-else>RECUPERAR </p>
    </li>
  </ul>

  <div v-if="estudiantes.length > 0">
    <h2>Estadísticas de Ingreso</h2>
    <p>Total de Intentos: {{ estudiantes}}</p>
    <p>Admitidos: {{ admitidos }} </p>
    <p>A Recuperar: {{ recupera }} </p>
  </div>
</template>

<script setup>  
import { ref} from 'vue';

var fisica = ref(0);
var quimica = ref(0);
var matematica = ref(0);

var estudiantes = ref([]);

var admitidos = ref(0);
var recupera = ref(0);


function Registrar() {
  const esAdmitido = fisica.value >= 7 && quimica.value >= 7 && matematica.value >= 7;

  const nuevoIntento = {
    fisica: fisica.value,
    quimica: quimica.value,
    matematica: matematica.value,
    admitido: esAdmitido 
  };

  estudiantes.value.push(nuevoIntento);

  if (esAdmitido) {
    admitidos.value++;
  } else {
    recupera.value++;
  }
  
  fisica.value = 0;
  quimica.value = 0;
  matematica.value = 0;
}

</script>
