<script>
  import { onMount } from 'svelte';

  let { children } = $props();

  function measureHeight() {
    document.documentElement.style.height = 'auto'; // reset height before measuring
    const height = Math.ceil(document.documentElement.getBoundingClientRect().height);
    window.parent.postMessage({ type: 'resize', height }, '*'); // message type = 'resize' per WP block
  }

  onMount(() => {
    window.addEventListener('load', measureHeight); // catch async content

    const resizeObserver = new ResizeObserver(() => measureHeight());
    resizeObserver.observe(document.documentElement);

    const handleResize = () => requestAnimationFrame(() => measureHeight());
    window.addEventListener('resize', handleResize); 
    return () => {
      window.removeEventListener('load', measureHeight);
      window.removeEventListener('resize', handleResize);
      resizeObserver.disconnect();
    };
  });
</script>

{#if children}
  {@render children()}
{/if}