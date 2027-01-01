<script lang="ts">
    import type { Snippet } from "svelte";

    let { href, unicode, children }: { href: string; unicode: string; children: Snippet } = $props();
</script>

<a {href} class="card flex items-center gap-3 px-4 py-3 hover:border-soappink">
    <span class="w-6 text-center" aria-hidden="true">{@html unicode}</span>
    <span class="underline decoration-soappink/40 underline-offset-4">{@render children()}</span>
</a>
