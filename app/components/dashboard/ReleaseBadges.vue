<script setup lang="ts">
/** The latest version per architecture of a package in one channel, for tables. */
const props = defineProps<{
	release: { amd64: string | null; arm64: string | null };
	channel: "stable" | "testing";
}>();

const builds = computed(() =>
	(["amd64", "arm64"] as const).flatMap((arch) => {
		const version = props.release[arch];
		return version ? [{ arch, version }] : [];
	}),
);
</script>

<template>
	<div v-if="builds.length" class="flex flex-wrap gap-1">
		<UBadge
			v-for="build in builds"
			:key="build.arch"
			:color="channel === 'stable' ? 'success' : 'warning'"
			variant="soft"
			size="sm"
		>
			{{ build.arch }} {{ build.version }}
		</UBadge>
	</div>
	<span v-else class="text-slate-500">—</span>
</template>
