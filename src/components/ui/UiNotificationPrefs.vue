<script setup lang="ts">
import { ref, watch } from 'vue'
import UiSelect from './UiSelect.vue'
import UiSwitch from './UiSwitch.vue'

export type NotificationPrefs = {
  inApp: boolean
  email: boolean
  sms: boolean
  webhook: boolean
  frequency: string
}

const props = withDefaults(
  defineProps<{
    modelValue?: NotificationPrefs
    title?: string
  }>(),
  {
    modelValue: () => ({
      inApp: true,
      email: true,
      sms: false,
      webhook: false,
      frequency: 'realtime',
    }),
    title: '通知订阅设置',
  },
)

const emit = defineEmits<{
  (e: 'update:modelValue', value: NotificationPrefs): void
}>()

const localPrefs = ref<NotificationPrefs>({ ...props.modelValue })

watch(
  () => props.modelValue,
  (value) => {
    if (value) localPrefs.value = { ...value }
  },
  { deep: true },
)

const update = () => {
  emit('update:modelValue', { ...localPrefs.value })
}

const frequencyOptions = [
  { label: '实时', value: 'realtime' },
  { label: '每 30 分钟', value: '30m' },
  { label: '每日汇总', value: 'daily' },
]
</script>

<template>
  <section class="ui-notify">
    <header class="ui-notify__header">
      <div>
        <h3>{{ title }}</h3>
        <p>选择接收渠道与消息频率。</p>
      </div>
      <div class="ui-notify__frequency">
        <UiSelect v-model="localPrefs.frequency" :options="frequencyOptions" @update:modelValue="update" />
      </div>
    </header>
    <div class="ui-notify__grid">
      <div class="ui-notify__item">
        <UiSwitch v-model="localPrefs.inApp" label="站内通知" @update:modelValue="update" />
        <p>在控制台内实时展示。</p>
      </div>
      <div class="ui-notify__item">
        <UiSwitch v-model="localPrefs.email" label="邮件" @update:modelValue="update" />
        <p>重要告警通过邮件推送。</p>
      </div>
      <div class="ui-notify__item">
        <UiSwitch v-model="localPrefs.sms" label="短信" @update:modelValue="update" />
        <p>仅用于高优先级告警。</p>
      </div>
      <div class="ui-notify__item">
        <UiSwitch v-model="localPrefs.webhook" label="Webhook" @update:modelValue="update" />
        <p>发送到自动化系统。</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.ui-notify {
  padding: 18px 20px;
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  box-shadow: var(--shadow-1);
}

.ui-notify__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 16px;
}

.ui-notify__header h3 {
  margin: 0 0 4px;
  font-size: var(--font-size-lg);
}

.ui-notify__header p {
  margin: 0;
  color: var(--color-text-muted);
  font-size: var(--font-size-sm);
}

.ui-notify__frequency {
  width: 180px;
}

.ui-notify__grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.ui-notify__item {
  padding: 12px 14px;
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  background: var(--color-surface-alt);
  display: grid;
  gap: 6px;
}

.ui-notify__item p {
  margin: 0;
  font-size: var(--font-size-xs);
  color: var(--color-text-muted);
}

@media (max-width: 900px) {
  .ui-notify__header {
    flex-direction: column;
    align-items: flex-start;
  }

  .ui-notify__frequency {
    width: 100%;
  }

  .ui-notify__grid {
    grid-template-columns: 1fr;
  }
}
</style>
