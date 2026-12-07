<template>
  <div class="kvass-media-crop-editor">
    <p class="kvass-media-crop-editor__instructions">{{ labels.cropInstructions }}</p>
    <div
      ref="stage"
      class="kvass-media-crop-editor__stage"
      :class="{ 'kvass-media-crop-editor__stage--dragging': drag }"
      :style="{ height: `${stageSize.height}px` }"
      @pointerdown="onDragStart"
      @pointermove="onDrag"
      @pointerup="onDragEnd"
      @pointercancel="onDragEnd"
    >
      <img
        :src="value.url"
        :style="{ width: `${imageSize.width}px`, height: `${imageSize.height}px` }"
        class="kvass-media-crop-editor__image"
        draggable="false"
        alt=""
        @load="onLoad"
      />
      <div v-if="isLoaded" class="kvass-media-crop-editor__circle" :style="circleStyle" />
    </div>

    <div v-if="isLoaded" class="kvass-media-crop-editor__controls">
      <div class="kvass-media-crop-editor__zoom">
        <input
          type="range"
          min="100"
          :max="Config.maxZoom * 100"
          :value="zoomPercent"
          :aria-label="labels.zoomLevel"
          class="kvass-media-crop-editor__slider"
          @input="zoomTo($event.target.value / 100)"
        />
        <span class="kvass-media-crop-editor__zoom-value">{{ zoomPercent }}%</span>
      </div>

      <div class="kvass-media-crop-editor__previews">
        <div
          v-for="size in Config.previewSizes"
          :key="size"
          class="kvass-media-crop-editor__preview"
          :style="{ width: `${size}px`, height: `${size}px` }"
        >
          <img :src="value.url" :style="getPreviewStyle(size)" alt="" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { Options } from '../index'

const Config = {
  minStageHeight: 280,
  maxStageHeight: 420,
  maxZoom: 4,
  wheelSpeed: 0.0015,
  previewSizes: [72, 36],
}

const Centered = { zoom: 1, x: 0, y: 0 }

function clampZoom(zoom) {
  return Math.min(Config.maxZoom, Math.max(1, zoom))
}

