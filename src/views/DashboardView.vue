<template>
  <div class="min-h-screen bg-slate-50 p-4 md:p-8 transition-all duration-500" :class="{'bg-red-950': panicMode}">
    
    <header class="flex justify-between items-center mb-8 bg-white/90 backdrop-blur-sm p-4 rounded-2xl shadow-sm border border-slate-200">
      <div class="flex items-center gap-3">
        <div class="relative">
          <div class="w-3 h-3 rounded-full" :class="panicMode ? 'bg-red-500' : 'bg-green-500'"></div>
          <div class="absolute inset-0 w-3 h-3 rounded-full animate-ping" :class="panicMode ? 'bg-red-500' : 'bg-green-500'"></div>
        </div>
        <h1 class="text-xl font-bold text-slate-800">EchoShield <span class="font-light opacity-50">| Command Center</span></h1>
      </div>
      <button @click="togglePanicMode" class="px-6 py-2 rounded-xl font-bold transition-all transform hover:scale-105 active:scale-95"
        :class="panicMode ? 'bg-white text-red-600 animate-pulse' : 'bg-red-600 text-white'">
        {{ panicMode ? '🚨 EMERGENCY ACTIVE' : '🚨 PANIC MODE' }}
      </button>
    </header>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
      <MetricCard title="الخزنة المشفرة" :value="vaultCount" trend="+12%" icon="🔐" />
      <MetricCard title="الصحفيين في الميدان" :value="journalistsCount" trend="+2" icon="📡" />
      <MetricCard title="مؤشر التحيز (AI)" :value="biasIndex" trend="-2.1%" icon="⚖️" />
      <MetricCard title="الدرع البصري" :value="shieldStatus" trend="Active" icon="🛡️" />
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      
      <div class="lg:col-span-2 bg-white p-4 rounded-2xl shadow-sm border border-slate-200 h-[400px]">
        <h2 class="font-bold text-slate-800 mb-2">📍 خريطة الانتشار الميداني</h2>
        <div class="h-[340px] rounded-xl overflow-hidden border border-slate-100">
          <div id="map" class="w-full h-full bg-slate-100 flex items-center justify-center">
            [خريطة تفاعلية هنا - Leaflet Map]
          </div>
        </div>
      </div>

      <div class="space-y-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 h-64 overflow-y-auto">
          <h2 class="font-bold text-slate-800 mb-4">تنبيهات فورية</h2>
          <div v-for="alert in activeAlerts" :key="alert.id" class="p-3 mb-2 rounded-lg border-r-4 text-xs" :class="alert.color">
            {{ alert.msg }}
          </div>
        </div>
        
        <div class="bg-slate-900 text-white p-6 rounded-2xl shadow-xl">
          <h2 class="font-bold mb-2 text-sm">⚙️ حالة المزامنة اللامركزية</h2>
          <div class="text-4xl font-mono">{{ syncProgress }}%</div>
          <div class="w-full bg-slate-700 h-2 rounded-full mt-2">
            <div class="bg-blue-500 h-2 transition-all duration-1000" :style="{ width: syncProgress + '%' }"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, onMounted } from 'vue';
import MetricCard from '../components/MetricCard.vue';
import L from 'leaflet'; 
import 'leaflet/dist/leaflet.css'; 


const panicMode = ref(false);
const syncProgress = ref(98);
const vaultCount = ref("4,129");
const journalistsCount = ref(48);
const biasIndex = ref("18.5%");
const shieldStatus = ref("مُفعل");


const activeAlerts = ref([
  { id: 1, msg: "شارع الوحدة: حركة غير اعتيادية تم رصدها", color: "bg-red-50 border-red-500" },
  { id: 2, msg: "محيط المشفى: استقرار في الإشارة", color: "bg-yellow-50 border-yellow-500" }
]);


const initMap = () => {
 
  const map = L.map('map').setView([31.5017, 34.4668], 14);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: 'EchoShield Security'
  }).addTo(map);

  
  L.marker([31.5017, 34.4668]).addTo(map)
    .bindPopup('موقع الصحفي: شارع الوحدة')
    .openPopup();
};

const fetchData = async () => {
  try {
  
    console.log("Fetching real-time data from backend...");
  } catch (error) {
    console.error("Error connecting to server:", error);
  }
};


const togglePanicMode = () => {
  panicMode.value = !panicMode.value;
  if(panicMode.value) {
 
    console.warn("🚨 EMERGENCY: Clearing cache and locking storage...");
  }
};


onMounted(() => {
  fetchData();
  initMap();
});
</script>