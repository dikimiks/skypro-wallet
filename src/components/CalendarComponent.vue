<template>
  <div class="calendar-container">
    <h2>Выбор периода</h2>
    <div class="calendar-wrapper">
      <div class="calendar-header">
        <div
          v-for="day in ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']"
          :key="day"
          class="day-header"
        >
          {{ day }}
        </div>
      </div>

      <div class="calendar-scroll">
        <div
          v-for="(monthGroup, index) in groupedDates"
          :key="index"
          class="month-group"
          :class="{ 'current-month': isCurrentMonth(monthGroup) }"
        >
          <div class="month-header">
            {{ formatMonth(monthGroup.month, monthGroup.year) }}
          </div>

          <div class="month-days">
            <div
              v-for="(date, di) in monthGroup.dates"
              :key="di"
              class="day-cell"
              :class="{
                empty: !date,
                selected: isDateSelected(date),
                'in-range': isDateInRange(date),
              }"
              @click="date && selectDate(date)"
            >
              {{ date ? date.getDate() : '' }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, nextTick } from 'vue'

const props = defineProps({
  selectedStart: Date,
  selectedEnd: Date,
})

const emit = defineEmits(['date-selected'])

const startDate = ref(null)
const endDate = ref(null)

const normalizeDate = (date) =>
  date ? new Date(date.getFullYear(), date.getMonth(), date.getDate()) : null


const selectDate = (clickedDate) => {
  const normalized = normalizeDate(clickedDate)
  if (!normalized) return

  // СЛУЧАЙ 1: Ничего не выбрано → выбираем ОДНУ дату
  if (!startDate.value && !endDate.value) {
    startDate.value = normalized
    endDate.value = normalized // ← ОДНА ДАТА = СТАРТ И КОНЕЦ
    emit('date-selected', startDate.value, endDate.value)
    return
  }


  if (startDate.value && endDate.value && startDate.value.getTime() === endDate.value.getTime()) {
    // Если кликнули на ту же дату → сброс
    if (normalized.getTime() === startDate.value.getTime()) {
      resetSelection()
      return
    }
    // Если кликнули на другую дату → выбираем диапазон
    const newStart = startDate.value
    const newEnd = normalized

    if (newEnd < newStart) {
      startDate.value = newEnd
      endDate.value = newStart
    } else {
      startDate.value = newStart
      endDate.value = newEnd
    }
    emit('date-selected', startDate.value, endDate.value)
    return
  }


  if (startDate.value && endDate.value && startDate.value.getTime() < endDate.value.getTime()) {
    // Сброс и выбор новой даты
    resetSelection()
    startDate.value = normalized
    endDate.value = normalized
    emit('date-selected', startDate.value, endDate.value)
  }
}

const resetSelection = () => {
  startDate.value = null
  endDate.value = null
  emit('date-selected', null, null)
}


const isDateSelected = (date) => {
  if (!date) return false
  const time = date.getTime()
  return (
    (startDate.value && time === startDate.value.getTime()) ||
    (endDate.value && time === endDate.value.getTime())
  )
}

const isDateInRange = (date) => {
  if (!date || !startDate.value || !endDate.value) return false
  const time = date.getTime()
  const startTime = startDate.value.getTime()
  const endTime = endDate.value.getTime()
  return time > Math.min(startTime, endTime) && time < Math.max(startTime, endTime)
}


const groupedDates = computed(() => {
  const result = []
  const now = new Date()
  let current = new Date(now.getFullYear(), now.getMonth() - 12, 1)

  for (let i = 0; i < 37; i++) {
    result.push({
      month: current.getMonth(),
      year: current.getFullYear(),
      dates: generateMonthDates(current),
    })
    current.setMonth(current.getMonth() + 1)
  }

  return result
})

const isCurrentMonth = (monthGroup) => {
  const now = new Date()
  return monthGroup.month === now.getMonth() && monthGroup.year === now.getFullYear()
}

