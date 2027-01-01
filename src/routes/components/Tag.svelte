<script lang="ts">
    import type { Snippet } from "svelte";
    import type { TagColor } from "$lib/projects";

    let { children, color, url }: { children: Snippet; color?: TagColor; url?: string } = $props();

    // Tinted text; no color = the default gray.
    const tints: Record<TagColor, string> = {
        red: "text-red-200!",
        orange: "text-orange-200!",
        amber: "text-amber-200!",
        green: "text-emerald-200!",
        blue: "text-sky-200!",
        purple: "text-violet-200!",
        pink: "text-soappink!",
    };
</script>

{#if url}
    <a href={url} target="_blank" rel="noopener" class="pill hover:underline underline-offset-4 {color ? tints[color] : ''}">
        {@render children()}
    </a>
{:else}
    <span class="pill {color ? tints[color] : ''}">{@render children()}</span>
{/if}