export default {
  props: {
    value: {
      type: Object,
      required: true,
    },
  },
  data() {
    return {
      crop: { ...Centered, ...this.value.crop },
      naturalSize: { width: 0, height: 0 },
      stageSize: { width: 0, height: 0 },
      drag: null,
      Config,
    }
  },
  computed: {
    labels() {
      return Options.labels
    },
    isLoaded() {
      return Boolean(this.naturalSize.width)
    },
    zoomPercent() {
      return Math.round(this.crop.zoom * 100)
    },
    imageSize() {
      const scale = Math.min(
        this.stageSize.width / this.naturalSize.width,
        this.stageSize.height / this.naturalSize.height,
      )

      return { width: this.naturalSize.width * scale, height: this.naturalSize.height * scale }
    },
    circleDiameter() {
      return Math.min(this.imageSize.width, this.imageSize.height) / this.crop.zoom
    },
    circleStyle() {
      const { x, y } = this.crop

      return {
        width: `${this.circleDiameter}px`,
        height: `${this.circleDiameter}px`,
        left: `${this.stageSize.width / 2 - (x + 0.5) * this.circleDiameter}px`,
        top: `${this.stageSize.height / 2 - (y + 0.5) * this.circleDiameter}px`,
      }
    },
  },
  methods: {
    getPreviewStyle(size) {
      const { zoom, x, y } = this.crop
      const scale = (size / Math.min(this.naturalSize.width, this.naturalSize.height)) * zoom
      const width = this.naturalSize.width * scale
      const height = this.naturalSize.height * scale

      return {
        left: `${size / 2 + x * size - width / 2}px`,
        top: `${size / 2 + y * size - height / 2}px`,
        width: `${width}px`,
        height: `${height}px`,
      }
    },
    clampCrop({ zoom, x, y }) {
      const shortSide = Math.min(this.naturalSize.width, this.naturalSize.height)
      const maxX = ((this.naturalSize.width / shortSide) * zoom - 1) / 2
      const maxY = ((this.naturalSize.height / shortSide) * zoom - 1) / 2

      return { zoom, x: Math.max(-maxX, Math.min(maxX, x)), y: Math.max(-maxY, Math.min(maxY, y)) }
    },
    zoomTo(value) {
      const zoom = clampZoom(value)
      const { zoom: current, x, y } = this.crop
      this.crop = this.clampCrop({ zoom, x: (x * zoom) / current, y: (y * zoom) / current })
    },
    setStageSize() {
      const width = this.$el.clientWidth
      const height = (width * this.naturalSize.height) / this.naturalSize.width
      this.stageSize = { width, height: Math.min(Config.maxStageHeight, Math.max(Config.minStageHeight, height)) }
    },
    onLoad(event) {
      this.naturalSize = { width: event.target.naturalWidth, height: event.target.naturalHeight }
      this.setStageSize()
      this.crop = this.clampCrop({ ...this.crop, zoom: clampZoom(this.crop.zoom) })
    },
    onResize() {
      if (!this.isLoaded) return
      this.setStageSize()
    },
    onDragStart(event) {
      if (event.button > 0 || !this.isLoaded) return
      event.currentTarget.setPointerCapture(event.pointerId)
      this.drag = {
        clientX: event.clientX,
        clientY: event.clientY,
        crop: this.crop,
        circleDiameter: this.circleDiameter,
      }
    },
    onDrag(event) {
      if (!this.drag) return
      const { clientX, clientY, crop, circleDiameter } = this.drag

      this.crop = this.clampCrop({
        zoom: crop.zoom,
        x: crop.x - (event.clientX - clientX) / circleDiameter,
        y: crop.y - (event.clientY - clientY) / circleDiameter,
      })
    },
    onDragEnd() {
      this.drag = null
    },
    onWheel(event) {
      event.preventDefault()
      if (!this.isLoaded) return
      this.zoomTo(this.crop.zoom * Math.exp(-event.deltaY * Config.wheelSpeed))
    },
    reset() {
      this.crop = { ...Centered }
    },
    save() {
      if (!this.isLoaded) return

      const { zoom, x, y } = this.crop
      const isCentered = zoom === 1 && !x && !y

      this.$emit('save', {
        ...this.value,
        dimensions: [this.naturalSize.width, this.naturalSize.height],
        crop: isCentered ? null : this.crop,
      })
    },
  },
  mounted() {
    this.$refs.stage.addEventListener('wheel', this.onWheel, { passive: false })
    window.addEventListener('resize', this.onResize)
  },
  beforeDestroy() {
    this.$refs.stage.removeEventListener('wheel', this.onWheel)
    window.removeEventListener('resize', this.onResize)
  },
}
</script>

<style lang="scss">
@import './main';

.kvass-media-crop-editor {
  display: flex;
  flex-direction: column;
  gap: 1rem;

  &__instructions {
    margin: 0;
  }

  &__stage {
    position: relative;
    overflow: hidden;
    background-color: #1d2026;
    border-radius: GetVariable('border-radius');
    cursor: grab;
    touch-action: none;
    user-select: none;

    &--dragging {
      cursor: grabbing;
    }
  }

  &__image {
    position: absolute;
    left: 50%;
    top: 50%;
    max-width: none;
    transform: translate(-50%, -50%);
    pointer-events: none;
    user-select: none;
  }

  &__circle {
    position: absolute;
    border: 2px solid rgba(255, 255, 255, 0.95);
    border-radius: 50%;
    box-shadow: 0 0 0 9999px rgba(18, 20, 25, 0.62);
    pointer-events: none;
  }

  &__controls {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1rem 1.5rem;
  }

  &__zoom {
    flex: 1 1 260px;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  &__slider {
    flex: 1 1 auto;
    min-width: 0;
    accent-color: GetVariable('primary');
  }

  &__zoom-value {
    flex: none;
    width: 3rem;
    text-align: right;
    font-variant-numeric: tabular-nums;
  }

  &__previews {
    display: flex;
    align-items: center;
    gap: 1rem;
  }

  &__preview {
    position: relative;
    overflow: hidden;
    border-radius: 50%;
    box-shadow: 0 0 0 1px GetVariable('border-color');

    img {
      position: absolute;
      max-width: none;
    }
  }
}
</style>
