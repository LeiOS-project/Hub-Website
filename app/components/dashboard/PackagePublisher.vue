<script setup lang="ts">
import type { AdminPackage } from "~/utils/adminTypes";

/** The publisher of a package in a table: linked display name and verified badge. */
defineProps<{
	pkg: Pick<AdminPackage, "fullname" | "publisher_display_name" | "publisher_verified_at">;
	to: string;
}>();
</script>

<template>
	<div class="flex items-center gap-1.5">
		<NuxtLink :to="to" class="truncate text-sm text-slate-300 hover:text-primary-400 hover:underline">
			{{ pkg.publisher_display_name || packagePublisherName(pkg.fullname) }}
		</NuxtLink>
		<UTooltip v-if="pkg.publisher_verified_at" text="Verified publisher">
			<UIcon name="i-lucide-badge-check" class="size-4 shrink-0 text-primary-400" />
		</UTooltip>
	</div>
</template>
