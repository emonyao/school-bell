<template>
  <div class="clock-container">
    <div class="digital-clock">
      {{ timeStr }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 当前时间
const now = ref(new Date())

let timerId
const updateTime = () => {
  now.value = new Date()
}

onMounted(() => {
  timerId = setInterval(updateTime, 1000) // 每秒更新一次时间
})

onUnmounted(() => {
  clearInterval(timerId) // 组件卸载时清除定时器
})

// 格式化时间为 24小时制：HH:MM:SS
const timeStr = computed(() => {
  const h = now.value.getHours().toString().padStart(2, '0')
  const m = now.value.getMinutes().toString().padStart(2, '0')
  const s = now.value.getSeconds().toString().padStart(2, '0')
  return `${h}:${m}`
})
</script>

<style scoped>
.clock-container {
  text-align: center;
  margin-top: 30px;
}

.digital-clock {
  font-size: 72px;  /* 大一点 */
  font-weight: bold;
  color: #ffffff;  /* 白色 */
}
</style>
