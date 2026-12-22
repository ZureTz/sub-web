<template>
  <UiDialog :open="visible" @update:open="handleOpenChange">
    <DialogContent
      :show-close-button="!loading"
      class="sm:max-w-xl"
      @escape-key-down="guardClose"
      @pointer-down-outside="guardClose"
    >
      <DialogHeader class="text-left">
        <div class="flex items-start gap-3">
          <span class="flex size-9 shrink-0 items-center justify-center rounded-lg border bg-muted/60 text-foreground">
            <Upload class="size-4" />
          </span>
          <div class="space-y-1">
            <DialogTitle class="text-base">上传远程配置</DialogTitle>
            <DialogDescription>
              粘贴配置内容，上传后自动填入远程配置。托管链接有效期为三个月。
            </DialogDescription>
          </div>
        </div>
      </DialogHeader>

      <form class="space-y-4" @submit.prevent="handleConfirm">
        <div class="space-y-2">
          <div class="flex items-center justify-between gap-2">
            <UiLabel for="upload-content">配置内容</UiLabel>
            <a
              :href="sampleConfig"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-0.5 text-xs text-muted-foreground transition-colors hover:text-foreground"
            >
              参考配置
              <ArrowUpRight class="size-3" />
            </a>
          </div>
          <UiTextarea
            id="upload-content"
            v-model="content"
            :disabled="loading"
            rows="12"
            maxlength="10000"
            class="field-sizing-fixed max-h-[45vh] min-h-48 resize-y bg-muted/30 font-mono text-xs leading-relaxed transition-colors focus-visible:bg-background dark:focus-visible:bg-input/40"
            placeholder="[custom]&#10;ruleset=...&#10;custom_proxy_group=..."
            spellcheck="false"
          />
          <p class="text-right font-mono text-xs tabular-nums text-muted-foreground">
            {{ content.length.toLocaleString() }} / 10,000
          </p>
        </div>

        <div
          v-if="error"
          role="alert"
          class="flex items-start gap-2 rounded-lg border border-destructive/30 bg-destructive/10 px-3.5 py-2.5 text-sm text-destructive"
        >
          <CircleAlert class="mt-0.5 size-4 shrink-0" />
          <span>{{ error }}</span>
        </div>

        <DialogFooter>
          <UiButton type="button" variant="outline" :disabled="loading" @click="$emit('cancel')">
            取消
          </UiButton>
          <UiButton type="submit" :disabled="!content.trim() || loading">
            <LoaderCircle v-if="loading" class="size-4 animate-spin" />
            <Upload v-else class="size-4" />
            {{ loading ? '正在上传…' : '上传并应用' }}
          </UiButton>
        </DialogFooter>
      </form>
    </DialogContent>
  </UiDialog>
</template>

<script>
import { ArrowUpRight, CircleAlert, LoaderCircle, Upload } from '@lucide/vue'
import { CONSTANTS } from '@/config/constants'
import { Button as UiButton } from '@/components/ui/button'
import { Textarea as UiTextarea } from '@/components/ui/textarea'
import { Label as UiLabel } from '@/components/ui/label'
import { Dialog as UiDialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'

export default {
  name: 'ConfigUploadDialog',
  components: {
    ArrowUpRight, CircleAlert, LoaderCircle, Upload,
    UiButton, UiTextarea, UiLabel, UiDialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle
  },
  props: {
    visible: Boolean,
    loading: Boolean,
    error: { type: String, default: '' }
  },
  emits: ['cancel', 'confirm'],
  data() {
    return {
      content: '',
      sampleConfig: CONSTANTS.REMOTE_CONFIG_SAMPLE
    }
  },
  watch: {
    visible(value) {
      if (!value) this.content = ''
    }
  },
  methods: {
    guardClose(event) {
      if (this.loading) event.preventDefault()
    },
    handleOpenChange(open) {
      if (!open && !this.loading) this.$emit('cancel')
    },
    handleConfirm() {
      if (this.content.trim() && !this.loading) this.$emit('confirm', this.content)
    }
  }
}
</script>
