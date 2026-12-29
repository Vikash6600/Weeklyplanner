<script lang="ts">
	import { t } from '$lib/i18n';
	import { uiStore as ui } from '$lib/stores/ui.svelte';
	import { plannerStore as planner } from '$lib/stores/planner.svelte';
	import { syncStore } from '$lib/stores/sync.svelte';
	import WeekDatePicker from './week/WeekDatePicker.svelte';
	import SpaceMenuContent from './navigation/SpaceMenuContent.svelte';
	import GoogleAccount from './GoogleAccount.svelte';
	import { pushBackLayer } from '$lib/domain/back-navigation';
	import X from 'lucide-svelte/icons/x';
	import ChevronLeft from 'lucide-svelte/icons/chevron-left';
	import ChevronRight from 'lucide-svelte/icons/chevron-right';
	import Search from 'lucide-svelte/icons/search';
	import Sparkles from 'lucide-svelte/icons/sparkles';
	import CalendarClock from 'lucide-svelte/icons/calendar-clock';
	import LayoutGrid from 'lucide-svelte/icons/layout-grid';
	import UserRound from 'lucide-svelte/icons/user-round';
	import Archive from 'lucide-svelte/icons/archive';
	import Printer from 'lucide-svelte/icons/printer';
	import Settings from 'lucide-svelte/icons/settings';
	import Database from 'lucide-svelte/icons/database';
	import Cloud from 'lucide-svelte/icons/cloud';
	import Eye from 'lucide-svelte/icons/eye';
	import EyeOff from 'lucide-svelte/icons/eye-off';
	import Folder from 'lucide-svelte/icons/folder';
	import RotateCcw from 'lucide-svelte/icons/rotate-ccw';

	let { workspace }: { workspace: () => void } = $props();
	type Panel = 'menu' | 'account' | 'blocks' | 'board' | 'spaces';
	let panel = $state<Panel | null>(null);
	let surface = $state<HTMLElement>();
	const wide = $derived(panel === 'blocks' || panel === 'board');
	const labels = $derived({
		menu: 'Wisp',
		account: t('accountTitle'),
		blocks: t('viewBlocksFull'),
		board: t('layoutLists'),
		spaces: t('archivedSpacesTab')
	});
	export function open(next: Panel = 'menu') {
		panel = next;
	}
	function close() {
		if (panel === 'account') syncStore.cancelSignIn();
		panel = null;
	}
	function run(action: () => void) {
		close();
		action();
	}
	function back() {
		if (panel === 'account') syncStore.cancelSignIn();
		panel = panel === 'menu' ? null : 'menu';
	}
	$effect(() => {
		if (!panel) return;
		surface?.focus();
		return pushBackLayer('wisp-tools', back);
	});
	function keys(e: KeyboardEvent) {
		if (
			!panel ||
			ui.selectedTaskId ||
			ui.settingsOpen ||
			ui.searchOpen ||
			ui.aiOpen ||
			e.defaultPrevented
		)
			return;
		if (e.key === 'Escape') {
			e.preventDefault();
			back();
		}
	}
</script>

