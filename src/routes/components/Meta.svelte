<!-- Page title, description, and the preview card shown when a link is shared (LinkedIn, iMessage, Discord...). -->
<script lang="ts">
    import { page } from "$app/state";

    let { title, description }: { title: string; description: string } = $props();

    // Previews need full URLs. Change this if the site moves to its own domain.
    const SITE = "https://soaphia14.github.io";
    const url = $derived(SITE + page.url.pathname);
</script>

<svelte:head>
    <title>{title}</title>
    <meta name="description" content={description} />

    <meta property="og:type" content="website" />
    <meta property="og:site_name" content="Sophia Liu" />
    <meta property="og:title" content={title} />
    <meta property="og:description" content={description} />
    <meta property="og:url" content={url} />
    <meta property="og:image" content="{SITE}/og.jpg" />
    <meta property="og:image:width" content="1200" />
    <meta property="og:image:height" content="630" />
    <meta property="og:image:alt" content="Sophia Liu, CS @ Cornell" />
    <meta name="twitter:card" content="summary_large_image" />
</svelte:head>
