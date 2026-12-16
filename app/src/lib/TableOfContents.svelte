<script>
	// Sidebar table of contents for case study pages.
	// Built from the page's h2/h3 headings after each navigation; highlights the section in view.
	import { afterNavigate } from '$app/navigation';
	import { onMount, tick } from 'svelte';
	import ArrowLeft from 'carbon-icons-svelte/lib/ArrowLeft.svelte';

	// headings that only label a side column, not a section of the story
	const SKIP = '.case-study__container > div:not(:first-child) h2';
	// distance from the top of the viewport where a heading counts as "current" (below the fixed navbar)
	const ACTIVE_OFFSET = 140;

	let items = [];
	let activeId = '';
	let nav;
	// how far the sidebar is pushed up so it never sits on top of the footer
	let liftBy = 0;

	const slugify = (text) =>
		text
			.toLowerCase()
			.replace(/&/g, 'and')
			.replace(/[^a-z0-9]+/g, '-')
			.replace(/^-|-$/g, '');

	function collect() {
		const root = document.querySelector('.case-study');
		if (!root) return [];
		const skipped = new Set(root.querySelectorAll(SKIP));
		const used = new Set();
		return [...root.querySelectorAll('h2, h3')]
			.filter((h) => !skipped.has(h) && h.textContent.trim())
			.map((h) => {
				const label = h.textContent.trim().replace(/:$/, '');
				if (!h.id) {
					let id = slugify(label) || 'section';
					while (used.has(id) || document.getElementById(id)) id += '-2';
					h.id = id;
				}
				used.add(h.id);
				return { id: h.id, label, level: h.tagName === 'H2' ? 2 : 3, el: h };
			});
	}

	function updateActive() {
		let current = items[0]?.id ?? '';
		for (const item of items) {
			if (item.el.getBoundingClientRect().top <= ACTIVE_OFFSET) current = item.id;
			else break;
		}
		// at the very bottom, the last section is the one being read
		const doc = document.scrollingElement || document.documentElement;
		if (items.length && doc.scrollTop + window.innerHeight >= doc.scrollHeight - 4) {
			current = items[items.length - 1].id;
		}
		activeId = current;
		avoidFooter();
	}

	function avoidFooter() {
		const footer = document.querySelector('footer');
		if (!nav || !footer) return (liftBy = 0);
		const navBottom = nav.offsetTop + nav.offsetHeight;
		const footerTop = footer.getBoundingClientRect().top;
		liftBy = Math.max(0, navBottom + 24 - footerTop);
	}

	let frame;
	function onScroll() {
		cancelAnimationFrame(frame);
		frame = requestAnimationFrame(updateActive);
	}

	// whether the visitor arrived here from another page of this site (then "back" can use history)
	let cameFromSite = false;

	afterNavigate(async (navigation) => {
		cameFromSite = !!navigation.from && navigation.type !== 'enter';
		await tick();
		items = collect();
		updateActive();
	});

	onMount(() => {
		// capture so it works whichever element is the scroll container
		window.addEventListener('scroll', onScroll, { capture: true, passive: true });
		window.addEventListener('resize', onScroll, { passive: true });
		return () => {
			window.removeEventListener('scroll', onScroll, { capture: true });
			window.removeEventListener('resize', onScroll);
			cancelAnimationFrame(frame);
		};
	});

	// lazy images above the target can load mid-scroll and push it down,
	// so after each scroll settles, check where the heading landed and correct (a few times at most)
	function scrollToHeading(el, attempts = 3) {
		el.scrollIntoView({ behavior: 'smooth', block: 'start' });
		if (attempts <= 1) return;
		let timer;
		const settle = () => {
			clearTimeout(timer);
			timer = setTimeout(() => {
				window.removeEventListener('scroll', settle, { capture: true });
				const offset = el.getBoundingClientRect().top - parseFloat(getComputedStyle(el).scrollMarginTop || '0');
				if (Math.abs(offset) > 8) scrollToHeading(el, attempts - 1);
			}, 150);
		};
		window.addEventListener('scroll', settle, { capture: true, passive: true });
		settle();
	}

	function back(event) {
		if (!cameFromSite) return; // plain link to the home page
		event.preventDefault();
		history.back();
	}

	function go(event, item) {
		event.preventDefault();
		scrollToHeading(item.el);
		history.replaceState(history.state, '', `#${item.id}`);
		activeId = item.id;
	}
</script>

{#if items.length > 2}
	<nav class="toc" aria-label="On this page" bind:this={nav} style:translate="0 {-liftBy}px">
		<a class="toc__back" href="/" on:click={back}><ArrowLeft size={16} aria-hidden="true" />Back</a>
		<p class="toc__title">On this page</p>
		<ol>
			{#each items as item (item.id)}
				<li class="toc__item toc__item--h{item.level}">
					<a
						href="#{item.id}"
						class:active={item.id === activeId}
						aria-current={item.id === activeId ? 'location' : undefined}
						on:click={(e) => go(e, item)}>{item.label}</a
					>
				</li>
			{/each}
		</ol>
	</nav>
{/if}

<style>
	.toc {
		display: none;
	}

	/* only where there's room beside the content */
	@media (min-width: 1200px) {
		.toc {
			display: block;
			position: fixed;
			top: 110px;
			left: 24px;
			width: 220px;
			max-height: calc(100vh - 140px);
			overflow-y: auto;
			z-index: 10;
			padding: 4px 0;
		}
	}

	.toc__back {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		margin: 0 0 24px 14px;
		font-size: var(--font-small);
		font-weight: 700;
		color: var(--body-color);
		text-decoration: none;
		transition:
			color 0.15s ease-out,
			gap 0.15s ease-out;
	}

	.toc__back :global(svg) {
		fill: currentColor;
	}

	.toc__back:hover {
		color: var(--cta-color);
		gap: 10px;
	}

	.toc__title {
		font-size: var(--font-small);
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		color: rgb(94, 94, 94);
		margin-bottom: 10px;
		padding-left: 14px;
	}

	ol {
		list-style: none;
		padding: 0;
		margin: 0;
		border-left: 2px solid rgba(0, 0, 0, 0.08);
	}

	.toc__item a {
		display: block;
		margin-left: -2px;
		border-left: 2px solid transparent;
		padding: 5px 0 5px 14px;
		font-size: var(--font-small);
		line-height: 1.35;
		color: rgb(110, 110, 110);
		text-decoration: none;
		transition:
			color 0.15s ease-out,
			border-color 0.15s ease-out;
	}

	.toc__item--h2 a {
		font-weight: 700;
		margin-top: 6px;
	}

	.toc__item--h3 a {
		padding-left: 26px;
	}

	.toc__item a:hover {
		color: var(--body-color);
	}

	.toc__item a.active {
		color: var(--cta-color);
		border-left-color: var(--cta-color);
	}
</style>
