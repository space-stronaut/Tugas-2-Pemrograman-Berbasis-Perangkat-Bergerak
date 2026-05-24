<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div id="container">
        <p class="subtitle">Prakiraan Suhu Per Jam</p>

        <p>
          <ion-button @click="ambilData" :disabled="loading">
            {{ loading ? 'Memuat...' : 'Ambil Data' }}
          </ion-button>
        </p>

        <div v-if="errorMsg" class="error-msg">{{ errorMsg }}</div>

        <table v-if="dataWeather.length > 0" class="center">
          <thead>
            <tr>
              <th>#</th>
              <th>Time</th>
              <th>temperature_2m (°C)</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in dataWeather" :key="index">
              <td>{{ index + 1 }}</td>
              <td>{{ item.time.replace('T', ' ') }}</td>
              <td>{{ item.temperature_2m + "°C" }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import {
  IonContent, IonHeader, IonPage,
  IonTitle, IonToolbar, IonButton
} from '@ionic/vue';
import { defineComponent } from 'vue';
import EndPointAccess from '../services/index';

const API_URL =
  'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';

export default defineComponent({
  name: 'HomePage',
  data() {
    return {
      dataWeather: [] as { time: string; temperature_2m: number }[],
      loading: false,
      errorMsg: ''
    };
  },
  methods: {
    ambilData() {
      this.loading = true;
      this.errorMsg = '';
      const endpoint = new EndPointAccess(API_URL);
      endpoint
        .getRes()
        .then((response: any) => {
          const times: string[] = response.data.hourly.time.slice(0, 10);
          const temps: number[] = response.data.hourly.temperature_2m.slice(0, 10);
          this.dataWeather = times.map((t, i) => ({
            time: t,
            temperature_2m: temps[i]
          }));
        })
        .catch(() => {
          this.errorMsg = 'Gagal mengambil data. Periksa koneksi internet.';
        })
        .finally(() => {
          this.loading = false;
        });
    }
  },
  components: {
    IonContent, IonHeader, IonPage,
    IonTitle, IonToolbar, IonButton
  }
});
</script>

<style scoped>
#container {
  text-align: center;
  padding: 20px;
}
.subtitle {
  font-size: 16px;
  color: #8c8c8c;
}
.error-msg {
  color: #eb445a;
  margin: 12px 0;
}
table.center {
  margin-left: auto;
  margin-right: auto;
  border-collapse: collapse;
  width: 100%;
  max-width: 600px;
}
th, td {
  padding: 10px 14px;
  border: 1px solid #e0e0e0;
  text-align: left;
  font-size: 14px;
}
th {
  background-color: #474545;
  font-weight: 600;
}
</style>