<script lang="ts">
	import '../app.css';
	import Bar from './components/Bar.svelte';
	import Footer from './components/Footer.svelte';
	import { page } from '$app/state';

	let { children } = $props();
</script>

<div class="flex min-h-screen flex-col md:flex-row">
	<!-- Desktop: sticky sidebar. Mobile: full header, home page only. -->
	<aside
		class="shrink-0 md:sticky md:top-0 md:block md:h-screen md:w-1/4 md:min-w-60 md:max-w-sm {page.url.pathname === '/'
			? 'block'
			: 'hidden'}"
	>
		<Bar />
	</aside>

	<main class="min-w-0 flex-1 px-5 py-10 sm:px-8 md:px-12 lg:px-16 lg:py-14">
		<div class="mx-auto max-w-6xl">
			{@render children()}
			<Footer />
		</div>
	</main>
</div>
