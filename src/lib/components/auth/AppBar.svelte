<script lang="ts">
  import Lock from '@lucide/svelte/icons/lock';
  import ScanQrCode from '@lucide/svelte/icons/scan-qr-code';
  import Settings from '@lucide/svelte/icons/settings';
  import appIconUrl from '../../../../assets/brand/icons/authenticator-2fa-icon.svg?url';
  import { authenticatorVault as vault } from '../../state/authenticator.svelte';
  import { tr } from '../../i18n/messages';

  interface Props {
    onscan: (event: MouseEvent) => void;
    onsettings: (event: MouseEvent) => void;
    scanDisabled?: boolean;
    scanning?: boolean;
  }

  let { onscan, onsettings, scanDisabled = false, scanning = false }: Props = $props();
</script>

<header class="flex items-center gap-2 border-b border-base-200 px-3 py-2.5">
  <img class="size-5 shrink-0" src={appIconUrl} alt="" aria-hidden="true" draggable="false" />
  <h1 class="grow truncate text-base font-bold tracking-tight">{tr('appName')}</h1>

  {#if vault.passwordProtected}
    <button
      class="btn btn-ghost btn-sm btn-circle"
      type="button"
      aria-label={tr('lock')}
      title={tr('lock')}
      onclick={() => vault.lock()}
    >
      <Lock size={18} aria-hidden="true" />
    </button>
  {/if}
  <button
    class="btn btn-ghost btn-sm btn-circle"
    type="button"
    aria-label={tr('scanQrCode')}
    title={tr('scanQrCode')}
    disabled={scanDisabled}
    onclick={onscan}
  >
    {#if scanning}
      <span class="loading loading-spinner loading-xs" aria-hidden="true"></span>
    {:else}
      <ScanQrCode size={18} aria-hidden="true" />
    {/if}
  </button>
  <button
    class="btn btn-ghost btn-sm btn-circle relative"
    type="button"
    aria-label={vault.syncEnabled && vault.syncError ? `${tr('settings')}: ${tr('syncErrorStatus')}` : tr('settings')}
    title={vault.syncEnabled && vault.syncError ? tr('syncErrorStatus') : tr('settings')}
    onclick={onsettings}
  >
    <Settings size={18} aria-hidden="true" />
    {#if vault.syncEnabled && vault.syncError}
      <span class="absolute end-1 top-1 size-2 rounded-full bg-warning" aria-hidden="true"></span>
    {/if}
  </button>
</header>
