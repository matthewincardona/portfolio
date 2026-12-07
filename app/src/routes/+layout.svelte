<script>
	import { fly } from 'svelte/transition';
	import Navbar from '../lib/Navbar.svelte';
	import Footer from '../lib/Footer.svelte';
	import TableOfContents from '../lib/TableOfContents.svelte';
	import { afterNavigate } from '$app/navigation';
	import { onDestroy, tick } from 'svelte';

	// fade cards in as they scroll into view (styles: .reveal in global.css)
	const CARD_SELECTOR = '.card, .case-study__container > div, .case-study__row';
	let observer;

	afterNavigate(async () => {
		await tick();
		observer?.disconnect();
		observer = new IntersectionObserver(
			(entries) => {
				for (const entry of entries) {
					if (entry.isIntersecting) {
						entry.target.classList.add('is-visible');
						observer.unobserve(entry.target);
					}
				}
			},
			{ rootMargin: '0px 0px -10% 0px' }
		);
		for (const el of document.querySelectorAll(CARD_SELECTOR)) {
			if (el.classList.contains('is-visible')) continue;
			el.classList.add('reveal');
			observer.observe(el);
		}
	});

	onDestroy(() => observer?.disconnect());
</script>

<div class="bg-overlay">
	<Navbar />
	<TableOfContents />
	<main transition:fly={{ y: 200 }}>
		<slot />
	</main>
	<Footer />
</div>
