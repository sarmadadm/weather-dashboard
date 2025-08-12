<template>
    <div class="min-h-screen bg-gray-900 text-white flex items-center justify-center p-4 font-sans">
      <div class="w-full max-w-2xl bg-gray-800 bg-opacity-70 backdrop-filter backdrop-blur-lg rounded-3xl shadow-2xl p-8 space-y-8 border border-gray-700">
        <header class="text-center">
          <h1 class="text-4xl font-extrabold text-white">Vue Weather Dashboard</h1>
        </header>
  
        <!-- Search Form -->
        <form @submit.prevent="getWeatherData" class="flex items-center space-x-2">
          <input
            type="text"
            placeholder="Enter a city..."
            v-model="city"
            class="flex-grow p-3 rounded-xl bg-gray-700 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-blue-500 transition duration-300"
          />
          <button
            type="submit"
            class="p-3 bg-blue-600 rounded-xl text-white hover:bg-blue-700 transition duration-300 transform hover:scale-105 focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <SearchIcon />
          </button>
        </form>
  
        <!-- Loading and Error States -->
        <div v-if="loading" class="flex justify-center items-center h-64">
          <div class="spinner-border animate-spin inline-block w-8 h-8 border-4 rounded-full border-blue-500 border-t-transparent" role="status">
            <span class="visually-hidden">Loading...</span>
          </div>
        </div>
  
        <div v-if="error" class="bg-red-500 text-white p-4 rounded-xl flex items-center justify-center space-x-2">
          <AlertCircleIcon />
          <span>{{ error }}</span>
        </div>
  
        <!-- Weather Data Display -->
        <div v-if="weatherData" class="space-y-6">
          <!-- Current Weather Card -->
          <div class="bg-gray-700 rounded-2xl p-6 shadow-lg transform transition-transform duration-300 hover:scale-[1.01]">
            <div class="flex flex-col md:flex-row items-center justify-between">
              <div>
                <h2 class="text-3xl md:text-4xl font-bold text-white">{{ weatherData.cityName }}</h2>
                <p class="text-lg text-gray-300">{{ weatherData.condition }}</p>
                <p class="text-6xl font-extrabold mt-2 text-white">{{ weatherData.currentTemp }}°C</p>
              </div>
              <div class="mt-4 md:mt-0">
                <component :is="getWeatherIcon(weatherData.condition)" />
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4 mt-6 text-center">
              <div class="flex items-center justify-center space-x-2 bg-gray-600 p-3 rounded-lg">
                <DropletsIcon />
                <span>Humidity: {{ weatherData.humidity }}%</span>
              </div>
              <div class="flex items-center justify-center space-x-2 bg-gray-600 p-3 rounded-lg">
                <WindIcon />
                <span>Wind: {{ weatherData.windSpeed }} m/s</span>
              </div>
            </div>
          </div>
  
          <!-- 5-Day Forecast -->
          <div>
            <h3 class="text-2xl font-bold mb-4 text-white">5-Day Forecast</h3>
            <div class="grid grid-cols-2 md:grid-cols-5 gap-4">
              <div
                v-for="(day, index) in weatherData.forecast"
                :key="index"
                class="bg-gray-700 rounded-2xl p-4 text-center shadow-lg transform transition-transform duration-300 hover:scale-105"
              >
                <p class="text-sm font-semibold text-gray-300">{{ day.date }}</p>
                <div class="flex justify-center my-2">
                  <component :is="getWeatherIcon(day.condition)" />
                </div>
                <p class="text-lg font-bold text-white">{{ day.tempHigh }}° / {{ day.tempLow }}°</p>
                <p class="text-sm text-gray-400">{{ day.condition }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, h } from "vue";
  
  const city = ref("");
  const loading = ref(false);
  const weatherData = ref(null);
  const error = ref("");
  
  const API_KEY = "b9e6584b6012d1eb0b8a3c0cd442f07c";
  
  const getWeatherData = async () => {
    error.value = "";
    if (!city.value.trim()) {
      error.value = "Please enter a city name.";
      return;
    }
  
    loading.value = true;
    weatherData.value = null;
  
    try {
      const [currentRes, forecastRes] = await Promise.all([
        fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city.value}&units=metric&appid=${API_KEY}`),
        fetch(`https://api.openweathermap.org/data/2.5/forecast?q=${city.value}&units=metric&appid=${API_KEY}`)
      ]);
  
      const current = await currentRes.json();
      const forecast = await forecastRes.json();
  
      if (current.cod !== 200) throw new Error(current.message);
      if (forecast.cod !== "200") throw new Error(forecast.message);
  
      // Extract 5 distinct daily forecasts starting from today
      const dailyForecast = [];
      const addedDates = new Set();
      const today = new Date();
      today.setHours(0, 0, 0, 0);
  
      for (const item of forecast.list) {
        const date = new Date(item.dt * 1000);
        if (date.getTime() < today.getTime()) continue;
  
        const dateStr = date.toLocaleDateString("en-US", {
          weekday: "short",
          month: "short",
          day: "numeric",
        });
  
        if (!addedDates.has(dateStr)) {
          dailyForecast.push({
            date: dateStr,
            tempHigh: Math.round(item.main.temp_max),
            tempLow: Math.round(item.main.temp_min),
            condition: item.weather[0].main,
          });
          addedDates.add(dateStr);
        }
        if (dailyForecast.length === 5) break;
      }
  
      weatherData.value = {
        cityName: current.name,
        currentTemp: Math.round(current.main.temp),
        condition: current.weather[0].main,
        humidity: current.main.humidity,
        windSpeed: Math.round(current.wind.speed),
        forecast: dailyForecast,
      };
    } catch (e) {
      error.value = `Error: ${e.message}`;
    } finally {
      loading.value = false;
    }
  };
  
  // Icons as Vue render functions (simplified)
  const baseProps = {
    xmlns: "http://www.w3.org/2000/svg",
    fill: "none",
    stroke: "currentColor",
    "stroke-width": "2",
    "stroke-linecap": "round",
    "stroke-linejoin": "round",
  };
  
  const SearchIcon = () =>
    h("svg", { ...baseProps, class: "h-6 w-6", viewBox: "0 0 24 24" }, [
      h("circle", { cx: "11", cy: "11", r: "8" }),
      h("path", { d: "m21 21-4.3-4.3" }),
    ]);
  
  const DropletsIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-5 h-5 text-blue-300", viewBox: "0 0 24 24" },
      [h("path", { d: "M7 16.3c2.2 0 4-1.83 4-4.05 0-1.16-.57-2.26-1.72-3.14C7.61 7.23 5.42 5.29 4 4c-1.57 1.79-1.57 4.51-.43 6.64 1.13 2.13 3.91 3.46 6.36 2.45" })]
    );
  
  const WindIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-5 h-5 text-gray-300", viewBox: "0 0 24 24" },
      [
        h("path", { d: "M17.7 7.7a2.5 2.5 0 1 1 1.7 4.3H2" }),
        h("path", { d: "M9.6 4.6A2 2 0 1 1 8 8H2" }),
        h("path", { d: "M12.6 15.6A2 2 0 1 0 11 19H2" }),
      ]
    );
  
  const AlertCircleIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-5 h-5", viewBox: "0 0 24 24" },
      [
        h("circle", { cx: "12", cy: "12", r: "10" }),
        h("line", { x1: "12", y1: "8", x2: "12", y2: "12" }),
        h("line", { x1: "12", y1: "16", x2: "12.01", y2: "16" }),
      ]
    );
  
  const CloudIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-16 h-16 text-white", viewBox: "0 0 24 24" },
      [h("path", { d: "M17.5 19H9a7 7 0 1 1 6.71-9.9H18a6 6 0 0 1 0 12H17.5Z" })]
    );
  
  const SunIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-16 h-16 text-yellow-400", viewBox: "0 0 24 24" },
      [
        h("circle", { cx: "12", cy: "12", r: "4" }),
        h("path", { d: "M12 2v2" }),
        h("path", { d: "M12 20v2" }),
        h("path", { d: "m4.93 4.93 1.41 1.41" }),
        h("path", { d: "m17.66 17.66 1.41 1.41" }),
        h("path", { d: "M2 12h2" }),
        h("path", { d: "M20 12h2" }),
        h("path", { d: "m6.34 17.66-1.41 1.41" }),
        h("path", { d: "m17.66 6.34 1.41-1.41" }),
      ]
    );
  
  const CloudRainIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-16 h-16 text-white", viewBox: "0 0 24 24" },
      [
        h("path", { d: "M4 14.899A7 7 0 1 1 15.71 8h1.79a4.5 4.5 0 0 1 2.5 8.242" }),
        h("path", { d: "M16 14v6" }),
        h("path", { d: "M8 14v6" }),
        h("path", { d: "M12 16v6" }),
      ]
    );
  
  const CloudSnowIcon = () =>
    h(
      "svg",
      { ...baseProps, class: "w-16 h-16 text-white", viewBox: "0 0 24 24" },
      [
        h("path", { d: "M4 14.899A7 7 0 1 1 15.71 8h1.79a4.5 4.5 0 0 1 2.5 8.242" }),
        h("path", { d: "M8 15h.01" }),
        h("path", { d: "M8 19h.01" }),
        h("path", { d: "M12 17h.01" }),
        h("path", { d: "M12 21h.01" }),
        h("path", { d: "M16 15h.01" }),
        h("path", { d: "M16 19h.01" }),
      ]
    );
  
  const getWeatherIcon = (condition) => {
    const c = condition.toLowerCase();
    if (c.includes("rain")) return CloudRainIcon;
    if (c.includes("cloud")) return CloudIcon;
    if (c.includes("sun") || c.includes("clear")) return SunIcon;
    if (c.includes("snow")) return CloudSnowIcon;
    return CloudIcon;
  };
  </script>
  
  <style>
  .visually-hidden {
    position: absolute !important;
    width: 1px !important;
    height: 1px !important;
    padding: 0 !important;
    margin: -1px !important;
    overflow: hidden !important;
    clip: rect(0, 0, 0, 0) !important;
    white-space: nowrap !important;
    border: 0 !important;
  }
  </style>