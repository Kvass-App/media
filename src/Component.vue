<template>
  <div class="kvass-media" :class="['kvass-media--' + placement, { 'kvass-media--single': !multiple }]">
    <div class="kvass-media__label-wrapper">
      <label v-if="label" class="kvass-media__label">
        {{ label }}
        <span v-if="isRequired" class="kvass-media__label-required">*</span>
        <slot name="after-label" />
      </label>
      <span class="kvass-media__sublabel">
        <slot name="sublabel">{{ sublabel }}</slot>
      </span>
    </div>
    <DropArea
      type="file"
      :accept="$attrs.accept || 'image/*'"
      ref="input"
      :value="value"
      :multiple="multiple"
      v-bind="$attrs"
      v-on="$listeners"
      @select="select"
      @remove="remove"
      :selected="selected"
      :disabled="!hasImage || isDisabled"
      :upload-options="uploadOptions"
      :upload="upload"
      :enableCrop="canCrop"
      @crop="openCropEditor"
      @previewClick="onPreviewClick"
      @uploaded="onUploaded"
    >
      <template #default>
        <TypeSelector :value="typesComp" :items="items" @add="addItem" :has-image="hasImage" />
      </template>

      <template v-if="selected" #preview>
        <div class="kvass-media__actions">
          <ButtonComponent
            v-if="selectedIsImage && enableFocusPoint"
            theme="primary"
            type="button"
            class="kvass-media__action-btn"
            :icon="['fas', 'wand-magic-sparkles']"
            @click="openFocusEditor(selected)"
          />

          <ButtonComponent
            v-if="selectedIsImage && enableAlt"
            theme="primary"
            type="button"
            class="kvass-media__action-btn"
            :icon="['fas', 'message-text']"
            @click="openMetadataEditor(selected)"
          />
          <ButtonComponent
            v-if="!selectedIsImage"
            theme="primary"
            type="button"
            class="kvass-media__action-btn"
            :icon="['fas', 'edit']"
            @click="() => (editItem = selected)"
          />
        </div>

        <Tags
          v-if="tags"
          :value="selectedSource.tags || []"
          @input="($ev) => setMetadata('tags', $ev)"
          :disabled="isDisabled"
        />

        <component :is="selected.typeConfig.components.Preview" :value="selectedSource" :size="size" />
      </template>

      <template #drop-message>
        <slot name="drop-message" />
      </template>
      <template #custom-message>
        <slot name="custom-message" />
      </template>
    </DropArea>
    <slot name="bottom" />
    <Draggable
      v-if="multiple"
      v-model="items"
      :disabled="!sortable || isDisabled"
      class="kvass-media__thumbnails"
      @change="draggableChange"
    >
      <Thumbnail
        v-for="(item, index) in items"
        :key="index"
        :value="item"
        :disabled="isDisabled"
        @click="selected = item"
        @delete="remove(item)"
      />
    </Draggable>

    <TypeEditor
      v-if="currentTypeEdit"
      :show.sync="currentTypeEdit"
      :value="selectedSource"
      :upload="upload"
      @submit="update"
    ></TypeEditor>

    <Portal>
      <ModalComponent :show="Boolean(focusItem)" @close="closeFocusEditor">
        <Card theme="flat" tag="div" class="kvass-media__focus-point-modal">
          <template #default>
            <FocusPointEditor v-if="focusItem" :value="focusItem" ref="focusEditor" @save="saveFocusPoint" />
          </template>
          <template #footer>
            <ButtonComponent :label="labels.cancel" type="button" @click="closeFocusEditor" :icon="['fal', 'times']" />
            <ButtonComponent
              :label="labels.resetFocusPoint"
              type="button"
              @click="$refs.focusEditor.reset()"
              :icon="['fal', 'undo']"
            />
            <ButtonComponent
              theme="primary"
              :label="labels.save"
              type="button"
              @click="$refs.focusEditor.save()"
              :icon="['fal', 'arrow-to-bottom']"
            />
          </template>
        </Card>
      </ModalComponent>
    </Portal>

    <Portal>
      <ModalComponent :show="Boolean(cropItem)" @close="closeCropEditor">
        <Card theme="flat" tag="div" :title="labels.adjustCrop" class="kvass-media__crop-modal">
          <template #default>
            <CropEditor v-if="cropItem" :value="cropItem" ref="cropEditor" @save="saveCrop" />
          </template>
          <template #footer>
            <ButtonComponent
              :label="labels.resetCrop"
              type="button"
              class="kvass-media__crop-reset"
              @click="$refs.cropEditor.reset()"
              :icon="['fal', 'undo']"
            />
            <ButtonComponent :label="labels.cancel" type="button" @click="closeCropEditor" :icon="['fal', 'times']" />
            <ButtonComponent
              theme="primary"
              :label="labels.saveCrop"
              type="button"
              @click="$refs.cropEditor.save()"
              :icon="['fal', 'check']"
            />
          </template>
        </Card>
      </ModalComponent>
    </Portal>

    <Portal>
      <ModalComponent :show="Boolean(metadataEditingItem)" @close="closeMetadataEditor">
        <Card theme="flat" tag="div" class="kvass-media__modal-card">
          <template #default>
            <ImageMetadataEditor
              v-if="metadataEditingItem"
              :value="metadataEditingItem"
              ref="metadataEditor"
              @save="saveMetadata"
              :enableDescription="enableDescription"
              :enableAlt="enableAlt"
            />
          </template>
          <template #footer>
            <ButtonComponent
              :label="labels.cancel"
              type="button"
              @click="closeMetadataEditor"
              :icon="['fal', 'times']"
            />
            <ButtonComponent
              theme="primary"
              :label="labels.save"
              type="button"
              @click="$refs.metadataEditor.save()"
              :icon="['fal', 'check']"
            />
          </template>
        </Card>
      </ModalComponent>
    </Portal>
  </div>
