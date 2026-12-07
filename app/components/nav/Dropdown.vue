<template>
    <div ref="containerRef" class="relative">
        <slot name="trigger" :is-open="isOpen" :toggle="toggle" />
        <Transition name="nav-dropdown">
            <div v-if="isOpen" class="absolute bottom-full left-1/2 z-20 mb-2 w-max min-w-full -translate-x-1/2">
                <slot name="panel" :close="close" />
            </div>
        </Transition>
    </div>
</template>

<script setup lang="ts">
const isOpen = ref(false);
const containerRef = ref<HTMLElement | null>(null);

function toggle() {
    isOpen.value = !isOpen.value;
}

function close() {
    isOpen.value = false;
}

function handleClickOutside(event: MouseEvent) {
    if (containerRef.value && !containerRef.value.contains(event.target as Node)) close();
}

onMounted(() => document.addEventListener("click", handleClickOutside));
onUnmounted(() => document.removeEventListener("click", handleClickOutside));
</script>

<style>
.nav-dropdown-enter-from,
.nav-dropdown-leave-to {
    @apply opacity-0 translate-y-[10px];
}

.nav-dropdown-enter-to,
.nav-dropdown-leave-from {
    @apply opacity-100 translate-y-0;
}
</style>
