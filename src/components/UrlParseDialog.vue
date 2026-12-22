<template>
  <UiDialog :open="visible" @update:open="handleOpenChange">
    <DialogContent
      :show-close-button="!loading"
      class="sm:max-w-lg"
      @escape-key-down="guardClose"
      @pointer-down-outside="guardClose"
    >
      <DialogHeader class="text-left">
        <div class="flex items-start gap-3">
          <span class="flex size-9 shrink-0 items-center justify-center rounded-lg border bg-muted/60 text-foreground">
            <Link2 class="size-4" />
          </span>
          <div class="space-y-1">
            <DialogTitle class="text-base">从 URL 恢复配置</DialogTitle>
            <DialogDescription>
              粘贴 Subconverter 长链接或本站生成的短链接，自动还原订阅和转换参数，无需先打开短链接。
            </DialogDescription>
          </div>
        </div>
      </DialogHeader>

      <form class="min-w-0 space-y-4" @submit.prevent="handleConfirm">
        <div class="space-y-2">
          <UiLabel for="parse-url">订阅转换链接</UiLabel>
          <UiTextarea
            id="parse-url"
            v-model="url"
            :disabled="loading"
            rows="4"
            placeholder="https://example.com/sub?target=clash&amp;url=..."
            spellcheck="false"
            class="field-sizing-fixed min-h-28 resize-y bg-muted/30 font-mono text-xs leading-relaxed break-all transition-colors focus-visible:bg-background dark:focus-visible:bg-input/40"
          />
        </div>

        <p class="rounded-lg border border-dashed bg-muted/35 px-3.5 py-2.5 text-xs leading-relaxed text-muted-foreground">
          解析成功后会替换当前表单。短链接会通过本站解析服务展开，请仅粘贴你信任的链接。
        </p>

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
          <UiButton type="submit" :disabled="!url.trim() || loading">
            <LoaderCircle v-if="loading" class="size-4 animate-spin" />
            <ArrowRight v-else class="size-4" />
            {{ loading ? '正在解析…' : '解析并填入' }}
          </UiButton>
        </DialogFooter>
      </form>
    </DialogContent>
  </UiDialog>
</template>

<script>
import { ArrowRight, CircleAlert, Link2, LoaderCircle } from '@lucide/vue'
import { Button as UiButton } from '@/components/ui/button'
import { Textarea as UiTextarea } from '@/components/ui/textarea'
import { Label as UiLabel } from '@/components/ui/label'
import { Dialog as UiDialog, DialogContent, DialogDescription, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'

export default {
  name: 'UrlParseDialog',
  components: {
    ArrowRight, CircleAlert, Link2, LoaderCircle,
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
      url: ''
    }
  },
  watch: {
    visible(value) {
      if (!value) this.url = ''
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
      if (this.url.trim() && !this.loading) this.$emit('confirm', this.url)
    }
  }
}
</script>
