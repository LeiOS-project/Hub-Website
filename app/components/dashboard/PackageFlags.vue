<script setup lang="ts">
import type { AdminPackage, AdminPackageFlag } from "~/utils/adminTypes";

/** The flags of a package in a table (hidden, deprecated, system-managed). */
defineProps<{
	pkg: Pick<AdminPackage, "flags" | "moderation_note">;
}>();

const FLAG_STYLES: Record<
	AdminPackageFlag,
	{ label: string; color: "error" | "warning" | "neutral"; icon: string }
> = {
	HIDDEN: { label: "Hidden", color: "error", icon: "i-lucide-eye-off" },
	DEPRECATED: { label: "Deprecated", color: "warning", icon: "i-lucide-archive" },
	"SYSTEM-MANAGED": { label: "System", color: "neutral", icon: "i-lucide-cpu" },
};
</script>

<template>
	<div v-if="pkg.flags.length" class="flex flex-wrap gap-1">
		<UTooltip
			v-for="flag in pkg.flags"
			:key="flag"
			:text="
				flag !== 'SYSTEM-MANAGED' && pkg.moderation_note
					? pkg.moderation_note
					: FLAG_STYLES[flag].label
			"
		>
			<UBadge
				:color="FLAG_STYLES[flag].color"
				:icon="FLAG_STYLES[flag].icon"
				variant="soft"
				size="sm"
			>
				{{ FLAG_STYLES[flag].label }}
			</UBadge>
		</UTooltip>
	</div>
	<span v-else class="text-slate-500">—</span>
</template>
