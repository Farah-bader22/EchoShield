<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 p-4 md:p-8 font-sans" dir="rtl">
    <div class="max-w-[1000px] mx-auto space-y-6">
      
    
      <header class="bg-white border border-slate-200 p-6 rounded-xl shadow-sm flex justify-between items-center">
        <div>
          <h1 class="text-xl font-bold text-slate-900 flex items-center gap-2">🛡️ نظام إدارة المخاطر الميدانية (F-REM)</h1>
          <p class="text-xs text-slate-500 mt-1">الرقم التعريفي للمهمة: #JOUR-2026-X | الحالة: نشط</p>
        </div>
        <div class="text-right border-r-2 border-green-500 pr-4">
          <p class="text-[10px] text-slate-400 uppercase font-bold">حالة الاتصال</p>
          <span class="text-green-600 font-mono text-sm font-bold">● متصل (Secure)</span>
        </div>
      </header>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        
      
        <section class="bg-white border border-slate-200 p-6 rounded-xl shadow-sm">
          <h2 class="text-sm font-bold mb-6 text-slate-700 uppercase tracking-wider">سجل تحديث الحالة الميدانية</h2>
          
          <div class="space-y-6">
            <div>
              <label class="text-xs font-bold block mb-3">مؤشر الإجهاد الميداني (Stress Level Index)</label>
              <input type="range" min="1" max="10" v-model="stressLevel" class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-blue-600">
              <div class="flex justify-between text-[10px] text-slate-400 mt-1">
                <span>استقرار (1)</span>
                <span class="font-bold text-slate-900">{{ stressLevel }} / 10</span>
                <span>خطر (10)</span>
              </div>
            </div>

            <div>
              <label class="text-xs font-bold block mb-3">توصيف الحالة اللوجستية</label>
              <select v-model="needsSupport" class="w-full bg-slate-50 border border-slate-300 p-3 rounded-lg text-xs font-medium">
                <option value="none">الميدان مستقر - لا حاجة لإسناد</option>
                <option value="medical">طلب إسناد طبي طارئ</option>
                <option value="logistics">طلب إخلاء لوجستي آمن</option>
                <option value="comm">ضعف في الاتصال - طلب إعادة توجيه</option>
              </select>
            </div>

            <button @click="submitReport" class="w-full py-3 bg-slate-900 hover:bg-slate-800 text-white rounded-lg text-xs font-bold transition-all uppercase tracking-widest">
              تأكيد وإرسال التقرير للمركز
            </button>
          </div>
        </section>

   
        <section class="bg-white border border-slate-200 p-6 rounded-xl shadow-sm space-y-6">
          <h2 class="text-sm font-bold text-slate-700 uppercase tracking-wider">بروتوكولات الطوارئ (Emergency Ops)</h2>
          
          <div class="p-4 bg-blue-50 border border-blue-100 rounded-lg text-xs text-blue-800">
            <strong>ملاحظة تقنية:</strong> في حال تجاوز مؤشر الإجهاد (8)، سيتم تفعيل التتبع اللحظي التلقائي وإبلاغ غرفة العمليات فوراً.
          </div>
          
          <div class="grid grid-cols-1 gap-3">
            <button @click="triggerProtocol('BREATHING')" class="p-4 border border-slate-200 rounded-lg text-center hover:bg-slate-50 transition font-bold text-xs flex items-center gap-2">
              🫁 بدء بروتوكول التنفس الميداني (Coherence Exercise)
            </button>
            <button @click="triggerProtocol('EMERGENCY')" class="p-4 border border-red-200 bg-red-50 text-red-700 rounded-lg text-center hover:bg-red-100 transition font-bold text-xs flex items-center gap-2 justify-center">
              ⚠️ طلب إخلاء ميداني فوري (Emergency Extraction)
            </button>
          </div>
        </section>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';

const stressLevel = ref(5);
const needsSupport = ref('none');

const submitReport = async () => {
  try {
    const response = await axios.post('http://127.0.0.1:8000/api/reports', {
      stressLevel: stressLevel.value,  
      needsSupport: needsSupport.value,  
      timestamp: new Date().toISOString()
    });
    
    alert("✅ تم إرسال التقرير بنجاح!");
  } catch (error) {
    console.error("خطأ:", error.response.data); 
  }
};
const triggerProtocol = (type) => {
  console.log("Protocol Executing:", type);
};
</script>