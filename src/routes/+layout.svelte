<script>
  import { onMount, tick } from 'svelte';

  let { children } = $props();

  function reportHeight() {
    const height = document.documentElement.scrollHeight;
    window.parent.postMessage({ type: 'na-graphics-height', height }, '*');
  }

  onMount(async () => {
    await tick();
    reportHeight();
    window.addEventListener('resize', reportHeight);
    return () => window.removeEventListener('resize', reportHeight);
  });
</script>

{#if children}
  {@render children()}
{/if}