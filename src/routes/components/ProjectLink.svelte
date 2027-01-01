<script lang="ts">
    import Icon from "$lib/Icon.svelte";
    import type { Link } from "$lib/projects";

    let { link }: { link: Link } = $props();

    const styles = {
        ext: { label: "Link", icon: "ext", tone: "hover:text-soappink" },
        github: { label: "GitHub", icon: "github", tone: "hover:text-soappink" },
        youtube: { label: "YouTube", icon: "youtube", tone: "hover:text-red-300" },
    } as const;

    const style = $derived(styles[link.type]);
    // External links open in a new tab, internal ones don't (unless set explicitly).
    const target = $derived(link.target ?? (link.url.startsWith("http") ? "_blank" : "_self"));
</script>

<a
    href={link.url}
    {target}
    rel={target === "_blank" ? "noopener" : undefined}
    class="inline-flex items-center gap-1.5 text-sm text-notwhite/80 underline decoration-white/25 underline-offset-4 {style.tone}"
>
    <Icon name={style.icon} />
    {link.name ?? style.label}
</a>
