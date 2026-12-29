<script setup lang="ts">
import { computed } from 'vue'

type ImageGroupType = 'auto' | 'big' | 'double' | 'icon' | 'manual'

const props = defineProps<{
  sources: string[]
  type?: ImageGroupType
  width?: string
  alt?: string
  caption?: string
}>()

const resolvedType = computed<Exclude<ImageGroupType, 'auto'>>(() => {
  if (props.type && props.type !== 'auto') return props.type
  if (props.sources.length === 1) return 'big'
  if (props.sources.length === 2) return 'double'
  return 'icon'
})

const imageStyle = computed(() =>
  resolvedType.value === 'manual' && props.width
    ? { width: props.width, height: 'auto' }
    : {}
)

const imageAlt = computed(
  () => props.alt || props.caption || `ImageGroup - ${resolvedType.value}`
)
</script>

<template>
  <div class="image-group" :class="`image-group--${resolvedType}`">
    <div class="image-group__images">
      <img
        v-for="(source, index) in sources"
        :key="index"
        :src="source"
        :alt="imageAlt"
        :class="`image-group__image image-group__image--${resolvedType}`"
        :style="imageStyle"
        loading="lazy"
      />
    </div>
    <p v-if="caption" class="image-group__caption">{{ caption }}</p>
  </div>
</template>

<style scoped>
.image-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 12px;
}

.image-group__images {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.image-group--icon .image-group__images {
  justify-content: space-evenly;
  gap: 0;
  width: 100%;
}

.image-group--double .image-group__images {
  flex-wrap: nowrap;
}

.image-group__image {
  border-radius: 12px;
  padding: 8px;
  object-fit: contain;
  box-shadow: 0 4px 12px #0003;
  transition: transform 0.2s ease-in-out;
}

.image-group__image--icon {
  width: 70px;
  height: 70px;
}

.image-group__image--big {
  width: 800px;
  max-width: 100%;
  height: auto;
}

.image-group__image--double {
  width: calc(50% - 10px);
  height: auto;
}

.image-group__caption {
  margin-top: 8px;
  color: var(--vp-c-text-2, #666);
  font-size: 0.9rem;
  font-style: italic;
  line-height: 1.4;
  text-align: center;
}
</style>
