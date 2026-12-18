<script>
	import heroVideo from '$lib/assets/hero video 4.webm';
	import secondDesk from '$lib/assets/secondDesk.webp';
	import douxDolci2 from '$lib/assets/douxdolci2.webp';
	import missionThreads from '$lib/assets/missionThreads.webp';
	import sbc4eHub from '$lib/assets/sbc4eHub.webp';
	import ISTEPeerFeedbackTool from '$lib/assets/501 peer feedback tool cover.webp';
	import umamiVideo from '$lib/assets/umami walkthrough.webm';
	import ArrowRight from 'carbon-icons-svelte/lib/ArrowRight.svelte';
	import LogoGithub from 'carbon-icons-svelte/lib/LogoGithub.svelte';
	import LogoFigma from 'carbon-icons-svelte/lib/LogoFigma.svelte';
	import DocumentVideo from 'carbon-icons-svelte/lib/DocumentVideo.svelte';
	import Link from 'carbon-icons-svelte/lib/Link.svelte';
	import Code from 'carbon-icons-svelte/lib/Code.svelte';
	import ArrowLeft from 'carbon-icons-svelte/lib/ArrowLeft.svelte';

	// featured projects carousel: the active project sits in the middle, its neighbours to each side
	const projects = [
		{
			title: 'Mission Threads',
			tags: ['UX Researcher', 'UI Designer'],
			description:
				'Explore my redesign of Mission Threads, a knowledge base for proposal writers, with scannable search and contributor tools like AI-assisted uploads and expert-routed requests that keep content current.',
			href: '/mission-threads',
			img: missionThreads,
			alt: 'Mission Threads project preview'
		},
		{
			title: 'SBC4E Hub',
			tags: ['UI Designer', 'Design Systems'],
			description:
				'See how I designed the SBC4E Hub from scratch: a pitch-ready prototype of a platform for finding, sharing and planning with social and behavior change materials.',
			href: '/sbc4e-hub',
			img: sbc4eHub,
			alt: 'SBC4E Hub project preview'
		},
		{
			title: 'Freelance Web Design',
			tags: ['Founder', 'Web Designer'],
			description:
				'Explore projects from my freelance web design business, where I work one-on-one with a variety of clients to improve their online presence.',
			href: '/web-design',
			img: douxDolci2,
			alt: 'Web design project preview'
		}
		// to feature more, add entries here, e.g.:
		// {
		// 	title: 'iSchool Peer Feedback Tool',
		// 	tags: ['Project Manager'],
		// 	description:
		// 		'See the results of my senior dev project at RIT, creating a tool that automates and streamlines the peer review process for academic courses and faculty evaluations at the iSchool.',
		// 	href: '/ischool-peer-feedback-tool',
		// 	img: ISTEPeerFeedbackTool,
		// 	alt: 'iSchool peer feedback tool project preview'
		// },
		// {
		// 	title: 'Second Desk',
		// 	tags: ['Co-Founder', 'UX Engineer'],
		// 	description:
		// 		'Dive into my work on Second Desk, a Desktop-As-A-Service product that enables non-Windows users to stream Windows programs directly through their browser.',
		// 	href: '/second-desk',
		// 	img: secondDesk,
		// 	alt: 'Second Desk project preview'
		// }
	];

	// start with the middle project in the centre
	let active = Math.floor((projects.length - 1) / 2);

	// position of project i relative to the active one, wrapping around: -1 = left, 0 = centre, 1 = right
	function offsetOf(i, active) {
		const n = projects.length;
		let d = (((i - active) % n) + n) % n;
		if (d > n / 2) d -= n;
		return d;
	}

	function show(i) {
		active = ((i % projects.length) + projects.length) % projects.length;
	}

	// clicking anywhere on a side card (its button included) brings it to the centre instead of opening it
	function onCardClick(event, i) {
		if (i === active) return;
		event.preventDefault();
		event.stopPropagation();
		show(i);
	}
</script>

<svelte:head>
	<title>Matthew Incardona</title>
</svelte:head>