</template>

<script>
import Draggable from 'vuedraggable'

import { AttributeBoolean } from './utils'
import Thumbnail from './Thumbnail'
import SlotHandler from './SlotHandler'
import TypeSelector from './TypeSelector'
import Types from './Types'
import DropArea from './DropArea'
import Tags from './Tags'

import FocusPointEditor from './FocusPointEditor.vue'
import CropEditor from './CropEditor.vue'
import ImageMetadataEditor from './ImageMetadataEditor.vue'
import { ModalComponent } from 'vue-elder-modal'
import { ButtonComponent } from 'vue-elder-button'
import Card from '@kvass/card'
import { Portal } from '@linusborg/vue-simple-portal'
import { Options } from '../index'
import TypeEditor from './TypeEditor.vue'

export default {
  props: {
    value: [Array, Object],
    types: {
      type: Array,
      default: () => ['Image'],
    },
    label: String,
    sublabel: String,
    multiple: Boolean,
    sortable: {
      type: Boolean,
      default: true,
    },
    upload: Function,
    size: {
      type: String,
      default: 'cover',
    },
    placement: {
      type: String,
      default: 'outside',
      validator(val) {
        return ['outside', 'inside'].includes(val)
      },
    },
    uploadOptions: {
      type: Object,
      default: () => ({}),
    },
    tags: {
      type: Boolean,
      default: false,
    },
    enableDescription: {
      type: Boolean,
      default: true,
    },
    enableFocusPoint: {
      type: Boolean,
      default: false,
    },
    enableCrop: Boolean,
    enableAlt: {
      type: Boolean,
      default: true,
    },
  },
  watch: {
    value: {
      handler(val) {
        if (!this.selected || !this.items.find((i) => i.url === this.selected.url)) this.select()
      },
      immediate: true,
    },
  },
  provide() {
    return {
      disabled: this.isDisabled,
    }
  },
  data() {
    return {
      id: null,
      selected: null,
      isDragOver: false,
      focusItem: null,
      cropItem: null,
      metadataEditingItem: null,
      editItem: null,
    }
  },

  computed: {
    currentTypeEdit: {
      get() {
        if (this.selectedIsImage || !this.selected || !this.editItem) return
        return this.selected.typeConfig
      },
      set() {
        this.editItem = null
      },
    },
    hasImage() {
      return this.typesComp.some((item) => item.name === 'Image')
    },
    selectedIsImage() {
      return this.selected && this.selected.type && this.selected.type.startsWith('image/')
    },
    canCrop() {
      return this.enableCrop && !this.multiple && !this.isDisabled && Boolean(this.selectedIsImage)
    },
    selectedSource() {
      if (!this.selected) return

      if (this.value instanceof Array) return this.value.find((v) => v.url === this.selected.url)
      return this.value
    },
    items: {
      get() {
        if (!this.value) return []

        let value = this.value instanceof Array ? this.value : [this.value]
        return value.map((v) => {
          return {
            ...v,
            selected: this.selected && this.selected.url === v.url,
            typeConfig: this.typesComp.find((t) => t.condition(v)),
          }
        })
      },
      set(val) {
        if (!this.multiple) return
        this.$emit('input', val.map(this.sanitizeItem))
      },
    },
    isDisabled: AttributeBoolean('disabled'),
    isRequired: AttributeBoolean('required'),
    typesComp() {
      return this.types
        .map((type) => {
          if (typeof type === 'string') return Types[type]
          return type
        })
        .filter(Boolean)
    },
    labels() {
      return Options.labels
    },
  },
  methods: {
    sanitizeItem(item) {
      const { selected, typeConfig, ...rest } = item
      return rest
    },
    openFocusEditor(item) {
      this.focusItem = item
    },
    closeFocusEditor() {
      this.focusItem = null
    },
    saveFocusPoint(updatedItem) {
      this.selected = updatedItem

      const cleanItem = this.sanitizeItem(updatedItem)

      if (this.multiple) {
        const newValue = this.value.map((item) => (item.url === cleanItem.url ? cleanItem : item))
        this.$emit('input', newValue)
      } else {
        this.$emit('input', cleanItem)
      }
      this.closeFocusEditor()
    },
    openCropEditor(item) {
      this.cropItem = item
    },
    closeCropEditor() {
      this.cropItem = null
    },
    saveCrop(updatedItem) {
      this.selected = updatedItem
      this.$emit('input', this.sanitizeItem(updatedItem))
      this.closeCropEditor()
    },
    onPreviewClick() {
      if (!this.canCrop) return
      this.openCropEditor(this.selected)
    },
    onUploaded() {
      this.$nextTick(() => {
        if (!this.canCrop) return
        this.openCropEditor(this.selected)
      })
    },
    openMetadataEditor(item) {
      this.metadataEditingItem = item
    },
    closeMetadataEditor() {
      this.metadataEditingItem = null
    },
    saveMetadata(updatedItem) {
      if (this.selected && this.selected.url === updatedItem.url) {
        this.selected = updatedItem
      }

      const cleanItem = this.sanitizeItem(updatedItem)

      if (this.multiple) {
        const newValue = this.value.map((item) => (item.url === cleanItem.url ? cleanItem : item))
        this.$emit('input', newValue)
      } else {
        this.$emit('input', cleanItem)
      }
      this.closeMetadataEditor()
    },
    draggableChange(val) {
      if (!val || !val.moved) return
      const element = val.moved.element
      const item = this.items.find((i) => i.url === element.url)
      if (!item) return
      this.selected = item
    },
    select(val) {
      if (!this.value) return (this.selected = null)
      if (this.multiple && !this.value.length) return (this.selected = null)
      if (val) return (this.selected = val)
      return (this.selected = this.items[0])
    },
    remove(item) {
      let { selected, typeConfig, ...rest } = item
      this.$emit('input', this.multiple ? this.value.filter((v) => v.url !== rest.url) : null)
      if (this.selected.url === item.url) this.$nextTick(() => this.select())
    },

    update(updateItem) {
      const cleanItem = this.sanitizeItem(updateItem)

      if (this.multiple) {
        const newValue = this.value.map((item) => (item.url === this.selected.url ? cleanItem : item))

        this.$emit('input', newValue)
      } else {
        this.$emit('input', cleanItem)
      }
      this.editItem = null
    },

    addItem(item) {
      let value = this.value || []
      this.$emit('input', this.multiple ? [...value, ...[item]] : item)
      this.$nextTick(() => this.select(this.items.find((i) => i.url === item.url)))
    },
    setMetadata(field, newFieldValue) {
      if (!this.selected) return

      const updatedItem = {
        ...this.selectedSource,
        [field]: newFieldValue,
      }

      if (this.multiple) {
        const newValue = this.value.map((item) => (item.url === updatedItem.url ? updatedItem : item))
        this.$emit('input', newValue.map(this.sanitizeItem))
      } else {
        this.$emit('input', this.sanitizeItem(updatedItem))
      }
    },
  },
  created() {
    this.id = this._uid
  },

  components: {
    Thumbnail,
    Draggable,
    SlotHandler,
    TypeSelector,
    DropArea,
    Tags,
    FocusPointEditor,
    CropEditor,
    ImageMetadataEditor,
    ModalComponent,
    ButtonComponent,
    Card,
    Portal,
    TypeEditor,
  },
}
</script>

