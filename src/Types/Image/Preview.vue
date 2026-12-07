<template>
  <div class="kvass-media-image-preview" :style="style"></div>
</template>

<script>
export default {
  props: {
    value: {
      type: Object,
      default: () => ({}),
    },
    size: {
      type: String,
    },
    isValid: {
      type: Boolean,
      default: true,
    },
  },

  computed: {
    style() {
      return {
        padding: this.size === 'cover' ? '0' : '1rem',
        backgroundSize: this.size,
        backgroundImage: `url(${this.value.url})`,
        backgroundPosition: 'center',
        ...this.cropStyle,
      }
    },
    cropStyle() {
      if (!this.value.crop || !this.value.dimensions) return

      const [width, height] = this.value.dimensions
      const { zoom, x, y } = this.value.crop
      const shortSide = Math.min(width, height)
      const scaledWidth = (width / shortSide) * zoom
      const scaledHeight = (height / shortSide) * zoom
      const getPosition = (scaled, offset) => (scaled === 1 ? 50 : ((0.5 + offset - scaled / 2) / (1 - scaled)) * 100)

      return {
        backgroundSize: `${scaledWidth * 100}% ${scaledHeight * 100}%`,
        backgroundPosition: `${getPosition(scaledWidth, x)}% ${getPosition(scaledHeight, y)}%`,
      }
    },
  },
}
</script>

<style lang="scss">
.kvass-media-image-preview {
  text-align: center;
  background-repeat: no-repeat;
  background-position: center;
  border-radius: inherit;
  background-origin: content-box;
  flex-grow: 1;
  height: 100%;
  width: 100%;
}
</style>