<section>
	<div class="hero-container">
		<!-- svelte-ignore a11y-media-has-caption -->
		<video src={heroVideo} id="heroVideo" autoplay="true" muted="true"></video>

		<div class="hero" id="hero">
			<div class="hero__inner" id="hero__inner">
				<p>
					<strong>Hi, I’m Matthew (⌐■_■)</strong><br />
				</p>
				<h1 class="hero__inner__title--des fade-down">
					<span>Product Designer</span>
					<span>Frontend Developer</span>
					<span>Entreprenuer</span>
				</h1>
			</div>
			<div class="hero__descr fade-up">
				<!-- <a href="#projects">
					<p>See My Work</p>
					<div class="hero__descr-icon">
						<ArrowDown size="20px" style="fill: var(--body-color)" />
					</div>
				</a> -->
			</div>
		</div>
	</div>
	<!-- Projects area -->
	<div class="projects">
		<section class="project-slider" id="projects" aria-label="Featured projects">
			<div class="project-container">
				{#each projects as project, i (project.href)}
					{@const offset = offsetOf(i, active)}
					<article
						class="project-card"
						class:project-card--active={offset === 0}
						class:project-card--hidden={Math.abs(offset) > 1}
						style:--offset={Math.max(-2, Math.min(2, offset))}
						aria-hidden={Math.abs(offset) > 1 ? 'true' : undefined}
						on:click|capture={(e) => onCardClick(e, i)}
					>
						<div class="project-container__left-panel">
							<h2>{project.title}</h2>
							<ul class="tag-container">
								{#each project.tags as tag}
									<li class="project-tag"><span>{tag}</span></li>
								{/each}
							</ul>
							<p class="project__descr">{project.description}</p>
							<a
								class="project__btn"
								href={project.href}
								tabindex={Math.abs(offset) > 1 ? -1 : undefined}
								aria-label={offset === 0 ? undefined : `Show ${project.title}`}
							>
								Open Project
								<ArrowRight size="20px" style="fill: var(--body-color)" />
							</a>
						</div>
						<div class="project-container__right-panel">
							<img class="project__img" src={project.img} alt={project.alt} />
						</div>
					</article>
				{/each}
			</div>
			{#if projects.length > 1}
				<div class="project-slider__controls">
					<button
						class="project-slider__arrow"
						aria-label="Previous project"
						on:click={() => show(active - 1)}><ArrowLeft size={20} aria-hidden="true" /></button
					>
					<button
						class="project-slider__arrow"
						aria-label="Next project"
						on:click={() => show(active + 1)}><ArrowRight size={20} aria-hidden="true" /></button
					>
				</div>
			{/if}
		</section>

		<!-- Extra Projects -->
		<!-- SVG for icon background color -->
		<svg width="0" height="0">
			<defs>
				<linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">
					<stop offset="0%" style="stop-color: #b444d0; stop-opacity: 1" />
					<stop offset="100%" style="stop-color: #58334a; stop-opacity: 1" />
				</linearGradient>
			</defs>
		</svg>

		<!-- <div class="extra-projects__card-grid-wrapper">
			<div style="display: flex; gap: .5em">
				<Code size="28px" style="fill: #101010; padding-top: 6px" />

				<h2 class="section-heading" style="text-align: left;">More Projects</h2>
			</div>
			<p class="extra-projects__intro">
				Side projects from over the years. <b>Click the icons</b> for repos, prototypes and demos.
			</p>
			<div class="extra-projects__card-grid">
				<div class="extra-projects__card">
					<div>
						<h3>Stations</h3>
						<p>
							A train-themed job board and tracker that rewards applying regularly with 'Trips'.
						</p>
						<p class="extra-projects__tech">Figma</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a
							href="https://www.figma.com/design/9BNgvfscJ59olfhXzo50kq/Stations--Public-?node-id=1-156&t=QpUBsA8XsPxCkVZq-1"
							target="_blank"
						>
							<LogoFigma size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Rochester Greenovation</h3>
						<p>
							This project was part of a two-week UX competition hosted by the Rochester Institute
							of Technology. It challenged students to create practical solutions for real clients.
						</p>
						<p class="extra-projects__tech">Figma</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="/rochester-greenovation" target="_blank">
							<Link size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Umami AI</h3>
						<p>A platform for creating and hosting gen AI personas that can take on any task.</p>
						<p class="extra-projects__tech">Svelte · ChatGPT API · Firebase</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="https://github.com/matthewincardona/umami-ai-public" target="_blank">
							<LogoGithub size="24px" style="fill: url(#gradient)" />
						</a>
						<a
							href="https://www.figma.com/proto/879Vqt1b66iVcWuSQucKxv/Umami-AI-UI?page-id=180%3A188&node-id=208-296&viewport=-1008%2C554%2C0.21&t=NvgxM7BGT0iPkcgZ-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=208%3A296"
							target="_blank"
						>
							<LogoFigma size="24px" style="fill: url(#gradient);" />
						</a>
						<a href={umamiVideo} target="_blank">
							<DocumentVideo size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Close Up</h3>
						<p>A private video-calling app for couples with a shared interactive artboard.</p>
						<p class="extra-projects__tech">WebRTC · HTML Canvas</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="https://github.com/matthewincardona/close-up" target="_blank">
							<LogoGithub size="24px" style="fill: url(#gradient);" />
						</a>
						<a href="https://close-up.pages.dev" target="_blank">
							<Link size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Jukebox</h3>
						<p>Lets anyone DJ for their friends, and only one person needs the app installed.</p>
						<p class="extra-projects__tech">Swift · Spotify API</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="https://github.com/matthewincardona/jukebox-ios" target="_blank">
							<LogoGithub size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Outta Time</h3>
						<p>A task manager with an ever-present countdown that keeps you on schedule.</p>
						<p class="extra-projects__tech">Kotlin</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="https://github.com/matthewincardona/outta-time" target="_blank">
							<LogoGithub size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
				<div class="extra-projects__card">
					<div>
						<h3>Secret Santa Planner</h3>
						<p>Creates Secret Santa groups with assignments hidden even from the organizer.</p>
						<p class="extra-projects__tech">Cloudflare Workers · D1</p>
					</div>
					<div class="extra-projects__card-toolbar">
						<a href="https://github.com/matthewincardona/secret-santa" target="_blank">
							<LogoGithub size="24px" style="fill: url(#gradient);" />
						</a>
						<a href="https://secret-santa.matthewincardona.com/" target="_blank">
							<Link size="24px" style="fill: url(#gradient);" />
						</a>
					</div>
				</div>
			</div>
		</div> -->
	</div>
</section>

<style>
	.hero-container {
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
		height: 100vh;
		max-height: 760px;
		min-height: 620px;
		padding-bottom: var(--slider-overlap);
		box-shadow: inset 0px 0px 30px -10px rgba(31, 25, 25, 0.249);
		overflow: hidden;
		width: 100%;
		/* keep the hero video's z-index inside the hero so it can't cover the cards */
		isolation: isolate;
		/* same brand glow + dot grid as the case study pages */
		background-color: #f4f4f5;
		background-image:
			radial-gradient(45% 420px at 20% 30%, rgba(151, 1, 222, 0.1), transparent 70%),
			radial-gradient(35% 380px at 80% 70%, rgba(228, 0, 102, 0.08), transparent 70%),
			radial-gradient(30% 320px at 55% 0%, rgba(58, 137, 182, 0.07), transparent 70%),
			radial-gradient(rgba(16, 16, 16, 0.07) 1px, transparent 1px);
		background-size:
			auto,
			auto,
			auto,
			22px 22px;
		background-repeat: no-repeat, no-repeat, no-repeat, repeat;
	}

	.hero {
		display: flex;
		flex-direction: column;
		row-gap: 2em;
		width: 100%;
		max-width: 1600px;
		padding: 0px 5% 0 5%;
	}

	@keyframes fade-in {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}

	@media (max-width: 1200px) {
		.hero {
			padding-top: 10%;
		}
	}

	@media (max-width: 768px) {
		.hero {
			padding-top: 15%;
			min-height: 70dvh;
			height: auto;
		}
	}

	#heroVideo {
		position: absolute;
		bottom: -3dvh;
		left: 8vw;
		width: 100vw;
		height: 80dvh;
		/* the video has a white background: multiply lets the hero backdrop show through it */
		mix-blend-mode: multiply;
	}

	:global(:root) {
		/* how far the project cards rise into the hero */
		--slider-overlap: 140px;
	}

	/* transparent where the cards overlap the hero, gray below it */
	.projects {
		position: relative;
		z-index: 2;
		margin-top: calc(-1 * var(--slider-overlap));
		margin-bottom: -60px;
		padding-bottom: clamp(48px, 6vw, 72px);
		background: linear-gradient(
			to bottom,
			transparent var(--slider-overlap),
			#f4f4f5 var(--slider-overlap)
		);
	}

	.project-slider {
		max-width: 1760px;
		margin: 0 auto;
		padding: 0 2.5%;
	}

	.project-slider__controls {
		display: flex;
		justify-content: flex-end;
		gap: 10px;
		margin-top: 4px;
	}

	.project-slider__arrow {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 44px;
		height: 44px;
		border-radius: 999px;
		background-color: #ffffff;
		border: 1px solid rgba(0, 0, 0, 0.1);
		box-shadow: rgba(0, 0, 0, 0.06) 0px 4px 12px -4px;
		cursor: pointer;
		transition:
			border-color 0.2s ease-out,
			opacity 0.2s ease-out;
	}

	.project-slider__arrow :global(svg) {
		fill: var(--body-color);
	}

	.project-slider__arrow:hover:not(:disabled) {
		border-color: var(--cta-color);
	}

	.project-slider__arrow:hover:not(:disabled) :global(svg) {
		fill: var(--cta-color);
	}

	.project-slider__arrow:disabled {
		opacity: 0.35;
		cursor: default;
	}

	h1 {
		transition: letter-spacing 0.8s cubic-bezier(0.77, 0.15, 0.07, 0.85);
		white-space: nowrap;
	}

	.hero__descr-icon {
		border-radius: 1000px;
		border: solid 2px #3a89b6;
		padding: 5px;
		margin-top: -10px;
		animation: entice ease-in-out 1s 0s both infinite alternate;
		width: 36px;
		height: 36px;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: auto;
		margin-top: -9px;
	}

	@keyframes entice {
		from {
			transform: translateY(0px);
		}
		to {
			transform: translateY(-5px);
		}
	}

	.hero__inner__title--des {
		background: url('$lib/assets/text-mask-des.webp');
		background-position: 0% 0%;
		background-size: 200%;
		background-clip: text;
		-webkit-background-clip: text;
		color: transparent;
		padding-top: 20px;
		margin-left: -8px;
	}

	.hero__inner__title--des span {
		display: block;
		margin-bottom: 10px;
	}

	@media (max-width: 768px) {
		.hero {
			margin-top: 50px;
		}

		.hero__inner {
			margin-top: auto;
			margin-right: auto;
		}

		.hero__inner__title--des {
			margin-left: -5px;
			white-space: normal;
		}

		#heroVideo {
			position: absolute;
			top: -32vw;
			left: -40vw;
			width: 100vw;
			height: 80dvh;
			transform: scale(1.8);
			z-index: 100;
		}
	}

	/* ================
EXTRA PROJECTS
=================*/

	.extra-projects__card-grid-wrapper {
		display: flex;
		flex-direction: column;
		margin: auto;
		max-width: 1200px;
		padding: 0px 5% 12dvh 5%;
		margin-top: 5dvh;
	}

	.extra-projects__intro {
		margin-bottom: 24px;
	}

	.extra-projects__card-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
		gap: 16px;
		width: 100%;
	}

	.extra-projects__card {
		background-color: rgba(114, 114, 114, 0.08);
		border-radius: 8px;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		gap: 16px;
		text-align: left;
		padding: 20px 22px;
		box-shadow:
			inset 0px 0px 30px -10px rgba(255, 255, 255, 0.249),
			inset 0px -10px 20px 0px rgba(50, 1, 130, 0.249);
	}

	.extra-projects__card h3 {
		margin-bottom: 6px;
	}

	.extra-projects__card p {
		font-size: var(--font-small);
		margin-bottom: 8px;
	}

	.extra-projects__card .extra-projects__tech {
		margin-bottom: 0;
		font-weight: 700;
		color: rgb(94, 94, 94);
	}

	.extra-projects__card-toolbar {
		display: flex;
		gap: 1em;
		transition: transform cubic-bezier(0.39, 0.575, 0.565, 1) 0.15s;
		transform-origin: 0%;
		width: 100%;
		align-items: center;
	}

	.extra-projects__card-toolbar:hover {
		transform: scale(1.1);
	}

	.extra-projects__card-toolbar * {
		transition: transform cubic-bezier(0.39, 0.575, 0.565, 1) 0.15s;
	}

	.extra-projects__card-toolbar *:hover {
		transform: translateY(-4px);
	}

	.linear-gradient {
		background: linear-gradient(to right, #b444d0 0%, #58334a 100%);
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}

	/* ================
PROJECTS
=================*/

	/* Create a two column layout */
	/* carousel: every card shares one centred grid cell and is shifted sideways by its --offset */
	.project-container {
		--gap: 24px;
		--card-width: calc((100% - 2 * var(--gap)) / 3);
		--side-scale: 0.86;
		display: grid;
		grid-template-columns: minmax(0, var(--card-width));
		justify-content: center;
		/* room so the hover lift and shadows aren't clipped */
		padding: 12px 0 28px;
		margin-top: -12px;
	}

	@media (max-width: 1000px) {
		.project-container {
			--card-width: 58%;
			--gap: 16px;
		}
	}

	@media (max-width: 640px) {
		.project-container {
			--card-width: 80%;
			--gap: 12px;
		}
	}

	/* side cards peek in from the screen edges on small screens */
	.project-slider {
		overflow-x: clip;
	}

	/* a featured project: preview on top, text below */
	.project-card {
		grid-area: 1 / 1;
		display: flex;
		flex-direction: column;
		gap: 20px;
		/* side cards: smaller and faded; scaled cards are pulled in so the gap still looks even */
		transform: translateX(calc(var(--offset) * (100% * (1 + var(--side-scale)) / 2 + var(--gap))))
			scale(var(--side-scale));
		opacity: 0.55;
		z-index: 1;
		cursor: pointer;
		transition:
			transform 0.5s cubic-bezier(0.22, 1, 0.36, 1),
			opacity 0.5s ease-out,
			translate 0.25s ease-out,
			box-shadow 0.25s ease-out;
		padding: 16px 16px 24px;
		background-color: #ffffff;
		border: 1px solid rgba(0, 0, 0, 0.07);
		border-radius: 16px;
		box-shadow:
			rgba(0, 0, 0, 0.04) 0px 1px 2px,
			rgba(0, 0, 0, 0.06) 0px 6px 20px -4px;
	}

	.project-card--active {
		transform: translateX(0) scale(1);
		opacity: 1;
		z-index: 2;
		cursor: default;
	}

	.project-card:not(.project-card--active):hover {
		opacity: 0.8;
	}

	/* cards beyond the immediate neighbours wait off to the side, invisible */
	.project-card--hidden {
		opacity: 0;
		pointer-events: none;
	}

	@media (prefers-reduced-motion: reduce) {
		.project-card {
			transition: opacity 0.2s ease-out;
		}
	}

	/* project titles: card-sized, one more step down the type scale */
	.project-card h2 {
		font-size: var(--font-h4);
		margin-bottom: 10px;
	}

	.project-container__left-panel {
		display: flex;
		flex-direction: column;
		flex: 1;
		padding: 0 8px;
	}

	.project__descr {
		flex: 1;
	}

	.project__btn {
		align-self: flex-start;
	}

	.project-container__right-panel {
		order: -1;
		aspect-ratio: 16 / 10;
		overflow: hidden;
		display: flex;
		justify-content: center;
		align-items: center;
		padding: clamp(14px, 2.5vw, 28px);
		border-radius: 12px;
		background-color: #f8f5fb;
		background-image:
			radial-gradient(70% 90% at 20% 10%, rgba(151, 1, 222, 0.12), transparent 70%),
			radial-gradient(70% 90% at 90% 100%, rgba(228, 0, 102, 0.1), transparent 70%);
	}

	.project__img {
		width: 100%;
		height: auto;
		max-height: 100%;
		object-fit: contain;
		transition: transform 0.4s ease-out;
	}

	@media (hover: hover) and (prefers-reduced-motion: no-preference) {
		.project-card:hover .project__img {
			transform: scale(1.03);
		}
	}

	@media (max-width: 768px) {
		.project-slider {
			padding: 0 16px;
		}
	}

	.project__btn {
		display: inline-flex;
		justify-content: center;
		align-items: center;
		border-radius: 50px;
		padding: 10px 25px;
		transition: transform cubic-bezier(0.39, 0.575, 0.565, 1) 0.15s;
		gap: 0.6em;
		position: relative;
		z-index: 1;
	}

	.project__btn::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		border-radius: 50px;
		padding: 2px; /* Adjust the thickness of the border */
		background: var(--brand-gradient);
		background-size: 200% 100%;
		mask:
			linear-gradient(#fff 0 0) content-box,
			linear-gradient(#fff 0 0);
		-webkit-mask:
			linear-gradient(#fff 0 0) content-box,
			linear-gradient(#fff 0 0);
		-webkit-mask-composite: xor;
		mask-composite: exclude;
		z-index: -1;
		animation: border-animation 3s linear infinite;
	}

	@keyframes border-animation {
		0% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
		100% {
			background-position: 0% 50%;
		}
	}

	.project__btn:hover {
		transform: translateX(8px);
		cursor: pointer;
	}

	.tag-container {
		display: flex;
		flex-direction: row;
		padding: 0;
		margin-top: 10px;
		margin-bottom: 10px;
		flex-wrap: wrap;
		gap: 10px;
	}

	/* role tags as pink pills */
	.project-tag {
		list-style: none;
		padding: 6px 14px;
		border-radius: 999px;
		background-color: rgba(228, 0, 102, 0.08);
		border: 1px solid rgba(228, 0, 102, 0.22);
		color: var(--cta-color);
		margin-bottom: 14px;
		user-select: none;
		font-size: var(--font-small);
		letter-spacing: 0.06em;
		text-transform: uppercase;
		line-height: 140%;
		font-weight: bold;
	}

	/* Break this into two rows on smaller devices */
	@media screen and (max-width: 1000px) {
		:global(:root) {
			--slider-overlap: 80px;
		}
	}
</style>
