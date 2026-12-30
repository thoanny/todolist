<script setup lang="ts">
import { useTodolistStore } from '@/stores/todolist';
import { createCalendar, createViewMonthAgenda, createViewMonthGrid } from '@schedule-x/calendar';
import '@schedule-x/theme-default/dist/index.css';
import { ScheduleXCalendar } from '@schedule-x/vue';
import { storeToRefs } from 'pinia';
import 'temporal-polyfill/global';
import { onMounted, ref } from 'vue';

const todolistStore = useTodolistStore();
const { allTasks } = storeToRefs(todolistStore);

const modal = ref();

const calendarApp = createCalendar({
  locale: 'fr-FR',
  timezone: 'Europe/Paris',
  showWeekNumbers: true,
  skipAnimations: true,
  selectedDate: Temporal.PlainDate.from('2026-12-30'),
  views: [createViewMonthGrid(), createViewMonthAgenda()],
  events: [],
});

const open = () => {
  calendarApp.events.set(
    allTasks.value
      .filter((task) => task.date !== null)
      .map((task) => ({
        id: task.id,
        title: task.name,
        start: Temporal.PlainDate.from(task.date!),
        end: Temporal.PlainDate.from(task.date!),
      })),
  );
  modal.value?.showModal();
};

defineExpose({ open });

onMounted(() => {
  console.log('calendarModal mounted');
});
</script>

<template>
  <Teleport to="body">
    <dialog class="modal" ref="modal">
      <div class="modal-box max-w-[95svw] max-h-[95svh] w-screen h-screen mx-auto">
        <form method="dialog">
          <button class="btn btn-sm btn-circle absolute right-2 top-2 z-2">✕</button>
        </form>
        <ScheduleXCalendar class="h-full" :calendar-app="calendarApp" />
      </div>
    </dialog>
  </Teleport>
</template>

<style>
.sx-vue-calendar-wrapper {
  width: 100%;
  max-width: 100vw;
  height: 100%;
  max-height: calc(95svh - 3rem);
}

.sx__view-selection {
  display: none;
}
</style>
