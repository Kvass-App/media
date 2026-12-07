<template>
  <div class="kvass-media-thumbnail-actions">
    <div v-if="!disabled" class="kvass-media-thumbnail-actions__delete" @click="$emit('delete')">
      <Icon icon="trash" />
    </div>
    <component
      :is="download.component"
      class="kvass-media-thumbnail-actions__download"
      v-bind="download.props"
      v-on="download.listeners"
    >
      <Icon icon="arrow-alt-circle-down" />
    </component>
    <div
      v-if="enableCrop && !disabled"
      class="kvass-media-thumbnail-actions__crop"
      :title="labels.adjustCrop"
      @click="$emit('crop')"
    >
      <Icon icon="crop-simple" />
    </div>
  </div>
</template>

<script>
import Icon from '@kvass/vue2-icon'
import { Options } from '../index'

export default {
  props: {
    value: Object,
    disabled: Boolean,
    enableCrop: Boolean,
  },
  computed: {
    labels() {
      return Options.labels
    },
    isImage() {
      return this.value.type && this.value.type.startsWith('image/')
    },
    download() {
      if (this.value.type.startsWith('image/'))
        return {
          component: 'div',
          props: {},
          listeners: {
            click: () => {
              fetch(this.value.url, { headers: { 'Cache-Control': 'no-cache' } })
                .then((res) => res.blob())
                .then((blob) => {
                  const blobURL = URL.createObjectURL(blob)
                  const a = document.createElement('a')
                  a.href = blobURL
                  a.style = 'display: none'
                  a.download = this.value.name

                  document.body.appendChild(a)
                  a.click()

                  document.body.removeChild(a)
                })
            },
          },
        }

      return {
        component: 'a',
        props: {
          href: this.value.url,
          download: this.value.name,
          target: '_blank',
        },
        listeners: {},
      }
    },
  },
  components: {
    Icon,
  },
}
</script>

<style lang="scss">
@import './main';

.kvass-media-thumbnail-actions {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;

  position: absolute;
  top: -5px;
  right: -5px;

  transition: opacity 150ms ease-out, transform 150ms ease-out;

  & > * {
    aspect-ratio: 1 / 1;
    height: 22px;
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 0.65em;
    border-radius: 50%;
    cursor: pointer;
  }

  @media (hover: hover) {
    opacity: 0;
    transform: translateY(50%);
  }

  &__delete {
    background-color: GetVariable('error');
  }

  &__download,
  &__crop {
    background-color: GetVariable('primary');
  }
}
</style>
