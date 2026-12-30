<script setup lang="ts">
/** A publisher in a table: display name, linked to its dashboard page, badge and name. */
defineProps<{
	publisher: { name: string; display_name: string; verified_at: number | null };
}>();
</script>

<template>
	<div class="min-w-0">
		<div class="flex items-center gap-1.5">
			<NuxtLink
				:to="`/dashboard/publishers/${publisher.name}`"
				class="truncate font-medium text-white hover:underline"
			>
				{{ publisher.display_name || publisher.name }}
			</NuxtLink>
			<UTooltip v-if="publisher.verified_at" text="Verified publisher">
				<UIcon name="i-lucide-badge-check" class="size-4 shrink-0 text-primary-400" />
			</UTooltip>
		</div>
		<p class="truncate font-mono text-xs text-slate-400">{{ publisher.name }}</p>
	</div>
</template>
