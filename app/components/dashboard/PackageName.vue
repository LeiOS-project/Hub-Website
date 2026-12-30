<script setup lang="ts">
/** A package in a table: its display name, linked to its dashboard page, above its full name. */
defineProps<{
	pkg: { fullname: string; display_name: string };
}>();
</script>

<template>
	<div class="min-w-0 max-w-xs">
		<NuxtLink
			:to="`/dashboard/packages/${pkg.fullname}`"
			class="block truncate font-medium text-white hover:underline"
		>
			{{ pkg.display_name || pkg.fullname }}
		</NuxtLink>
		<p class="truncate font-mono text-xs text-slate-400">{{ pkg.fullname }}</p>
	</div>
</template>
