<template>
  <div class="flex h-screen">
    <ClockDisplay />
    <!-- Left: Clock & Status -->
    <div class="w-1/4 bg-gray-100 flex flex-col items-center justify-center p-6 border-r">
    <!-- 大数字时钟 -->
    <!-- <div class="text-7xl font-extrabold mb-6">{{ currentTime }}</div> -->

    <!-- 上课/下课状态 -->
    <div class="mt-4 flex items-center">
        <div
        :class="[status === '上课' ? 'bg-yellow-400' : 'bg-green-400', 'w-5 h-5 rounded-full mr-3']"
        ></div>
        <div class="text-3xl font-bold">{{ status }}时间</div>
    </div>
    </div>


    <!-- Right: Schedule -->
    <div class="w-3/4 p-6 overflow-y-auto">
      <h2 class="text-2xl font-bold mb-4">今日课表</h2>
      <div v-for="(period, index) in schedule" :key="index" class="mb-4">
        <div class="flex items-center justify-between">
          <div class="text-lg font-semibold">第 {{ index + 1 }} 节：{{ period.start }} - {{ period.end }}</div>
          
          <input
            v-model="period.task"
            type="text"
            class="border-4 border-black bg-white p-3 rounded-lg w-4/5 shadow-xl"

            placeholder="填写本节课任务安排"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import ClockDisplay from './ClockDisplay.vue'

const currentTime = ref('')
const status = ref('')

const bellAudio = {
  start: new Audio('/begin_bell.mp3'),
  end: new Audio('/end_bell.mp3')
}

const schedule = ref([
  { start: '08:00', end: '08:50', task: '' },
  { start: '09:00', end: '09:50', task: '' },
  { start: '10:20', end: '11:10', task: '' },
  { start: '11:20', end: '12:10', task: '' },
  { start: '13:30', end: '14:20', task: '' },
  { start: '14:30', end: '15:20', task: '' },
  { start: '15:40', end: '16:30', task: '' },
  { start: '16:40', end: '17:30', task: '' },
  { start: '19:00', end: '19:50', task: '' },
  { start: '20:00', end: '20:50', task: '' }
])

let lastBell = ''

function updateClock() {
  const now = new Date()
  const hours = String(now.getHours()).padStart(2, '0')
  const minutes = String(now.getMinutes()).padStart(2, '0')
  currentTime.value = `${hours}:${minutes}`

  let inClass = false
  for (const period of schedule.value) {
    if (currentTime.value === period.start && lastBell !== currentTime.value) {
      bellAudio.start.play()
      lastBell = currentTime.value
    }
    if (currentTime.value === period.end && lastBell !== currentTime.value) {
      bellAudio.end.play()
      lastBell = currentTime.value
    }
    if (currentTime.value >= period.start && currentTime.value < period.end) {
      inClass = true
    }
  }
  status.value = inClass ? '上课' : '下课'
}

onMounted(() => {
  updateClock()
  setInterval(updateClock, 1000 * 10) // 每10秒检查一次
})
</script>

<style scoped>
body {
  font-family: 'Arial', sans-serif;
}



</style>