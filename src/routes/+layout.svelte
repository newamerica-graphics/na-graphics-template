<script>
  import { onMount, tick } from 'svelte';

  let { children } = $props();

  function debounce(fn, delay) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), delay);
    };
  }

  function reportHeight() {
    const height = document.documentElement.scrollHeight;
    window.parent.postMessage({ type: 'na-graphics-height', height }, '*');
  }

  onMount(async () => {
    await tick();
    reportHeight();
    const debouncedReport = debounce(reportHeight, 100);
    window.addEventListener('resize', debouncedReport);
    return () => window.removeEventListener('resize', debouncedReport);
  });
</script>

{#if children}
  {@render children()}
{/if}