function generateMonthDates(monthDate) {
  const dates = []
  const year = monthDate.getFullYear()
  const month = monthDate.getMonth()

  const firstDay = new Date(year, month, 1)
  const lastDay = new Date(year, month + 1, 0)

  const startDay = (firstDay.getDay() + 6) % 7
  for (let i = 0; i < startDay; i++) dates.push(null)

  for (let d = 1; d <= lastDay.getDate(); d++) {
    dates.push(new Date(year, month, d))
  }

  return dates
}

const formatMonth = (monthIndex, year) => {
  const monthName = new Date(year, monthIndex).toLocaleString('ru-RU', {
    month: 'long',
  })
  return `${monthName[0].toUpperCase()}${monthName.slice(1)} ${year}`
}


watch(
  () => [props.selectedStart, props.selectedEnd],
  ([newStart, newEnd]) => {
    startDate.value = normalizeDate(newStart)
    endDate.value = normalizeDate(newEnd)
  },
  { immediate: true }
)

onMounted(() => {
  nextTick(() => {
    const currentMonthIndex = groupedDates.value.findIndex(isCurrentMonth)
    const monthElements = document.querySelectorAll('.month-group')
    if (monthElements[currentMonthIndex]) {
      monthElements[currentMonthIndex].scrollIntoView({
        behavior: 'auto',
        block: 'start',
      })
    }
  })
})
</script>

<style lang="scss" scoped>

.calendar-container {
  flex: 0 0 400px;
  background: white;
  border-radius: 12px;
  padding: 25px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);

  @media (max-width: 768px) {
    flex: 1 1 auto;
    width: 100%;
    padding: 16px;
    border-radius: 8px;
  }

  @media (max-width: 480px) {
    padding: 12px 10px;
    border-radius: 6px;
  }
}

h2 {
  font-size: 20px;
  color: #2d3748;
  margin-bottom: 20px;

  @media (max-width: 480px) {
    font-size: 18px;
    margin-bottom: 14px;
  }
}

.calendar-wrapper {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  height: 500px;
  overflow: hidden;

  @media (max-width: 768px) {
    height: 420px;
  }

  @media (max-width: 480px) {
    height: 380px;
    border-radius: 6px;
  }
}

.calendar-header {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  background: #f8fafc;
  padding: 10px 0;
  position: sticky;
  top: 0;
  z-index: 2;
  border-bottom: 1px solid #e2e8f0;
}

.calendar-scroll {
  height: calc(100% - 40px);
  overflow-y: auto;
  padding: 0 4px;

  @media (max-width: 480px) {
    padding: 0 2px;
  }
}

.month-group {
  padding: 0 8px;

  @media (max-width: 480px) {
    padding: 0 4px;
  }
}

.month-header {
  padding: 16px 8px;
  font-weight: 500;
  color: #2d3748;
  background: white;
  top: 40px;
  z-index: 1;
  box-shadow: 0 2px 4px -2px rgba(0, 0, 0, 0.05);

  @media (max-width: 480px) {
    padding: 12px 4px;
    font-size: 14px;
  }
}

.month-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  padding-bottom: 12px;

  @media (max-width: 480px) {
    gap: 2px;
    padding-bottom: 8px;
  }
}

.day-header {
  text-align: center;
  font-size: 12px;
  color: #4a5568;
  padding: 8px;
  width: 36px;
  margin: 0 auto;

  @media (max-width: 480px) {
    font-size: 10px;
    padding: 4px;
    width: 28px;
  }
}

.day-cell {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
  margin: 2px auto;
  background: transparent;
  color: #2d3748;

  @media (max-width: 480px) {
    width: 28px;
    height: 28px;
    font-size: 12px;
    margin: 1px auto;
  }

  &:not(.current-month) {
    background: #f8fafc;
    color: #a0aec0;
  }

  &:hover:not(.empty) {
    background: #f3f4f6;
  }

  &.selected {
    background: #6d28d9 !important;
    color: white !important;
    font-weight: 500;
    transform: scale(1.1);
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
  }

  &.in-range {
    background: #ede9fe !important;
    color: #6d28d9 !important;
    transform: scale(1.05);
  }

  &.empty {
    visibility: hidden;
    pointer-events: none;
  }
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
    opacity: 1;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.8;
  }
}

.selected.single-day {
  animation: pulse 0.5s ease-in-out infinite;
}
</style>
