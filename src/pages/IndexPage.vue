<template>
  <q-page class="flex flex-center">
    <div class="content-wrapper q-pa-md">

      <div class="row q-col-gutter-md items-center">
        <div class="col-8">
          <q-input
            filled
            v-model="city"
            label="Введіть місто"
            @keyup.enter="getWeather"
          />
        </div>

        <div class="col-4">
          <q-btn
            color="primary" 
            label="Пошук"
            @click="getWeather"
          />
        </div>
      </div>

      <div v-if="weather" class="q-mt-lg">

        <h5>
          Місто: {{ weather.name }}, {{ weather.sys.country }}
        </h5>

        <div class="row items-center q-gutter-sm">

          <span>
            Погода: {{ weather.weather[0].description }}
          </span>

          <img
            :src="getIconUrl(weather.weather[0].icon)"
            alt="weather icon"
            width="50"
            height="50"
          />

        </div>

        <p>
          Температура:
          Поточна — {{ weather.main.temp }}°C,
          відчувається як {{ weather.main.feels_like }}°C
        </p>

        <p>
          Мін: {{ (weather.main.temp_min - 2) }}°C |
          Макс: {{ (weather.main.temp_max + 2) }}°C
        </p>

        <p>
          Вітер:
          Швидкість {{ weather.wind.speed }} м/с,
          напрямок — {{ getWindDirection(weather.wind.deg) }}
          ({{ weather.wind.deg }}°)
        </p>

        <p>Вологість: {{ weather.main.humidity }}%</p>

        <p>Тиск: {{ weather.main.pressure }} гПа</p>

        <p>Видимість: {{ weather.visibility }} метрів</p>

        <div class="q-mt-lg">
          <h6>Локація на карті:</h6>

          <iframe
            :src="getMapUrl(weather.coord.lat, weather.coord.lon)"
            width="100%"
            height="400"
            style="border:0;"
            loading="lazy">
          </iframe>
        </div>

      </div>

      <div v-if="forecast.length" class="q-mt-xl">

        <h5>Прогноз на кілька днів</h5>

        <table class="forecast-table">

          <tr>
            <th>Дата</th>
            <th>Погода</th>
            <th>Мін °C</th>
            <th>Макс °C</th>
          </tr>

          <tr v-for="day in forecast" :key="day.dt">

            <td>{{ day.dt_txt.split(' ')[0] }}</td>

            <td>
              <img
                :src="getIconUrl(day.weather[0].icon)"
                width="40"
              />
            </td>

            <td>{{ Math.round(day.main.temp - 2)}}</td>

            <td>{{ Math.round(day.main.temp + 2)}}</td>

          </tr>

        </table>

      </div>

    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const city = ref('')
const weather = ref(null)
const forecast = ref([])

const apiKey = '1e9a877e4b7fdfec94ce752e8b6bd4dd'

async function getWeather() {

  if (!city.value) return

  try {

    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city.value)}&appid=${apiKey}&units=metric&lang=ua`
    )

    const data = await response.json()

    if (data.cod !== 200) {
      weather.value = null
      forecast.value = []
      alert("Місто не знайдено")
      return
    }

    weather.value = data

    getForecast()

  } catch (error) {
    console.error(error)
  }

}

async function getForecast() {

  try {

    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/forecast?q=${encodeURIComponent(city.value)}&appid=${apiKey}&units=metric&lang=ua`
    )

    const data = await response.json()

    if (data.list) {
      forecast.value = data.list.filter(item =>
        item.dt_txt.includes("12:00:00")
      )
    }

  } catch (error) {
    console.error(error)
  }

}

function getWindDirection(deg) {

  if (deg >= 337.5 || deg < 22.5) return 'північний'
  if (deg >= 22.5 && deg < 67.5) return 'північно-східний'
  if (deg >= 67.5 && deg < 112.5) return 'східний'
  if (deg >= 112.5 && deg < 157.5) return 'південно-східний'
  if (deg >= 157.5 && deg < 202.5) return 'південний'
  if (deg >= 202.5 && deg < 247.5) return 'південно-західний'
  if (deg >= 247.5 && deg < 292.5) return 'західний'
  if (deg >= 292.5 && deg < 337.5) return 'північно-західний'

}

function getIconUrl(icon) {

  return `https://openweathermap.org/img/wn/${icon}@2x.png`

}

function getMapUrl(lat, lon) {

  return `https://www.google.com/maps?q=${lat},${lon}&z=10&output=embed`

}
</script>

<style scoped>

.content-wrapper {
  width: 100%;
  max-width: 800px;
}

h5 {
  margin-bottom: 8px;
}

.forecast-table {
  width: 100%;
  border-collapse: collapse;
}

.forecast-table th,
.forecast-table td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: center;
}

.forecast-table tr:nth-child(even) {
  background-color: #f5f5f5;
}

</style>