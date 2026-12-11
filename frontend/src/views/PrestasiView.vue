<script setup>
import { ref, onMounted } from 'vue';
import api from '../services/api.js';

const prestasiList = ref([]);
const siswaList = ref([]);
const ekskulList = ref([]);
const isLoading = ref(false);

// State form sinkron 100% dengan nama kolom SQL tabel prestasi
const form = ref({
  nisn: '',
  id_ekskul: '',
  peringkat: ''
});

const loadAllData = async () => {
  isLoading.value = true;
  try {
    const [resPrestasi, resSiswa, resEkskul] = await Promise.all([
      api.get('/prestasi'),
      api.get('/master/siswa'),
      api.get('/ekskul')
    ]);
    prestasiList.value = resPrestasi.data.data;
    siswaList.value = resSiswa.data.data;
    ekskulList.value = resEkskul.data.data;

    if (siswaList.value.length > 0 && !form.value.nisn) {
      form.value.nisn = siswaList.value[0].nisn;
    }
    if (ekskulList.value.length > 0 && !form.value.id_ekskul) {
      form.value.id_ekskul = ekskulList.value[0].id_ekskul;
    }
  } catch (error) {
    alert('Gagal memuat data prestasi: ' + (error.response?.data?.message || error.message));
  } finally {
    isLoading.value = false;
  }
};

const savePrestasi = async () => {
  try {
    await api.post('/prestasi', form.value);
    alert('Data prestasi berhasil ditambahkan!');
    form.value.peringkat = '';
    await loadAllData();
  } catch (error) {
    alert(error.response?.data?.message || 'Gagal menyimpan data prestasi.');
  }
};

const removePrestasi = async (id, namaSiswa) => {
  if (!confirm(`Hapus data prestasi milik "${namaSiswa}"?`)) return;
  try {
    await api.delete(`/prestasi/${id}`);
    alert('Data prestasi berhasil dihapus.');
    await loadAllData();
  } catch (error) {
    alert(error.response?.data?.message || 'Gagal menghapus data prestasi.');
  }
};

onMounted(() => {
  loadAllData();
});
</script>

<template>
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <!-- Kolom Kiri: Form Input Prestasi -->
    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm h-fit">
      <h2 class="text-lg font-bold text-slate-800 mb-1">Catat Prestasi</h2>
      <p class="text-xs text-slate-500 mb-4">Input kejuaraan yang diraih siswa pada ekstrakurikuler.</p>

      <form @submit.prevent="savePrestasi" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Pilih Siswa</label>
          <select
            v-model="form.nisn"
            required
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-600"
          >
            <option v-for="s in siswaList" :key="s.nisn" :value="s.nisn">
              {{ s.nama_lengkap }} ({{ s.kelas }} - {{ s.kode_jurusan }})
            </option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Ekstrakurikuler</label>
          <select
            v-model="form.id_ekskul"
            required
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-600"
          >
            <option v-for="e in ekskulList" :key="e.id_ekskul" :value="e.id_ekskul">
              {{ e.nama_ekskul }}
            </option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Peringkat / Kejuaraan</label>
          <input
            v-model="form.peringkat"
            type="text"
            required
            maxlength="100"
            placeholder="Contoh: Juara 1 Lomba Web Design Tingkat Kota"
            class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-600"
          />
        </div>

        <button
          type="submit"
          class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-2.5 rounded-lg text-sm transition cursor-pointer"
        >
          Simpan Prestasi
        </button>
      </form>
    </div>

    <!-- Kolom Kanan: Tabel Daftar Prestasi -->
    <div class="lg:col-span-2 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
      <div class="p-5 border-b border-slate-200">
        <h2 class="text-lg font-bold text-slate-800">Daftar Prestasi Siswa</h2>
        <p class="text-xs text-slate-500">Data hasil relasi tabel prestasi, ekskul, dan siswa.</p>
      </div>

      <div v-if="isLoading" class="p-8 text-center text-slate-500 text-sm">
        Memuat data prestasi...
      </div>

      <div v-else class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-slate-100 border-b border-slate-200 text-xs uppercase text-slate-600 font-bold">
              <th class="py-3 px-4">Siswa</th>
              <th class="py-3 px-4">Ekstrakurikuler</th>
              <th class="py-3 px-4">Prestasi</th>
              <th class="py-3 px-4 text-center">Aksi</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200 text-sm">
            <tr v-for="item in prestasiList" :key="item.id_prestasi" class="hover:bg-slate-50">
              <td class="py-3 px-4">
                <div class="font-bold text-slate-800">{{ item.nama_lengkap }}</div>
                <div class="text-xs text-slate-500">{{ item.nisn }} • {{ item.kelas }}</div>
              </td>
              <td class="py-3 px-4 font-semibold text-blue-900">{{ item.nama_ekskul }}</td>
              <td class="py-3 px-4 text-slate-700">{{ item.peringkat }}</td>
              <td class="py-3 px-4 text-center">
                <button
                  @click="removePrestasi(item.id_prestasi, item.nama_lengkap)"
                  class="bg-red-100 hover:bg-red-200 text-red-700 font-semibold px-2.5 py-1 rounded text-xs transition cursor-pointer"
                >
                  Hapus
                </button>
              </td>
            </tr>
            <tr v-if="prestasiList.length === 0">
              <td colspan="4" class="py-8 text-center text-slate-400">Belum ada data prestasi tersimpan.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>
