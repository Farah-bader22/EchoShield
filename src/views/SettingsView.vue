<template>
  <div class="min-h-screen bg-gray-50 text-gray-800 font-sans p-6">
    <header class="mb-8 flex justify-between items-end border-b-2 border-gray-200 pb-4">
      <div>
        <h1 class="text-3xl font-bold text-gray-900 tracking-tight">ECHOSHIELD | المركز الوطني للتحقق</h1>
        <p class="text-gray-500 mt-1 uppercase text-sm tracking-widest font-semibold">نظام إدارة المحتوى الموثوق - النسخة الرسمية</p>
      </div>
      <div class="text-right">
        <span class="inline-block bg-blue-100 text-blue-700 px-3 py-1 rounded text-xs font-bold uppercase">العمليات الميدانية</span>
      </div>
    </header>

    <div class="grid grid-cols-12 gap-6">
      
      <aside class="col-span-12 lg:col-span-4 bg-white rounded-lg border border-gray-300 shadow-sm overflow-hidden">
        <div class="p-4 bg-gray-100 border-b border-gray-300 font-bold text-gray-700 uppercase text-sm">البلاغات الواردة (تحت التدقيق)</div>
        <div class="divide-y divide-gray-200">
          <div v-for="report in reports" :key="report.id" 
               @click="selectReport(report)"
               :class="['p-4 cursor-pointer hover:bg-blue-50 transition', activeId === report.id ? 'bg-blue-100 border-l-4 border-blue-600' : '']">
            <div class="flex justify-between items-center mb-1">
              <span class="text-xs font-bold text-gray-400 font-mono">ID: {{ report.id }}</span>
              <span :class="['px-2 py-0.5 rounded text-[10px] font-bold', trustBadge(report.initialTrust)]">
                {{ report.initialTrust }}% موثوقية
              </span>
            </div>
            <p class="text-sm text-gray-700 line-clamp-2">{{ report.content }}</p>
          </div>
        </div>
      </aside>

      <main class="col-span-12 lg:col-span-5 bg-white p-6 rounded-lg border border-gray-300 shadow-sm">
        <div v-if="selectedReport">
          <div class="flex justify-between items-start mb-6">
            <h2 class="text-2xl font-bold text-gray-900">تحليل البلاغ رقم #{{ selectedReport.id }}</h2>
            <span class="bg-gray-200 text-gray-600 text-[10px] px-2 py-1 rounded font-mono">{{ selectedReport.hash }}</span>
          </div>
          
          <div class="bg-gray-50 border border-gray-200 p-6 rounded mb-6 italic text-gray-700">
            "{{ selectedReport.content }}"
          </div>

          <div class="grid grid-cols-2 gap-4 mb-8">
            <img :src="selectedReport.image" class="w-full h-32 object-cover rounded border border-gray-300" />
            <div class="flex flex-col justify-center items-center border border-gray-300 rounded bg-gray-50">
              <p class="text-xs text-gray-500 uppercase">المصدر الميداني</p>
              <p class="font-bold text-lg">{{ selectedReport.author }}</p>
            </div>
          </div>

          <div class="flex gap-4">
            <button @click="finalize('verified')" class="flex-1 py-3 bg-blue-700 text-white font-bold rounded hover:bg-blue-800 transition">اعتماد ونشر رسمي</button>
            <button @click="finalize('flagged')" class="flex-1 py-3 bg-red-600 text-white font-bold rounded hover:bg-red-700 transition">رفض (تضليل)</button>
          </div>
        </div>
        <div v-else class="h-64 flex items-center justify-center text-gray-400 italic">
          اختر بلاغاً من القائمة لبدء التدقيق الرسمي
        </div>
      </main>

      <aside class="col-span-12 lg:col-span-3 space-y-6">
        <div class="bg-white p-5 rounded-lg border border-gray-300 shadow-sm">
          <h3 class="text-xs font-bold text-gray-500 uppercase mb-3">مؤشر التحقق الآلي (AI)</h3>
          <div class="w-full bg-gray-200 h-3 rounded-full overflow-hidden">
            <div class="h-full bg-blue-600 transition-all" :style="{ width: selectedReport ? selectedReport.initialTrust + '%' : '0%' }"></div>
          </div>
        </div>
        
        <div class="bg-white p-5 rounded-lg border border-gray-300 shadow-sm">
          <h3 class="text-xs font-bold text-red-600 uppercase mb-3">تنبيهات التضارب</h3>
          <div v-if="selectedReport && selectedReport.conflicts.length" class="text-xs text-gray-600 space-y-2">
            <p v-for="c in selectedReport.conflicts" :key="c" class="bg-red-50 p-2 border-l-2 border-red-500">{{ c }}</p>
          </div>
          <p v-else class="text-xs text-gray-400">لا توجد تعارضات مع التقارير الجارية.</p>
        </div>
      </aside>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const activeId = ref(null);
const selectedReport = ref(null);

const reports = ref([
  { id: 101, content: "تجمعات لآليات ثقيلة عند المدخل الجنوبي للمدينة...", initialTrust: 88, author: "مراسل ميداني 1", hash: "A8F9-2K3L", image: "https://via.placeholder.com/200/ddd/555", conflicts: [] },
  { id: 102, content: "صوت انفجار في منطقة غير محددة، بانتظار التأكيد.", initialTrust: 35, author: "مجهول", hash: "B2C4-9P1M", image: "https://via.placeholder.com/200/ddd/555", conflicts: ["تقرير مخالف من مراسل آخر بنفس التوقيت يثبت الهدوء التام في المنطقة."] }
]);

const selectReport = (r) => { activeId.value = r.id; selectedReport.value = r; };
const trustBadge = (t) => t > 70 ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700';
const finalize = (s) => alert('تم إتمام الإجراء الرسمي: ' + s);
</script>