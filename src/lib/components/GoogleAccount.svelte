<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { isTauriRuntime } from '$lib/db';
	import { isMobileTauriRuntime } from '$lib/domain/notifications';
	import { t } from '$lib/i18n';
	import { syncStore } from '$lib/stores/sync.svelte';
	import { uiStore } from '$lib/stores/ui.svelte';

	let { onContinue }: { onContinue?: () => void } = $props();
	const desktop = isTauriRuntime() && !isMobileTauriRuntime();
	const configured = $derived(desktop && Boolean(syncStore.gdriveClientId.trim()));

	async function login() {
		if (await syncStore.signIn()) onContinue?.();
	}
</script>

<div class="space-y-3 rounded-2xl border bg-card/90 p-5 text-card-foreground shadow-sm backdrop-blur-xl">
	{#if onContinue}
		<h2 id="onboarding-title" class="text-2xl font-semibold tracking-tight">Wisp</h2>
	{:else}
		<h3 class="text-sm font-semibold">{t('accountTitle')}</h3>
	{/if}
	{#if syncStore.profile || syncStore.isGoogleConnected}
		<p class="break-all text-sm font-medium">{syncStore.profile?.email ?? t('syncGoogleConnected')}</p>
		<p class="text-xs leading-relaxed text-muted-foreground">{t('googleLogoutHint')}</p>
		<div class="flex flex-wrap gap-2">
			<Button type="button" size="sm" onclick={() => uiStore.setSettingsSection('sync')}>
				{t('sectionSync')}
			</Button>
			<Button type="button" size="sm" variant="outline" disabled={syncStore.isSyncing}
				onclick={() => syncStore.signOut()}>{t('googleLogout')}</Button>
		</div>
	{:else}
		<p class="text-sm leading-relaxed text-muted-foreground">{t('localAccountHint')}</p>
		{#if syncStore.signingIn}
			<p role="status" class="text-sm">{t('googleWaiting')}</p>
			<Button type="button" variant="outline" onclick={() => syncStore.cancelSignIn()}>{t('cancel')}</Button>
		{:else}
			<Button type="button" class="w-full rounded-xl" disabled={!configured || syncStore.isSyncing}
				onclick={login}>{t('googleLogin')}</Button>
			{#if !configured}
				<p class="text-xs text-muted-foreground">{desktop ? t('googleBuildMissing') : t('googleDesktopOnly')}</p>
			{/if}
		{/if}
		{#if syncStore.accountError}
			<p role="alert" class="text-xs text-destructive">{t('googleLoginFailed')}</p>
		{/if}
		{#if onContinue}
			<Button type="button" variant="outline" class="w-full rounded-xl" onclick={() => {
				syncStore.cancelSignIn();
				onContinue?.();
			}}>{t('continueOffline')}</Button>
		{/if}
	{/if}
</div>