<style lang="scss">
@import './main';

.kvass-media {
  position: relative;
  display: flex;
  flex-direction: column;
  text-align: left;

  &__crop-modal {
    width: 80ch;
    max-width: 100%;
  }

  &__crop-reset {
    margin-inline-end: auto;
  }

  &__actions {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
    z-index: 10;
    display: flex;
    gap: 0.5rem;

    .kvass-media--single & {
      right: 2.5rem;
    }

    &:empty {
      display: none;
    }
  }

  &__action-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 45px;
    height: 45px;

    transition: all 0.2s;

    &:hover {
      transform: scale(1.1);
    }
  }

  &__info-trigger {
    position: absolute;
    z-index: 999;
    top: 0.75rem;
    right: 4.5rem;

    display: flex;
    height: 45px;
    width: 45px;
    background-color: rgba(0, 0, 0, 0.5);
    color: white;
    transition: all 0.2s;

    &:hover {
      transform: scale(1.1);
    }
  }

  &__label {
    font-weight: bold;
    display: flex;
    align-items: end;
    gap: 0.5rem;

    &-required {
      color: GetVariable('error');
    }

    &-wrapper {
      margin-bottom: 0.5em;
    }
  }

  &__sublabel {
    font-size: 0.9em;
    display: block;
    opacity: 0.5;
  }

  &__thumbnails {
    display: flex;
    flex-wrap: wrap;
    margin-top: 0.5rem;
    gap: 0.5rem;

    .kvass-media--inside & {
      --kvass-media-inside-padding: 2rem;
      flex-wrap: nowrap;
      position: absolute;
      padding-block-start: 1rem;
      bottom: var(--kvass-media-inside-padding);
      overflow-x: auto;
      padding-inline: var(--kvass-media-inside-padding);
      max-width: 90%;
      mask-image: linear-gradient(
        to right,
        transparent 0%,
        black calc(0% + var(--kvass-media-inside-padding)),
        black calc(100% - var(--kvass-media-inside-padding)),
        transparent 100%
      );
    }
  }
}
</style>
