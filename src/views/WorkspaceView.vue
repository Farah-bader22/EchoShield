<template>
  <div class="min-h-screen bg-gray-50 dark:bg-[#0f1117] p-6 transition-colors duration-300" dir="rtl">
    <div class="max-w-4xl mx-auto space-y-6">
      
      <!-- 1. شريط الأدوات الذكي -->
      <div class="flex justify-between items-center bg-white dark:bg-[#1c2128] p-4 rounded-xl border border-gray-200 dark:border-gray-700 shadow-sm">
        <h2 class="font-bold text-lg dark:text-white">المركز الميداني للتحرير</h2>
        <button @click="toggleShield" :class="[shieldOn ? 'bg-purple-600' : 'bg-gray-400', 'px-4 py-2 rounded-lg text-white text-xs font-bold transition']">
          {{ shieldOn ? '🛡️ الدرع البصري: فعال' : '🛡️ الدرع البصري: معطل' }}
        </button>
      </div>

     <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xl">
  <textarea 
    v-model="articleContent"
    class="w-full h-64 bg-transparent border-none focus:ring-0 text-lg p-2 text-gray-800 resize-none"
    placeholder="ابدأ التدوين الميداني أو اضغط على الميكروفون..."
  ></textarea>

  <div v-if="imageUrl" class="mt-2 mb-4 relative inline-block">
    <img :src="imageUrl" class="h-20 w-auto rounded-lg border border-gray-300 shadow-sm" alt="معاينة">
    <button @click="removeImage" class="absolute -top-2 -left-2 bg-red-500 text-white rounded-full p-1 text-xs">×</button>
  </div>

  <div class="mt-4 pt-4 border-t border-gray-100 flex justify-between items-center">
    <div :class="[isBiased ? 'text-orange-500' : 'text-green-500', 'text-xs font-bold']">
      {{ isBiased ? '⚠️ تنبيه: تم رصد لغة غير محايدة' : '✅ النص محايد واحترافي' }}
    </div>

    <div class="flex gap-4 items-center">
      <button @click="triggerFileInput" class="text-gray-500 hover:text-blue-600 text-xs flex items-center gap-1">
        🖼️ إرفاق صورة
      </button>
      <input type="file" ref="fileInput" @change="handleImageUpload" accept="image/*" class="hidden">

      <button @click="saveDraft" class="text-gray-400 hover:text-blue-600 text-xs font-bold">حفظ مسودة</button>
      
      <button @click="isRecording ? stopVoiceRecord() : startVoiceRecord()" 
              :class="[isRecording ? 'text-red-500' : 'text-gray-500', 'text-xs font-bold']">
        {{ isRecording ? '⏹️ إيقاف التسجيل' : '🎙️ تسجيل صوتي' }}
      </button>
    </div>
  </div>
</div>

      <!-- 3. منطقة الدرع البصري -->
      <div v-if="shieldOn" class="p-4 bg-gray-900 rounded-xl text-white text-xs flex items-center gap-3 animate-pulse border border-purple-500/30">
        <span>👁️ نظام الحماية: الدرع البصري يعمل الآن. الصور والوسائط الملحقة في هذا التقرير يتم تعتيمها لضمان ثباتك الانفعالي.</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, inject } from 'vue';
import axios from 'axios';

const fileInput = ref(null);
const imageFile = ref(null);
const imageUrl = ref(null);

const { isDarkMode } = inject('appConfig', { isDarkMode: ref(false) });
const articleContent = ref('');
const shieldOn = ref(true);
const isRecording = ref(false);

// متغيرات التسجيل الصوتي
let mediaRecorder = null;
let audioChunks = [];

// 1. بدء التسجيل
const startVoiceRecord = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    mediaRecorder = new MediaRecorder(stream);
    audioChunks = [];

    mediaRecorder.ondataavailable = (event) => audioChunks.push(event.data);
    
mediaRecorder.onstop = () => {
  const audioBlob = new Blob(audioChunks, { type: 'audio/wav' });
  
  // 1. تحميل الملف الصوتي تلقائياً للجهاز
  const url = URL.createObjectURL(audioBlob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `recording_${Date.now()}.wav`; 
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url); 
  
  // 2. تحديث التقرير في المتصفح
  articleContent.value += " [تم تسجيل وإرفاق ملف صوتي بنجاح] ";
  isRecording.value = false;
};

    mediaRecorder.start();
    isRecording.value = true;
  } catch (error) {
    alert("تعذر الوصول للميكروفون، تأكدي من السماح للمتصفح.");
  }
};

// 2. إيقاف التسجيل
const stopVoiceRecord = () => {
  if (mediaRecorder && isRecording.value) {
    mediaRecorder.stop();
  }
};

const handleImageUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    imageFile.value = file;
    imageUrl.value = URL.createObjectURL(file); // لعرض الصورة في المعاينة
  }
};

const triggerFileInput = () => fileInput.value.click();

// منطق التحيز
const isBiased = computed(() => {
  const biasWords = ['عاطفي', 'مروع', 'مجنون', 'تحيز'];
  return biasWords.some(word => articleContent.value.toLowerCase().includes(word));
});
const saveDraft = async () => {
  const formData = new FormData();
  formData.append('content', articleContent.value);
  formData.append('is_biased', isBiased.value ? 1 : 0);
  formData.append('shield_active', shieldOn.value ? 1 : 0);
  
  if (imageFile.value) {
    formData.append('image', imageFile.value); 
  }

  try {
    await axios.post('http://127.0.0.1:8000/api/reports', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    });
    alert("تم حفظ التقرير بنجاح");
  } catch (error) {
    alert("فشل الاتصال بالسيرفر");
  }
};
</script>