<template>
  <div class="archive-container">
    <h1>أرشيف التقارير الميدانية</h1>
    <table border="1">
      <thead>
        <tr>
          <th>التاريخ</th>
          <th>محتوى التقرير</th>
          <th>بصمة الأمان (Hash)</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="report in reports" :key="report.id">
          <td>{{ formatDate(report.created_at) }}</td>
          <td>{{ report.content ? report.content.substring(0, 50) : '' }}...</td>
          <td style="font-family: monospace;">{{ report.hash }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const reports = ref([]);


const formatDate = (dateString) => {
  if (!dateString) return 'غير محدد';
  const options = { year: 'numeric', month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit' };
  return new Date(dateString).toLocaleDateString('ar-EG', options);
};

onMounted(async () => {
  try {
   
    const response = await axios.get('http://127.0.0.1:8000/api/reports');
    reports.value = response.data;
  } catch (error) {
    alert("فشل جلب الأرشيف، تأكدي من عمل سيرفر Laravel");
  }
});
</script>

<style scoped>
.archive-container {
  padding: 20px;
  direction: rtl;
}
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}
th, td {
  padding: 15px;
  text-align: right;
  border-bottom: 1px;
  border: 1px solid #ddd;
}
th {
  background-color: #f4f4f4;
}
</style>