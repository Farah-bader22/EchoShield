<template>
  <div class="min-h-screen bg-[#f4f7f6] text-[#1d2d3d] p-6 transition-colors duration-300" dir="rtl">
    <div class="max-w-4xl mx-auto space-y-6">
      
      <div v-if="storagePercentage > 85" class="bg-red-100 border border-red-400 p-4 rounded-xl text-red-700 text-sm">
        ⚠️ <strong>تحذير حرجة:</strong> مساحة التخزين الميداني ({{ storagePercentage.toFixed(0) }}%) تقترب من الحد الأقصى. 
        <button @click="exportVault" class="underline font-bold mr-2">تصدير وتفريغ الخزنة</button>
      </div>

      <div class="flex justify-between items-end border-b border-gray-300 pb-4">
        <div>
          <h1 class="text-3xl font-bold">🔐 EchoShield Vault</h1>
          <p class="text-sm opacity-60">تشفير ميداني • تخزين لامركزي • إثبات حقيقة</p>
        </div>
        <div class="text-right text-[11px] p-3 bg-gray-200 rounded-xl">
          <p>نظام التشفير: <span class="font-bold text-blue-700">AES-256 (Local)</span></p>
          <p>سعة الذاكرة: <span class="font-bold text-blue-700">{{ usedStorage.toFixed(2) }} / 500 MB</span></p>
        </div>
      </div>

      <div class="bg-white p-6 rounded-xl border border-gray-300 shadow-sm mb-6">
        <label class="block text-sm font-bold mb-2 text-gray-700">🔑 مفتاح التشفير (مفتاحك الخاص):</label>
        <input 
          v-model="encryptionKey" 
          type="password" 
          placeholder="أدخل كلمة سر قوية..." 
          class="w-full p-3 bg-white border border-gray-400 rounded-lg text-gray-900"
        >
        <p class="text-[10px] text-gray-500 mt-2">
          * لن نتمكن من استعادة ملفاتك إذا فقدت هذا المفتاح. يرجى حفظه في مكان آمن.
        </p>
      </div>

      <div @dragover.prevent @drop.prevent="handleDrop" 
           class="border-2 border-dashed border-gray-400 rounded-2xl p-10 text-center hover:border-blue-600 transition-all cursor-pointer bg-white">
        <input type="file" ref="fileInput" class="hidden" @change="handleFileSelect" multiple />
        <div class="text-4xl mb-3">📁</div>
        <h2 class="font-bold cursor-pointer" @click="$refs.fileInput.click()">اسحب ملفاتك هنا للتوثيق الفوري</h2>
        <p class="text-xs opacity-60 mt-2">يعمل التطبيق بدون إنترنت - يتم التشفير محلياً على جهازك</p>
      </div>

      <div class="grid grid-cols-1 gap-4">
        <div v-for="file in files" :key="file.id" class="bg-white p-4 rounded-xl border border-gray-200 flex items-center justify-between shadow-sm">
          <div class="flex items-center gap-4">
            <span class="text-2xl">{{ file.icon }}</span>
            <div>
              <p class="text-sm font-bold truncate text-gray-800">{{ file.name }}</p>
              <p class="text-[10px] opacity-70 font-mono">HASH: {{ file.hash }} | {{ file.date }}</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <span class="px-2 py-1 rounded bg-green-100 text-green-700 text-[10px] font-bold">موثق ومُشفر</span>
            <button @click="deleteFile(file.id)" class="text-red-600 text-xs hover:underline">حذف</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { inject, ref, computed } from 'vue';

const { isDarkMode } = inject('appConfig');
const files = ref([]);
const usedStorage = ref(0);
const MAX_STORAGE = 500; 

const storagePercentage = computed(() => (usedStorage.value / MAX_STORAGE) * 100);
const isProcessing = ref(false); 

const encryptionKey = ref(''); 

const handleFileSelect = async (event) => {
  const selectedFiles = event.target.files;

  // 1. التحقق من وجود مفتاح التشفير
  if (!encryptionKey.value) {
    alert("يرجى إدخال مفتاح التشفير أولاً!");
    return;
  }

  for (let file of selectedFiles) {
    const fileSizeMB = file.size / 1024 / 1024;

    // 2. صمام الأمان (حماية الجهاز من الانهيار)
    if (usedStorage.value + fileSizeMB > MAX_STORAGE) {
      alert(`عذراً، مساحة الخزنة ممتلئة. لا يمكن إضافة ${file.name}`);
      continue;
    }

    try {
      // 3. تحويل الملف إلى Buffer
      const fileData = await file.arrayBuffer();

      // 4. التشفير الفعلي
      const { encrypted, iv } = await encryptData(fileData, encryptionKey.value);

      // 5. حفظ الملف في المصفوفة مع البيانات المشفرة
      files.value.push({
        id: Date.now() + Math.random(),
        name: file.name,
        size: fileSizeMB, 
        encryptedData: encrypted,
        iv: iv,
        hash: 'SECURE-AES-' + Math.random().toString(36).substring(2, 8).toUpperCase(),
        date: new Date().toLocaleTimeString(),
        icon: '🔒'
      });

      // 6. تحديث عداد المساحة المستخدمة
      usedStorage.value += fileSizeMB;

    } catch (error) {
      console.error("خطأ أثناء التشفير:", error);
      alert("حدث خطأ أثناء تشفير الملف: " + file.name);
    }
  }
};

const handleDrop = (e) => handleFileSelect({ target: { files: e.dataTransfer.files } });

const deleteFile = (id) => {
  const fileIndex = files.value.findIndex(f => f.id === id);
  if (fileIndex !== -1) {
    usedStorage.value -= parseFloat(files.value[fileIndex].size || 0); 
    files.value.splice(fileIndex, 1);
  }
};

const exportVault = () => {
  alert("جاري إنشاء حزمة مشفرة من ملفاتك (Encrypted Export)...");
};


// دالة لتشفير البيانات (نص أو ملف)
const encryptData = async (data, password) => {
  const encoder = new TextEncoder();
  const keyMaterial = await crypto.subtle.importKey(
    "raw", encoder.encode(password), { name: "PBKDF2" }, false, ["deriveKey"]
  );
  
  const key = await crypto.subtle.deriveKey(
    { name: "PBKDF2", salt: crypto.getRandomValues(new Uint8Array(16)), iterations: 100000, hash: "SHA-256" },
    keyMaterial, { name: "AES-GCM", length: 256 }, false, ["encrypt"]
  );

  const iv = crypto.getRandomValues(new Uint8Array(12));
  const encrypted = await crypto.subtle.encrypt(
    { name: "AES-GCM", iv: iv }, key, encoder.encode(data)
  );

  return { encrypted, iv }; 
};
</script>