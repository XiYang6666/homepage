<template>
    <NavDropdown>
        <template #trigger="{ isOpen, toggle }">
            <NavButton>
                <button
                    type="button"
                    class="flex h-full w-full items-center gap-1 px-2"
                    :aria-expanded="isOpen"
                    aria-haspopup="menu"
                    @click="toggle"
                >
                    <span class="min-w-0 flex-1 truncate text-left">线路: {{ currentLineName ?? "未知" }}</span>
                    <Icon
                        name="material-symbols:keyboard-arrow-up"
                        class="shrink-0 transition-transform duration-300"
                        :class="isOpen ? 'rotate-180' : 'rotate-0'"
                    />
                </button>
            </NavButton>
        </template>

        <template #panel>
            <div class="overflow-hidden rounded-xl border-2 border-zinc-600 bg-zinc-900/90">
                <ul class="w-full" role="menu" aria-label="选择线路">
                    <li
                        v-for="([name, url], index) in lineEntries"
                        :key="name"
                        class="relative h-8 w-full border-zinc-600 text-nowrap transition-colors duration-300 hover:bg-slate-600"
                        :class="index !== 0 ? 'border-t' : ''"
                        role="none"
                    >
                        <span
                            v-if="name === currentLineName"
                            class="absolute left-0 top-0 ml-2 flex h-full items-center justify-center"
                        >
                            <Icon name="material-symbols:arrow-forward-ios-rounded" />
                        </span>
                        <a
                            :href="makeLineLink(url)"
                            class="flex h-full w-full items-center justify-center"
                            :class="name === currentLineName ? 'pointer-events-none' : ''"
                            role="menuitem"
                            :aria-current="name === currentLineName ? 'page' : undefined"
                        >
                            {{ name }}
                        </a>
                    </li>
                </ul>
            </div>
        </template>
    </NavDropdown>
</template>

<script setup lang="ts">
import type { LineNavItem } from "~~/shared/types/navItem";

const props = defineProps<{
    navItem: LineNavItem;
}>();

const lineEntries = Object.entries(props.navItem.lines);
const currentUrl = useRequestURL();
const currentHost = currentUrl.host;
const [currentLineName] = lineEntries.findLast(([, url]) => URL.parse(url)?.host === currentHost) ?? [];

function makeLineLink(rawLink: string): string {
    const resultUrl = new URL(currentUrl);
    const newUrl = URL.parse(rawLink)!;
    resultUrl.hostname = newUrl.hostname;
    resultUrl.port = newUrl.port;
    return resultUrl.toJSON();
}
</script>
