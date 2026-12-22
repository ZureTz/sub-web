<script setup>
import { CollapsibleContent } from "reka-ui";
import { cn } from "@/lib/utils";

const props = defineProps({
  forceMount: { type: Boolean, required: false },
  asChild: { type: Boolean, required: false },
  as: { type: null, required: false },
  class: {
    type: [Boolean, null, String, Object, Array],
    required: false,
    skipCheck: true,
  },
});
</script>

<template>
  <CollapsibleContent
    data-slot="collapsible-content"
    :force-mount="props.forceMount"
    :as-child="props.asChild"
    :as="props.as"
    :class="cn('overflow-hidden', props.class)"
  >
    <slot />
  </CollapsibleContent>
</template>
