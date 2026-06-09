<template>
  <div :class="{'dark': isDarkMode}" class="min-h-screen bg-gray-50 dark:bg-[#0f1117] transition-colors duration-300">
    <div class="flex font-sans text-gray-900 dark:text-gray-100">
      
      <aside class="hidden lg:flex w-72 bg-white dark:bg-[#161922] border-l border-gray-200 dark:border-gray-800 h-screen sticky top-0 p-6 flex-col">
<div class="flex items-center gap-3 mb-8 px-2">
  <svg viewBox="0 0 100 100" class="w-8 h-8 lg:w-10 lg:h-10 shrink-0">
    <path d="M50 0 L95 20 C95 50 70 80 50 95 C30 80 5 50 5 20 Z" fill="#2563eb" />
    <path d="M40 40 A15 15 0 0 1 60 60 M35 35 A25 25 0 0 1 65 65" stroke="white" stroke-width="6" fill="none" />
  </svg>
  <h2 class="text-lg lg:text-xl font-bold dark:text-white truncate">EchoShield</h2>
</div>
        <nav class="flex-grow space-y-2">
          <button v-for="tab in tabs" :key="tab.id" @click="currentTab = tab.id" :class="tabClass(tab.id)">
            {{ lang === 'ar' ? tab.nameAr : tab.nameEn }}
          </button>
        </nav>
      </aside>

      <main class="flex-1 pb-20 lg:pb-0"> 
        <header class="h-16 border-b border-gray-200 dark:border-gray-800 flex items-center justify-between px-6 lg:px-10">
          <h2 class="lg:hidden font-bold">EchoShield</h2>
          <!-- <div class="flex gap-4">
             <button @click="isDarkMode = !isDarkMode" class="p-2 rounded-lg bg-gray-100 dark:bg-gray-800 transition">
              {{ isDarkMode ? '☀️' : '🌙' }}
            </button>
          </div> -->
        </header>

        <div class="p-4 lg:p-8">
          <component :is="activeComponent" />
        </div>
      </main>

      <nav class="lg:hidden fixed bottom-0 left-0 right-0 bg-white dark:bg-[#161922] border-t border-gray-200 dark:border-gray-800 p-2 flex justify-around">
        <button v-for="tab in tabs" :key="tab.id" @click="currentTab = tab.id" class="p-2 flex flex-col items-center text-[10px]">
           <span :class="currentTab === tab.id ? 'text-blue-600' : 'text-gray-500'">{{ lang === 'ar' ? tab.nameAr : tab.nameEn }}</span>
        </button>
      </nav>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, provide } from 'vue';
import DashboardView from './views/DashboardView.vue';
import VaultView from './views/VaultView.vue';
import WorkspaceView from './views/WorkspaceView.vue';
import ClinicView from './views/ClinicView.vue';
import ArchiveView from './views/ArchiveView.vue'; 
import SettingsView from './views/SettingsView.vue';


const currentTab = ref('dashboard');
const isDarkMode = ref(true);
const lang = ref('ar');

provide('appConfig', { lang, isDarkMode });


const tabs = [
  { id: 'dashboard', nameAr: 'الرادار', nameEn: 'Radar' },
  { id: 'vault', nameAr: 'الخزنة', nameEn: 'Vault' },
  { id: 'verification', nameAr: 'التقارير', nameEn: 'Verify' },
  { id: 'clinic', nameAr: 'مراقب الرعاية', nameEn: 'Clinic' },
  { id: 'archive', nameAr: 'الأرشيف', nameEn: 'Archive' }, // العنصر الجديد
  { id: 'settings', nameAr: 'التحقق', nameEn: 'Security' }
];

const activeComponent = computed(() => {
  const comps = { 
    dashboard: DashboardView, 
    vault: VaultView, 
    verification: WorkspaceView,
    clinic: ClinicView,
    archive: ArchiveView, 
    settings: SettingsView 
  };
  return comps[currentTab.value];
});

const tabClass = (id) => `w-full text-right p-3 rounded-lg transition-all ${currentTab.value === id ? 'bg-blue-600 text-white shadow-lg' : 'dark:text-gray-400 hover:bg-gray-200 dark:hover:bg-gray-800'}`;
</script>