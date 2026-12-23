<template>
  <component
    :is="componentTag"
    :class="[
      'add-focus-text inline-flex cursor-pointer items-center gap-1 underline decoration-current/30 underline-offset-2 transition-[text-decoration-color] sm:hover:decoration-current/70',
      { 'relative top-0.5': favicon },
    ]"
    :href="href"
    :rel="isExternal ? 'noopener noreferrer' : undefined"
    :target="isExternal ? '_blank' : undefined"
    :title="title"
    @click="onClick"
  >
    <img
      v-if="favicon"
      :src="favicon"
      alt=""
      class="ml-0.5"
      height="16"
      width="16"
    />

    <slot>{{ title }}</slot>
  </component>
</template>

<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'

const props = defineProps({
  favicon: { type: String, default: undefined },
  href: { type: String, required: false },
  title: { type: String, required: true },
  tag: { type: String, default: undefined },
})

const emit = defineEmits(['click'])

const componentTag = computed(() => {
  if (isExternal.value) {
    return 'a'
  } else if (props.tag) {
    return props.tag
  } else {
    return RouterLink
  }
})

const isExternal = computed(() => {
  if (!props.href) return false

  try {
    const url = new URL(props.href, window.location.href)
    return url.origin !== window.location.origin
  } catch {
    return false
  }
})

const onClick = (event) => {
  emit('click', event)
}
</script>
