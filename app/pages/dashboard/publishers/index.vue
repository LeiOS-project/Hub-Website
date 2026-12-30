<script setup lang="ts">
import type { DropdownMenuItem, TableColumn } from "@nuxt/ui";
import type { FilterFn } from "@tanstack/vue-table";
import type { Publisher } from "~/utils/types";

definePageMeta({
	layout: "dashboard",
});

useSeoMeta({
	title: "Publishers | LeiOS Hub",
	description: "Manage your publishers",
});

const toast = useToast();

const publisherTableColumns: TableColumn<Publisher>[] = [
	{ accessorKey: "name", header: "Publisher" },
	{ accessorKey: "maintainer_contact_name", header: "Maintainer" },
	{ accessorKey: "verified_at", header: "Verified" },
	{ accessorKey: "created_at", header: "Created" },
	{ id: "actions", header: "", enableSorting: false, enableHiding: false },
];

const publishers = await useAPILazyAsyncData<Publisher[]>("/dashboard/publishers", async () => {
	const res = await useAPI((api) =>
		api.getPublishers({ query: { onlyMembershipByMe: "true", limit: 100 } }),
	);
	if (!res.success) {
		toast.add({ title: "Failed to load publishers", description: res.message, color: "error" });
		return [];
	}
	return res.data.items;
});

/** Finds publishers by their display name as well as their name. */
const matchesName: FilterFn<Publisher> = (row, _columnId, filterValue) => {
	const search = String(filterValue ?? "")
		.trim()
		.toLowerCase();
	return [row.original.display_name, row.original.name].some((name) =>
		name.toLowerCase().includes(search),
	);
};

function getRowActions(publisher: Publisher): DropdownMenuItem[][] {
	return [
		[
			{
				label: "Manage",
				icon: "i-lucide-settings",
				to: `/dashboard/publishers/${publisher.name}`,
			},
			{
				label: "Members",
				icon: "i-lucide-users",
				to: `/dashboard/publishers/${publisher.name}/members`,
			},
		],
		[
			{
				label: "Public profile",
				icon: "i-lucide-external-link",
				to: `/publishers/${publisher.name}`,
			},
		],
	];
}
</script>

<template>
    <UDashboardPanel>
        <template #header>
            <DashboardPageHeader
                title="Publishers"
                icon="i-lucide-building"
                description="Manage the publishers you are a member of."
            />
        </template>

        <template #body>
            <DashboardPageBody>
                <DashboardEmailVerificationNotice
                    reason="You need a confirmed address to create a publisher."
                />

                <DashboardDataTable
                    :data="publishers.data"
                    :columns="publisherTableColumns"
                    :loading="publishers.loading"
                    :filters="[
                        {
                            column: 'name',
                            type: 'text',
                            placeholder: 'Search publishers...',
                            icon: 'i-lucide-search',
                            filterFn: matchesName,
                        },
                    ]"
                    empty-title="No publishers"
                    empty-description="Create your first publisher to get started."
                    empty-icon="i-lucide-building"
                    @refresh="publishers.refresh()"
                >
                    <template #header-right>
                        <UButton
                            label="New Publisher"
                            icon="i-lucide-plus"
                            color="primary"
                            to="/dashboard/publishers/new"
                        />
                    </template>

                    <template #name-cell="{ row }">
                        <DashboardPublisherName :publisher="row.original" />
                    </template>

                    <template #maintainer_contact_name-cell="{ row }">
                        <span class="text-slate-300 text-sm">
                            {{ row.original.maintainer_contact_name || '—' }}
                        </span>
                    </template>

                    <template #verified_at-cell="{ row }">
                        <UTooltip
                            v-if="row.original.verified_at"
                            :text="`Verified ${formatDate(row.original.verified_at)}`"
                        >
                            <UBadge color="primary" variant="soft" icon="i-lucide-badge-check">Verified</UBadge>
                        </UTooltip>
                        <span v-else class="text-sm text-slate-500">—</span>
                    </template>

                    <template #created_at-cell="{ row }">
                        <span class="whitespace-nowrap text-sm text-slate-400">
                            {{ formatDate(row.original.created_at) }}
                        </span>
                    </template>

                    <template #actions-cell="{ row }">
                        <div class="flex justify-end">
                            <UDropdownMenu
                                :ui="{ viewport: 'main-bg-color' }"
                                :items="getRowActions(row.original)"
                            >
                                <UButton
                                    icon="i-lucide-more-horizontal"
                                    color="neutral"
                                    variant="ghost"
                                    size="xs"
                                    aria-label="More actions"
                                />
                            </UDropdownMenu>
                        </div>
                    </template>

                    <template #empty-actions>
                        <UButton
                            label="Create Publisher"
                            color="primary"
                            to="/dashboard/publishers/new"
                        />
                    </template>
                </DashboardDataTable>
            </DashboardPageBody>
        </template>
    </UDashboardPanel>
</template>
