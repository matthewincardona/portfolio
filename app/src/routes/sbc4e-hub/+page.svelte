<script>
	import LaptopMockup from '$lib/LaptopMockup.svelte';
	import mockupScreen from '$lib/assets/mockups/sbc4e-screen.webp';
	import Idea from 'carbon-icons-svelte/lib/Idea.svelte';
	import ListChecked from 'carbon-icons-svelte/lib/ListChecked.svelte';
	import Search from 'carbon-icons-svelte/lib/Search.svelte';
	import UserMultiple from 'carbon-icons-svelte/lib/UserMultiple.svelte';
	import Zoom from 'svelte-medium-image-zoom';
	import 'svelte-medium-image-zoom/dist/styles.css';
	import homeScreen from '$lib/assets/sbc4e/home.webp';
	import mobileHome from '$lib/assets/sbc4e/mobile-home.webp';
	import searchScreen from '$lib/assets/sbc4e/search.webp';
	import videoScreen from '$lib/assets/sbc4e/video.webp';
	import contributeScreen from '$lib/assets/sbc4e/contribute.webp';
	import reviewScreen from '$lib/assets/sbc4e/review.webp';
	import planScreen from '$lib/assets/sbc4e/plan.webp';
	import ArrowUpRight from 'carbon-icons-svelte/lib/ArrowUpRight.svelte';
	import oerBoard from '$lib/assets/sbc4e/research/oer.webp';
	import flnBoard from '$lib/assets/sbc4e/research/fln.webp';
	import focusBoard from '$lib/assets/sbc4e/research/focus.webp';
	import compassBoard from '$lib/assets/sbc4e/research/compass.webp';
	import unicefBoard from '$lib/assets/sbc4e/research/unicef.webp';
	import dspaceBoard from '$lib/assets/sbc4e/research/dspace.webp';
	import omekaBoard from '$lib/assets/sbc4e/research/omeka.webp';
	import dsFoundations from '$lib/assets/sbc4e/design-system/foundations.webp';
	import dsCards from '$lib/assets/sbc4e/design-system/cards.webp';
	import dsLabels from '$lib/assets/sbc4e/design-system/labels.webp';
	import dsForms from '$lib/assets/sbc4e/design-system/forms.webp';
	import dsNav from '$lib/assets/sbc4e/design-system/nav.webp';
	import dsMedia from '$lib/assets/sbc4e/design-system/media.webp';

	const RESEARCH_BOARD =
		'https://www.figma.com/board/R0Mr5pPeBylCr3rLp2K01a/Research-%7C-SBC4E-Hub?node-id=0-1&t=zdWp2rljGm2g0U3A-1';
	const DESIGN_FILE =
		'https://www.figma.com/design/8xADyGAXFSU4Cyy4HEvkaK/Design-%7C-SBC4E-Hub?node-id=763-1369&t=L7Pv3trTlWK9HQ8I-4';

	// platforms compared on the FigJam research board
	const platforms = [
		{
			name: 'The Compass for SBC',
			org: 'Johns Hopkins',
			studied: ['Search & filter', 'Resources', 'Contributing'],
			finding:
				'Rich filters by topic, country, language and resource type, plus visible topic tags on results.',
			img: compassBoard
		},
		{
			name: 'UNICEF SBC Guidance',
			org: 'UNICEF',
			studied: ['Home', 'Search', 'Resources', 'Contributing'],
			finding: 'Search suggestions on the home page double as category filters.',
			img: unicefBoard
		},
		{
			name: 'FLN Hub',
			org: 'Foundational learning',
			studied: ['Home', 'Evidence menu', 'Advanced search', 'Resources'],
			finding:
				'Tags show both the type of content and what is inside it, and info lives in a side panel.',
			img: flnBoard
		},
		{
			name: 'FOCUS',
			org: 'An SBC/C planner',
			studied: ['Onboarding', 'Planner'],
			finding:
				"A step-by-step planner with resources attached to each step, the model for the hub's campaign planner.",
			img: focusBoard
		},
		{
			name: 'OER Commons',
			org: 'Open educational resources',
			studied: ['Search', 'Resources', 'Contributing'],
			finding:
				'Resources can embed websites, documents and multiple files, with a guided upload process.',
			img: oerBoard
		},
		{
			name: 'DSpace',
			org: 'Repository software',
			studied: ['Admin', 'Collections', 'Item pages'],
			finding: 'A slide-out control panel gives admins only the essential tools to manage content.',
			img: dspaceBoard
		},
		{
			name: 'Omeka',
			org: 'Collections platform',
			studied: ['Admin dashboard', 'User roles', 'Collections'],
			finding: 'A simple dashboard of recent items and clear user roles for managing contributors.',
			img: omekaBoard
		}
	];

	// pages of the design system shown in the viewer
	const systemPages = [
		{
			name: 'Foundations',
			descr: 'Color, surface and text variables, the type ramp, spacing and radius.',
			img: dsFoundations
		},
		{
			name: 'Cards & content',
			descr:
				'Resource, blog and collection cards, topic tiles, file rows and the resource info panel.',
			img: dsCards
		},
		{
			name: 'Labels & feedback',
			descr:
				'Badges, type and topic tags, filter and status chips, avatars, toasts and empty states.',
			img: dsLabels
		},
		{
			name: 'Forms',
			descr:
				'Inputs, selects, choice controls, search with suggestions and the file upload dropzone.',
			img: dsForms
		},
		{
			name: 'Navigation',
			descr: 'Site header and footer for desktop and mobile, signed in and signed out.',
			img: dsNav
		},
		{
			name: 'Media & workspace',
			descr:
				'Video, audio and document viewers, modals, admin table rows, callouts and plan cards.',
			img: dsMedia
		}
	];
	let systemPage = 0;

	const personas = [
		{
			name: 'Visitor',
			descr: 'A program officer looking for tested materials for their topic, country and language.'
		},
		{
			name: 'Contributor',
			descr: 'A practitioner sharing materials that worked for their program.'
		},
		{ name: 'Editor/Admin', descr: 'The hub team, which reviews submissions and curates content.' },
		{ name: 'Planner', descr: 'A program team designing a new SBC campaign.' }
	];

	const stages = [
		{
			name: 'Find',
			img: searchScreen,
			alt: 'Search results page with filters on the left and resource cards on the right',
			features: [
				'Home page with a search-first hero, entry points by topic, resource type, country and audience, a trending bar, new resources, collections, stories and partners.',
				'Search results with filters, a saved-search option and an empty state.',
				'Advanced search and topic pages.',
				'A search popup in the nav: search box, recent searches and popular resources, with no filters.'
			]
		},
		{
			name: 'View',
			img: videoScreen,
			alt: 'Video resource page with a video player and a resource info panel',
			features: [
				'Dedicated viewers for each of seven resource types: document, video, audio, illustrated cards, message set, web content and external link.',
				'A resource info panel showing source, country, language, audience and licence.',
				'Collection and organization pages.',
				'Blog list and blog post.'
			]
		},
		{
			name: 'Contribute',
			img: contributeScreen,
			alt: 'Step three of the submission wizard, where contributors describe and tag a resource',
			features: [
				'Sign in, registration, email verification and password reset.',
				'A five-step submission wizard: choose a type, add files, describe and tag, preview, submit.',
				'A "submitted for review" confirmation, a My contributions dashboard and account settings.'
			]
		},
		{
			name: 'Manage',
			img: reviewScreen,
			alt: 'Admin review screen with a checklist and approve, request changes and reject actions',
			features: [
				'Admin dashboard with key metrics, the submissions waiting longest and recent activity.',
				'Review queue and a detailed review screen with a checklist, edits before publishing, and approve, request changes or reject.',
				'Content manager with bulk actions, collections and organizations, taxonomy management, and users and roles.'
			]
		},
		{
			name: 'Plan',
			img: planScreen,
			alt: 'Campaign plan editor step with guidance, guiding questions and suggested resources',
			features: [
				'Planner intro, My plans, and a new-plan setup with visibility and co-editors.',
				'A six-step plan editor with guidance, guiding questions and suggested resources at each step.',
				'A plan summary with progress and export.'
			]
		}
	];