<svelte:window onkeydown={keys} />
{#if panel}
	<div class="fixed inset-0 z-30 grid place-items-center bg-black/25 p-3 backdrop-blur-sm">
		<button class="absolute inset-0" aria-label={t('close')} onclick={close}></button>
		<div
			bind:this={surface}
			tabindex="-1"
			role="dialog"
			aria-modal="true"
			aria-label={labels[panel]}
			class="wisp-tools relative flex max-h-[95dvh] w-full flex-col overflow-hidden rounded-3xl border text-foreground outline-none {wide
				? 'h-full'
				: 'max-w-md'}"
		>
			<header class="flex flex-wrap items-center gap-2 border-b p-3">
				{#if panel !== 'menu'}<button aria-label={t('moreOptions')} onclick={back}>
						<ChevronLeft size={18} />
					</button>{/if}
				<h2 class="font-semibold text-lg">{labels[panel]}</h2>
				{#if panel === 'blocks'}
					<button aria-label={t('prevWeek')} onclick={() => planner.prevWeek()}>
						<ChevronLeft size={16} />
					</button>
					<WeekDatePicker />
					<button aria-label={t('nextWeek')} onclick={() => planner.nextWeek()}>
						<ChevronRight size={16} />
					</button>
					<button onclick={() => planner.goToToday()}>{t('today')}</button>
				{:else if panel === 'board'}
					<button onclick={() => open('spaces')}><Folder size={16} />{labels.spaces}</button>
				{/if}
				<button class="ml-auto" aria-label={t('close')} onclick={close}><X size={18} /></button>
			</header>
			{#if panel === 'blocks'}
				<div class="min-h-0 flex-1">
					{#await import('$lib/components/week/WeekPanel.svelte') then module}
						<module.default mode="blocks" />
					{/await}
				</div>
			{:else if panel === 'board'}
				<div class="min-h-0 flex-1">
					{#await import('$lib/components/lists/ListsPanel.svelte') then module}
						<module.default />
					{/await}
				</div>
			{:else if panel === 'spaces'}
				<div class="overflow-auto p-3"><SpaceMenuContent onClose={() => open('board')} /></div>
			{:else if panel === 'account'}
				<div class="overflow-auto p-4">
					<GoogleAccount onSync={() => run(() => ui.openSettings('sync'))} />
				</div>
			{:else}
				<div class="tools-grid grid grid-cols-2 gap-2 overflow-auto p-4 text-sm">
					<button class="col-span-2" onclick={() => open('account')}>
						<UserRound size={18} /><span class="truncate">
							{syncStore.profile?.email || t('accountTitle')}
						</span><ChevronRight size={16} class="ml-auto" />
					</button>
					<button onclick={() => run(() => ui.openSearch())}>
						<Search size={17} />{t('search')}
					</button>
					<button onclick={() => run(() => ui.toggleAi())}>
						<Sparkles size={17} />{t('aiAssistant')}
					</button>
					<button onclick={() => open('blocks')}><CalendarClock size={17} />{labels.blocks}</button>
					<button onclick={() => open('board')}><LayoutGrid size={17} />{labels.board}</button>
					<button onclick={() => open('spaces')}><Folder size={17} />{labels.spaces}</button>
					<button onclick={() => run(() => ui.openArchive())}>
						<Archive size={17} />{t('archiveTitle')}
					</button>
					<button onclick={() => run(() => ui.openPrintPreview())}>
						<Printer size={17} />{t('print')}
					</button>
					<button onclick={() => run(() => ui.openSettings('data'))}>
						<Database size={17} />{t('sectionData')}
					</button>
					<button onclick={() => run(() => ui.openSettings('sync'))}>
						<Cloud size={17} />{t('sectionSync')}
					</button>
					<button onclick={() => run(() => ui.openSettings('general'))}>
						<Settings size={17} />{t('settings')}
					</button>
					<button class="col-span-2" onclick={() => run(() => ui.toggleHideCompleted())}>
						{#if ui.hideCompleted}<Eye size={17} />{t('showCompleted')}{:else}<EyeOff
								size={17}
							/>{t('hideCompleted')}{/if}
					</button>
					{#if planner.overdueCount}<button
							class="col-span-2"
							onclick={() => run(() => planner.rolloverOverdue())}
						>
							<RotateCcw size={17} />{t('rolloverTitle')} ({planner.overdueCount})
						</button>{/if}
					<button class="col-span-2" onclick={() => run(workspace)}>
						{t('layoutWeek')} · {t('layoutSplit')} · {t('layoutLists')}<ChevronRight size={16} />
					</button>
				</div>
			{/if}
		</div>
	</div>
{/if}

<style>
	header > button,
	.tools-grid button {
		display: flex;
		align-items: center;
		gap: 0.65rem;
		padding: 0.55rem;
		border-radius: 14px;
		text-align: left;
		cursor: pointer;
	}
	.tools-grid button {
		background: var(--muted);
		padding: 0.85rem;
		overflow-wrap: anywhere;
	}
	header > button:hover,
	.tools-grid button:hover {
		background: var(--accent);
		color: var(--primary);
	}
	.tools-grid :global(svg) {
		flex-shrink: 0;
	}
</style>
