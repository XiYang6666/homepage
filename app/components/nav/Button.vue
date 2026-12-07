<template>
    <div class="group relative w-28 h-10 button">
        <slot />
        <span
            v-if="selected"
            class="absolute bottom-8 w-full inset-x-0 flex items-center justify-center"
            style="view-transition-name: nav-button-arrow"
        >
            <Icon name="material-symbols:arrow-drop-up" class="text-3xl" />
        </span>
    </div>
</template>

<script setup lang="ts">
defineProps({
    selected: {
        type: Boolean,
        default: false,
    },
});
</script>

<style>
::view-transition-old(nav-button-arrow) {
    @apply hidden;
}
</style>
