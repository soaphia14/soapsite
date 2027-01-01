<script lang="ts">
    import ProjectLink from "./ProjectLink.svelte";
    import Tag from "./Tag.svelte";
    import Banner from "./Banner.svelte";
    import { dateLabel, type Project } from "$lib/projects";

    let { project }: { project: Project } = $props();

    // The title goes to the project's first link (article, website or GitHub), if it has one.
    const main = $derived(project.links[0]);
    const target = $derived(main?.target ?? (main?.url.startsWith("http") ? "_blank" : "_self"));
</script>

<div class="lift">
    <div
        class="card flex flex-col overflow-hidden @xl:flex-row"
    >
        <!-- banner: on top when narrow, on the left when the list is wide enough -->
        <div class="relative h-44 shrink-0 overflow-hidden border-b border-white/10 bg-surface @xl:h-auto @xl:min-h-44 @xl:w-60 @xl:border-r @xl:border-b-0">
            <Banner
                {project}
                lazy
                card
                class="absolute inset-0 size-full object-cover"
            />
        </div>

        <div class="min-w-0 flex-1 p-5 @xl:px-6">
            <h3 class="mt-0 mb-0.5 text-2xl text-notwhite">
                {#if main}
                    <a href={main.url} {target} rel={target === "_blank" ? "noopener" : undefined}>{project.title}</a>
                {:else}
                    {project.title}
                {/if}
            </h3>
            <div class="flex flex-wrap gap-2">
                <Tag>{dateLabel(project)}</Tag>
                {#each project.tags as tag}
                    <Tag color={tag.color} url={tag.url}>{tag.name}</Tag>
                {/each}
            </div>
            <p class="mt-1.5 text-notwhite/90">
                {@html project.summary}
            </p>

            {#if project.links.length}
                <div class="mt-3 flex flex-wrap gap-x-5 gap-y-2">
                    {#each project.links as link}
                        <ProjectLink {link} />
                    {/each}
                </div>
            {/if}
        </div>
    </div>
</div>