</script>

<svelte:head>
	<title>Projects | SBC4E Hub</title>
</svelte:head>

<div class="case-study">
	<!-- overview -->
	<section>
		<div>
			<div class="case-study__title">
				<p>Case Study</p>
				<h1>SBC4E Hub</h1>
				<LaptopMockup
					src={mockupScreen}
					position="top center"
					alt="SBC4E Hub home page, with a yellow search-first hero and entry points by topic, resource type, country and audience"
				/>
			</div>
			<div class="case-study__container">
				<div>
					<h2>Overview</h2>
					<p>
						The <b>SBC4E Hub</b> is a planned free online library of social and behavior change (SBC)
						materials: counselling cards, radio spots, videos, message sets, guides and research from
						partner organizations working in 42 countries.
					</p>
					<p>
						Working with the mEducation Alliance and Save the Children, My job was to design a <b
							>prototype that could be pitched to attract funding</b
						> for the hub. There was no existing design, so I started from scratch: researching the space,
						defining what the hub needed to do, building a design system, and turning it all into a clickable
						prototype that shows funders how people would find resources, share their own work, and plan
						campaigns, on desktop and mobile.
					</p>
				</div>
				<div>
					<h2>Tools & Roles</h2>
					<p>
						UX/UI Design, Design Systems, Information Architecture, Interaction Design, Prototyping
					</p>
					<ul class="tag-container">
						<li class="project-tag"><span>Figma</span></li>
						<li class="project-tag"><span>FigJam</span></li>
					</ul>
				</div>
			</div>
		</div>
	</section>

	<!-- background -->
	<div class="bg-wrapper">
		<section>
			<div class="case-study__row">
				<h2>Background</h2>
				<p>
					The hub started as an idea with no designs, screens or product requirements behind it. To
					raise money for it, the team needed something funders could see and click through, rather
					than a description of what the hub might become.
				</p>
				<p>
					That meant the prototype had to do two jobs at once. It had to be convincing enough to
					pitch, and grounded enough in research that it could become the real product if the
					funding came through. Every part of it, from who the users are to how content gets
					published, had to be worked out from the ground up.
				</p>
			</div>
		</section>
	</div>

	<!-- information gathering -->
	<section>
		<h2 class="case-study__section-title">Information Gathering</h2>
		<div class="case-study__two-col">
			<div class="card">
				<h3 class="icon-heading"><Search size={24} aria-hidden="true" />Competitive Research</h3>
				<p>
					With nothing to build on, I started with research. I set up a FigJam board comparing
					existing SBC and global-health resource libraries to learn what the hub would need to
					offer and where it could stand out. The review focused on how those sites handle search,
					resource pages, contribution and curation, and which features they offer beyond a plain
					library.
				</p>
				<p>
					<a href={RESEARCH_BOARD} target="_blank" rel="noopener noreferrer"
						>Open the research board in FigJam</a
					>
				</p>
			</div>
			<div class="card">
				<h3 class="icon-heading"><Idea size={24} aria-hidden="true" />Key Insights</h3>
				<ul>
					<li>
						Competitors that let practitioners contribute grow their libraries faster, but only when
						submissions go through a clear review process that protects quality.
					</li>
					<li>
						Resource pages work best when they are built around the type of media: a video, an audio
						series and a set of illustrated cards each need a different viewer.
					</li>
					<li>
						Collections and campaign kits help people find related materials they wouldn't have
						searched for.
					</li>
					<li>
						Planning tools that connect guidance to real resources set a hub apart from a plain
						document library.
					</li>
					<li>Mobile matters, because many practitioners in the field browse on phones.</li>
				</ul>
			</div>
		</div>
		<div class="card research">
			<div class="research__head">
				<div>
					<h3>Platforms reviewed</h3>
					<p>
						I captured {platforms.length} platforms screen by screen on the board, annotating how each
						handles search, resource pages, contributing and admin. Click a board to enlarge it.
					</p>
				</div>
				<a class="figma-link" href={RESEARCH_BOARD} target="_blank" rel="noopener noreferrer"
					>Open board in FigJam <ArrowUpRight size={16} aria-hidden="true" /></a
				>
			</div>
			<ul class="research__list">
				{#each platforms as platform}
					<li class="research__item">
						<div class="research__img">
							<Zoom>
								<img
									src={platform.img}
									alt="Research board section for {platform.name}, with annotated screenshots"
									loading="lazy"
								/>
							</Zoom>
						</div>
						<p class="research__org">{platform.org}</p>
						<p class="research__name"><b>{platform.name}</b></p>
						<ul class="research__studied" aria-label="Areas studied">
							{#each platform.studied as area}<li>{area}</li>{/each}
						</ul>
						<p class="research__finding">{platform.finding}</p>
					</li>
				{/each}
			</ul>
		</div>
	</section>

	<!-- requirements and decisions -->
	<section>
		<div class="card">
			<h3 class="icon-heading">
				<ListChecked size={24} aria-hidden="true" />Requirements and Decisions
			</h3>
			<p>
				From the research, I wrote a project plan and worked through the open questions with the
				stakeholder to set the scope of the prototype:
			</p>
			<dl class="decision-list">
				<div>
					<dt>Design system</dt>
					<dd>Adopt the Wondrous Learning design system, with Rubik as the typeface.</dd>
				</div>
				<div>
					<dt>Scope</dt>
					<dd>Include the admin console and the campaign planner.</dd>
				</div>
				<div>
					<dt>Contributions</dt>
					<dd>
						Contributors must sign in, and every submission needs editorial approval before it is
						published.
					</dd>
				</div>
				<div>
					<dt>Hosting</dt>
					<dd>The hub hosts media itself rather than linking out.</dd>
				</div>
				<div>
					<dt>Viewports</dt>
					<dd>Design desktop and mobile for every screen.</dd>
				</div>
			</dl>
		</div>
	</section>

	<!-- personas & features -->
	<section>
		<h2 class="case-study__section-title">Personas & Features</h2>
		<div class="card">
			<h3 class="icon-heading"><UserMultiple size={24} aria-hidden="true" />Four types of user</h3>
			<div class="persona-grid">
				{#each personas as persona}
					<div class="persona">
						<p><b>{persona.name}</b></p>
						<p>{persona.descr}</p>
					</div>
				{/each}
			</div>
		</div>

		<p>The features below are grouped by stage.</p>
		{#each stages as stage, i}
			<div class="card stage">
				<div class="stage__copy">
					<p class="stage__step">Stage {i + 1}</p>
					<h3>{stage.name}</h3>
					<ul>
						{#each stage.features as feature}
							<li>{feature}</li>
						{/each}
					</ul>
				</div>
				<div class="stage__img">
					<Zoom>
						<img class="case-study__img" src={stage.img} alt={stage.alt} loading="lazy" />
					</Zoom>
				</div>
			</div>
		{/each}
	</section>

	<!-- design system -->
	<div class="bg-wrapper">
		<section>
			<div class="case-study__row">
				<h2>Design System</h2>
				<p>
					Before building screens, I created the design system and component library in Figma, based
					on the Wondrous Learning visual style and switched to Rubik:
				</p>
				<ul>
					<li>
						<b>Variables:</b> color and spacing variables (brand, accent, surface, text, border, spacing
						and radius).
					</li>
					<li><b>Styles:</b> text and effect styles.</li>
					<li>
						<b>Components:</b> more than 50, including buttons, inputs, tags, chips, navigation, cards,
						media players, the admin sidebar and table rows, modals, callouts, plan cards and step indicators.
						Each has its variants and states.
					</li>
				</ul>
				<p>
					Building the system first meant every screen could be assembled from shared components and
					tokens. Later changes, like replacing the display typeface with the H1 style or recoloring
					dark surfaces to yellow, could then be made once at the component level and apply
					everywhere.
				</p>
				<div class="system">
					<div class="system__tabs" role="tablist" aria-label="Design system pages">
						{#each systemPages as page, i}
							<button
								role="tab"
								id="system-tab-{i}"
								aria-selected={systemPage === i}
								aria-controls="system-panel"
								tabindex={systemPage === i ? 0 : -1}
								class:active={systemPage === i}
								on:click={() => (systemPage = i)}
								on:keydown={(e) => {
									if (e.key !== 'ArrowRight' && e.key !== 'ArrowLeft') return;
									const n = systemPages.length;
									systemPage = (systemPage + (e.key === 'ArrowRight' ? 1 : n - 1)) % n;
									document.getElementById(`system-tab-${systemPage}`)?.focus();
								}}>{page.name}</button
							>
						{/each}
					</div>
					<div
						class="system__panel"
						id="system-panel"
						role="tabpanel"
						aria-labelledby="system-tab-{systemPage}"
					>
						<p class="system__descr">{systemPages[systemPage].descr}</p>
						{#key systemPage}
							<div class="system__img">
								<Zoom>
									<img
										src={systemPages[systemPage].img}
										alt="{systemPages[systemPage]
											.name} page of the SBC4E Hub design system in Figma"
									/>
								</Zoom>
							</div>
						{/key}
					</div>
					<a class="figma-link" href={DESIGN_FILE} target="_blank" rel="noopener noreferrer"
						>Open the component library in Figma <ArrowUpRight size={16} aria-hidden="true" /></a
					>
				</div>
			</div>
		</section>
	</div>

	<!-- prototypes -->
	<section>
		<h2 class="case-study__section-title">Prototypes</h2>
		<div class="card">
			<p>
				The final design covers more than 40 screens, each with a desktop and a mobile version,
				connected in a clickable Figma prototype. The prototype shows:
			</p>
			<ul>
				<li>
					<b>Interactive states:</b> hover and toggle states on buttons, chips, checkboxes, tabs, dropdowns
					and inputs, built into the components.
				</li>
				<li>
					<b>Site-wide navigation:</b> sticky headers, a slide-in mobile menu, the search popup and breadcrumbs.
				</li>
				<li>
					<b>Signed-in awareness:</b> "Contribute" goes to Sign in when you're signed out and straight
					into the submission wizard when you're signed in.
				</li>
				<li>
					<b>Smart card links:</b> each resource card opens the viewer for its media type.
				</li>
				<li>
					<b>End-to-end journeys:</b> contributing (sign in → wizard → submitted → My contributions),
					reviewing as an admin (queue → review → approve or reject), and planning (intro → new plan →
					plan step → summary).
				</li>
				<li>
					<b>Starting points:</b> separate desktop and mobile flows for Visitor, Contributor, Admin and
					Planner.
				</li>
			</ul>

			<iframe
				title="SBC4E Hub Figma prototype"
				style="border: 1px solid rgba(0, 0, 0, 0.1);"
				width="100%"
				height="700"
				src="https://embed.figma.com/proto/8xADyGAXFSU4Cyy4HEvkaK/Design-%7C-SBC4E-Hub?node-id=774-4235&viewport=274%2C-624%2C0.1&t=7DNdpqDOCI2Ffpyb-1&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=774%3A4235&page-id=404%3A1279&embed-host=share"
				allowfullscreen
			></iframe>

			<p>
				Through iteration based on stakeholder feedback, the visual design moved toward a simpler,
				more legible system. The decorative display typeface was replaced with a bold Rubik H1,
				light-on-dark surfaces became dark text on Sunbeam yellow, partner logos were rebalanced,
				and a simple About page was added to explain the hub's purpose.
			</p>

			<!-- <div class="screens">
				<div class="screens__item">
					<Zoom>
						<img
							class="case-study__img"
							src={homeScreen}
							alt="Full SBC4E Hub home page on desktop"
							loading="lazy"
						/>
					</Zoom>
				</div>
				<div class="screens__item">
					<Zoom>
						<img
							class="case-study__img"
							src={mobileHome}
							alt="Top of the SBC4E Hub home page on mobile"
							loading="lazy"
						/>
					</Zoom>
				</div>
			</div> -->
		</div>
	</section>

	<!-- reflection -->
	<section>
		<h2 class="case-study__section-title">Project Reflection</h2>
		<div class="card">
			<p>
				Starting from nothing, the project produced a complete, pitch-ready prototype of the SBC4E
				Hub as a platform for finding, contributing, curating and planning. The system-first
				approach made a large scope (about 80 frames plus menus and popups) manageable, and made
				late visual changes quick and consistent.
			</p>
			<ol>
				<li>
					<b>Validate with real users.</b> Most decisions were based on competitive research and stakeholder
					input. The next step is usability testing with practitioners and editors, especially on the
					submission wizard and the review flow.
				</li>
				<li>
					<b>Prove out the contribution model.</b> Contributions depend on people choosing to share their
					work. Measuring submission rates, review turnaround and drop-off in the wizard would show where
					to reduce friction.
				</li>
				<li>
					<b>Strengthen search and metadata.</b> Search quality depends on consistent tagging. Refining
					the taxonomy and the tagging step for contributors would improve results and filters over time.
				</li>
			</ol>
		</div>
	</section>
</div>

<style>
	.case-study__title p {
		margin-bottom: 0px;
		font-weight: bold;
		color: rgb(94, 94, 94);
	}

	.decision-list {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		gap: 16px;
		margin: 16px 0 0;
	}

	.decision-list > div,
	.persona {
		background-color: rgba(114, 114, 114, 0.06);
		border: 1px solid rgba(0, 0, 0, 0.08);
		border-radius: 12px;
		padding: 16px 18px;
	}

	/* global.css sets the body font per element and doesn't cover dt/dd */
	.decision-list :is(dt, dd) {
		font-family: 'JetBrains Mono', monospace;
		color: var(--body-color);
		font-size: var(--font-base);
		line-height: 140%;
	}

	.decision-list dt {
		font-weight: 700;
		margin-bottom: 6px;
	}

	.decision-list dd {
		margin: 0;
	}

	.persona-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 16px;
		margin-top: 16px;
	}

	.persona p {
		margin: 0;
	}

	.persona p + p {
		margin-top: 6px;
	}

	/* one card per stage: features beside a screenshot, cropped to the top of the screen */
	.stage {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1.2fr);
		gap: 32px;
		align-items: start;
	}

	.stage__step {
		margin: 0;
		font-weight: 700;
		color: rgb(94, 94, 94);
		text-transform: uppercase;
		letter-spacing: 0.05em;
		font-size: var(--font-small);
	}

	.stage__img {
		max-height: 420px;
		overflow: hidden;
		border-radius: 6px;
	}

	.stage__img .case-study__img {
		margin-bottom: 0;
	}

	.stage ul {
		margin-bottom: 0;
	}

	/* desktop and mobile home page side by side, cropped to the top; click to see the whole page */
	.screens {
		display: grid;
		grid-template-columns: minmax(0, 3fr) minmax(0, 1fr);
		gap: 24px;
		align-items: start;
		margin-top: 24px;
	}

	/* position: relative so the zoom library's full-size overlay is clipped too,
	   otherwise it hangs below the page and leaves a gap under the footer */
	.screens__item {
		position: relative;
		max-height: 640px;
		overflow: hidden;
		border-radius: 6px;
	}

	.screens__item .case-study__img {
		margin-bottom: 0;
	}

	@media (max-width: 760px) {
		.stage {
			grid-template-columns: 1fr;
		}

		.screens {
			grid-template-columns: minmax(0, 2fr) minmax(0, 1fr);
		}
	}

	/* research: a row of platform boards that scrolls sideways */
	.research__head {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		align-items: flex-start;
		gap: 12px 24px;
	}

	.research__head > div {
		flex: 1 1 420px;
	}

	.research__list {
		list-style: none;
		display: grid;
		grid-auto-flow: column;
		grid-auto-columns: minmax(240px, 30%);
		gap: 20px;
		overflow-x: auto;
		scroll-snap-type: x mandatory;
		margin: 20px -4px 0;
		padding: 4px 4px 16px;
	}

	.research__list li::marker,
	.research__list li::before {
		content: none;
	}

	.research__item {
		scroll-snap-align: start;
		margin: 0;
		padding: 0;
	}

	.research__img {
		position: relative;
		aspect-ratio: 4 / 3;
		overflow: hidden;
		border-radius: 10px;
		border: 1px solid rgba(0, 0, 0, 0.08);
		background: #f4f4f5;
		margin-bottom: 12px;
	}

	.research__img img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: top left;
		transition: transform 0.3s ease-out;
	}

	.research__img:hover img {
		transform: scale(1.04);
	}

	.research__org {
		font-size: var(--font-small);
		text-transform: uppercase;
		letter-spacing: 0.06em;
		color: rgb(110, 110, 110);
		margin: 0;
	}

	.research__name {
		margin: 2px 0 8px;
	}

	.research__studied {
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: 6px;
		padding: 0;
		margin: 0 0 8px;
	}

	.research__studied li {
		font-size: 0.75rem;
		padding: 2px 10px;
		margin: 0;
		border-radius: 999px;
		background: rgba(228, 0, 102, 0.08);
		color: var(--cta-color);
	}

	.research__finding {
		font-size: var(--font-small);
		margin: 0;
	}

	/* design system viewer: tabs over one large preview */
	.system {
		margin-top: 12px;
	}

	.system__tabs {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin-bottom: 12px;
	}

	.system__tabs button {
		font-family: 'JetBrains Mono', monospace;
		font-size: var(--font-small);
		padding: 6px 14px;
		border-radius: 999px;
		border: 1px solid rgba(0, 0, 0, 0.12);
		background: #fff;
		color: var(--body-color);
		cursor: pointer;
		transition:
			background-color 0.15s ease-out,
			border-color 0.15s ease-out,
			color 0.15s ease-out;
	}

	.system__tabs button:hover {
		border-color: var(--cta-color);
	}

	.system__tabs button.active {
		background: var(--cta-color);
		border-color: var(--cta-color);
		color: #fff;
	}

	.system__descr {
		font-size: var(--font-small);
		color: rgb(94, 94, 94);
	}

	.system__img {
		position: relative;
		max-height: 640px;
		overflow: auto;
		border-radius: 10px;
		border: 1px solid rgba(0, 0, 0, 0.08);
		background: #f4f4f5;
		animation: system-in 0.3s ease-out;
	}

	.system__img img {
		display: block;
		width: 100%;
	}

	@keyframes system-in {
		from {
			opacity: 0;
		}
	}

	.figma-link {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		margin-top: 16px;
		font-weight: 700;
		white-space: nowrap;
	}

	.figma-link :global(svg) {
		fill: currentColor;
	}
</style>
