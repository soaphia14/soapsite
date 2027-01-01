<script lang="ts">
	import Meta from "./components/Meta.svelte";
	import Icon from "$lib/Icon.svelte";
	import { pinned, projects, wipProjects, yearSections, years, type Project } from "$lib/projects";
	import Button from "./components/Button.svelte";
	import ProjectCard from "./components/ProjectCard.svelte";
	import SectionHeading from "./components/SectionHeading.svelte";

	// null = All: Pinned, then a section per year. Picking a year shows just that year's
	// projects (pinned ones included) in one grid, with no headings.
	let year: number | null = $state(null);
	const yearProjects = $derived(projects.filter((p) => year !== null && p.years.includes(year)));

	const contactLink = "mx-1 inline-block align-middle text-soappink hover:text-notwhite";

	const yearBtn = "cursor-pointer py-1 underline-offset-8 transition-colors";
	const yearOn = "text-soappink underline decoration-2";
	const yearOff = "text-muted hover:text-notwhite";
</script>

<Meta title="Sophia Liu" description="Sophia Liu: Cornell CS undergrad. Projects in robotics, RL, and web dev, plus figure skating, crochet, and art." />

{#snippet grid(list: Project[])}
	<div class="@container flex flex-col gap-4">
		{#each list as project (project.slug)}
			<ProjectCard {project} />
		{/each}
	</div>
{/snippet}

<!-- Introduction -->
<section>
	<h1>Hello!</h1>
	<div class="grid gap-4 lg:grid-cols-[3fr_2fr]">
		<!-- Freeform intro -->
		<div class="card p-6 text-lg">
			<p>
				I'm <span class="text-soappink">Sophia Liu</span>, an undergraduate student studying Computer
				Science at Cornell University. I'm interested in full-stack development and autonomy.
			</p>
			<p>
				Outside of code: I love <a href="/pages/skating" class="link">figure skating</a>, guitar,
				dance, and <a href="/pages/art" class="link">digital art</a>!
			</p>
			<p>
				Always feel free to reach out!
				<span class="whitespace-nowrap">
					<a href="mailto:sl3632@cornell.edu" class={contactLink} aria-label="Email" title="Email"><Icon name="mail" /></a>
					<a href="https://www.linkedin.com/in/sophia-liu-cs/" target="_blank" rel="noopener" class={contactLink} aria-label="LinkedIn" title="LinkedIn"><Icon name="linkedin" /></a>
				</span>
				<!-- Résumé link goes here once there's a /resume page -->
			</p>
		</div>

		<!-- Profile -->
		<div class="card relative p-6">
			<dl class="space-y-3">
				<div>
					<dt class="text-sm text-muted">Studying</dt>
					<dd>B.S. Computer Science<br />Minors in Robotics &amp; ECE</dd>
				</div>
				<div>
					<dt class="text-sm text-muted">Currently</dt>
					<dd>Researcher @ <a href="https://traust.infosci.cornell.edu" target="_blank" rel="noopener" class="link">TrAuSt</a> Moonshot</dd>
					<dd>Intelligence subteam @ <a href="https://cuair.org/" target="_blank" rel="noopener" class="link" title="Cornell Unmanned Air Systems">CUAir</a></dd>
					<dd>General Outreach Director @ <a href="https://wicc.cornell.edu/#/" target="_blank" rel="noopener" class="link" title="Women in Computing at Cornell">WICC</a></dd>
					<dd>Competitive team @ <a href="https://www.cornellfigureskating.com/" target="_blank" rel="noopener" class="link" title="Cornell University Figure Skating Club">CUFSC</a></dd>
				</div>
			</dl>
			<!-- the cats live here now -->
			<p class="pointer-events-none absolute top-5 right-5 text-right text-xs leading-snug text-soappink/60 select-none" aria-hidden="true">
				/ᐠ - ˕ -マ Ⳋ<br />₍^. ̫.^₎⟆
			</p>
		</div>
	</div>
</section>

<!-- Projects -->
<section class="mt-14">
	<div class="mb-6 flex flex-wrap items-end justify-between gap-4">
		<SectionHeading class="mb-0">Projects</SectionHeading>
		<div class="flex gap-5" role="group" aria-label="Filter by year">
			<button class="{yearBtn} {year === null ? yearOn : yearOff}" onclick={() => (year = null)} aria-pressed={year === null}>
				All
			</button>
			{#each years as y}
				<button class="{yearBtn} {year === y ? yearOn : yearOff}" onclick={() => (year = y)} aria-pressed={year === y}>
					{y}
				</button>
			{/each}
		</div>
	</div>

	{#if year === null}
		<div class="space-y-12">
			{#if pinned.length}
				<div>
					<div class="mb-4 flex items-center gap-3">
						<h2 class="my-0 flex items-center gap-2 text-xl">
							<Icon name="pin" class="size-5 -rotate-12" /> Pinned
						</h2>
					</div>
					{@render grid(pinned)}
				</div>
			{/if}

			{#each yearSections as section (section.year)}
				<div>
					<div class="mb-4 flex items-center gap-3">
						<h2 class="my-0 text-xl">{section.year}</h2>
					</div>
					{@render grid(section.projects)}
				</div>
			{/each}
		</div>
	{:else}
		{@render grid(yearProjects)}
	{/if}
</section>

<!-- Future Projects: hidden for now. To bring it back, delete this line and the closing marker below.
<section class="mt-16">
	<SectionHeading class="mb-1">In the Works</SectionHeading>
	<p class="muted mb-6">To motivate myself to finish these :D</p>
	<div class="grid grid-cols-[repeat(auto-fill,minmax(16rem,1fr))] gap-4">
		{#each wipProjects as project}
			<div class="rounded-md border border-dashed border-white/20 p-5">
				<p class="font-display text-lg text-soappink">{project.title}</p>
				<p class="mt-0.5 text-notwhite/80">{project.summary}</p>
			</div>
		{/each}
	</div>
</section>
-->

<!-- Nontechnical Section -->
<section class="mt-16 grid items-start gap-4 sm:grid-cols-2 xl:grid-cols-[13rem_1fr_1fr]">
	<div class="hidden xl:block">
		<p class="hand -rotate-6 text-3xl text-soappink">Nontechnical Things</p>
		<img src="/arrow.webp" alt="" class="mt-3 ml-16 h-12 w-24 rotate-40 -scale-x-100 opacity-80" />
	</div>
	<p class="hand -rotate-2 text-3xl text-soappink sm:col-span-2 xl:hidden">Nontechnical Things</p>

	<div class="grid gap-2">
		<Button href="/pages/skating" unicode="&#9976;">Figure Skating</Button>
		<Button href="/pages/crocheting" unicode="&#129526;">Crocheting</Button>
		<Button href="/pages/art" unicode="&#x1F3A8;">Art</Button>
	</div>

	<div class="card h-full p-5">
		<p class="mb-2 font-display text-xl text-soappink">Current recs</p>
		<dl class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1">
			<dt class="text-muted">Book</dt>
			<dd>ORV</dd>
			<dt class="text-muted">Song</dt>
			<dd>Devil by the Window by TXT</dd>
			<dt class="text-muted">TV</dt>
			<dd>Andor Season 2</dd>
		</dl>
	</div>
</section>
