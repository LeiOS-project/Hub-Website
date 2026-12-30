<script setup lang="ts">
import type { DropdownMenuItem, TableColumn } from "@nuxt/ui";
import type { FilterFn } from "@tanstack/vue-table";
import type { GetPackagesResponses } from "@/api-client/types.gen";
import { useAPI } from "@/composables/useAPI";
import type { Publisher } from "~/utils/types";

type DevPackage = GetPackagesResponses[200]["data"]["items"][number];

definePageMeta({
	layout: "dashboard",
});

useSeoMeta({
	title: "Packages | LeiOS Hub",
	description: "Manage your packages",
});

const toast = useToast();

const packageTableColumns: TableColumn<DevPackage>[] = [
	{ accessorKey: "fullname", header: "Package" },
	{ accessorKey: "publisher_id", header: "Publisher" },
	{ accessorKey: "flags", header: "Flags" },
	{ id: "stable", header: "Stable" },
	{ id: "testing", header: "Testing" },
	{ accessorKey: "last_release_at", header: "Last Release" },
	{ id: "actions", header: "", enableSorting: false, enableHiding: false },
];

const packages = await useAPIAsyncData(`/dev/packages`, async () => {
	const res = await useAPI((api) =>
		api.getPackages({ query: { onlyMembershipByMe: "true", limit: 100 } }),
	);
	if (!res.success) {
		toast.add({ title: "Failed to load packages", description: res.message, color: "error" });
		return [];
	}
	return res.data.items;
});

const { data: publishers } = await useAPILazyAsyncData<Publisher[]>(
	"package-publishers-filter",
	async () => {
		const res = await useAPI((api) =>
			api.getPublishers({ query: { onlyMembershipByMe: "true", limit: 100 } }),
		);
		if (!res.success) return [];
		return res.data.items;
	},
);

const publisherFilterOptions = computed(() =>
	(publishers.value || []).map((p) => ({
		label: p.display_name,
		value: p.id,
	})),
);

/** A role on a single package doesn't open its publisher's dashboard page, only the public one. */
function publisherLink(pkg: DevPackage) {
	const isMember = (publishers.value || []).some((p) => p.id === pkg.publisher_id);
	return `${isMember ? "/dashboard" : ""}/publishers/${packagePublisherName(pkg.fullname)}`;
}

/** Finds packages by their display name as well as their full name. */
const matchesName: FilterFn<DevPackage> = (row, _columnId, filterValue) => {
	const search = String(filterValue ?? "")
		.trim()
		.toLowerCase();
	return [row.original.display_name, row.original.fullname].some((name) =>
		name.toLowerCase().includes(search),
	);
};

function getRowActions(pkg: DevPackage): DropdownMenuItem[][] {
	const homepage = safeHref(pkg.homepage_url);
	return [
		[
			{
				label: "Manage",
				icon: "i-lucide-settings",
				to: `/dashboard/packages/${pkg.fullname}`,
			},
			{
				label: "Releases",
				icon: "i-lucide-tags",
				to: `/dashboard/packages/${pkg.fullname}/releases`,
			},
		],
		[
			{
				label: "Public page",
				icon: "i-lucide-external-link",
				to: `/explore/${pkg.fullname}`,
			},
			...(homepage
				? [
						{
							label: "Homepage",
							icon: "i-lucide-globe",
							to: homepage,
							target: "_blank",
						},
					]
				: []),
		],
	];
}
</script>

<template>
    <UDashboardPanel>
        <template #header>
            <DashboardPageHeader
                title="Packages"
                icon="i-lucide-package"
                description="Manage your packages"
            />
        </template>

        <template #body>
            <DashboardPageBody>
                <DashboardDataTable
                    :data="packages.data"
                    :columns="packageTableColumns"
                    :loading="packages.loading"
                    :filters="[
                        {
                            column: 'fullname',
                            type: 'text',
                            placeholder: 'Search packages...',
                            icon: 'i-lucide-search',
                            filterFn: matchesName,
                        },
                        {
                            column: 'publisher_id',
                            type: 'select',
                            placeholder: 'All Publishers',
                            icon: 'i-lucide-building',
                            options: publisherFilterOptions,
                        },
                    ]"
                    empty-title="No packages"
                    empty-description="Create the first package to get started."
                    empty-icon="i-lucide-package"
                    @refresh="packages.refresh()"
                >
                    <template #header-right>
                        <UButton
                            label="New Package"
                            icon="i-lucide-plus"
                            color="primary"
                            to="/dashboard/packages/new"
                        />
                    </template>

                    <template #fullname-cell="{ row }">
                        <DashboardPackageName :pkg="row.original" />
                    </template>

                    <template #publisher_id-cell="{ row }">
                        <DashboardPackagePublisher
                            :pkg="row.original"
                            :to="publisherLink(row.original)"
                        />
                    </template>

                    <template #stable-cell="{ row }">
                        <DashboardReleaseBadges :release="row.original.latest_stable_release" channel="stable" />
                    </template>

                    <template #testing-cell="{ row }">
                        <DashboardReleaseBadges :release="row.original.latest_testing_release" channel="testing" />
                    </template>

                    <template #flags-cell="{ row }">
                        <DashboardPackageFlags :pkg="row.original" />
                    </template>

                    <template #last_release_at-cell="{ row }">
                        <UTooltip
                            v-if="row.original.last_release_at"
                            :text="formatDate(row.original.last_release_at)"
                        >
                            <span class="whitespace-nowrap text-sm text-slate-400">
                                {{ formatDay(row.original.last_release_at) }}
                            </span>
                        </UTooltip>
                        <span v-else class="text-slate-500">—</span>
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
                            label="Create Package"
                            color="primary"
                            to="/dashboard/packages/new"
                        />
                    </template>
                </DashboardDataTable>

            </DashboardPageBody>
        </template>
    </UDashboardPanel>

</template>
