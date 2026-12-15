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

	const personas = [
		{ name: 'Visitor', descr: 'A program officer looking for tested materials for their topic, country and language.' },
		{ name: 'Contributor', descr: 'A practitioner sharing materials that worked for their program.' },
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
						The <b>SBC4E Hub</b> is a free online library of social and behavior change (SBC)
						materials: counselling cards, radio spots, videos, message sets, guides and research from
						partner organizations working in 42 countries. The original design covered browsing and
						viewing resources, but had no way for practitioners to contribute their own work, for
						editors to manage what gets published, or for teams to plan a campaign around the
						materials.
					</p>
					<p>
						The goal of this redesign was to turn the hub from a static library into a working tool.
						People should be able to find what they need quickly, share what worked for them, and use
						the hub's resources to plan their next campaign. All of it should run on a consistent,
						reusable design system, on desktop and mobile.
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
					The existing high-fidelity designs covered the core browsing experience well, but the
					product had gaps compared with similar resource hubs in the space. Content could only be
					added by the team behind the site, so the library depended on a small group to grow. There
					was no editorial workflow, no admin tools, and nothing connecting the library to the work
					practitioners actually do with it, which is planning and running campaigns.
				</p>
				<p>
					The visual language was also built around a single display typeface and one-off styles
					rather than a shared system. That made it hard to scale to dozens of new screens and keep
					them consistent.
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
					I started from a FigJam research board comparing the hub with competing SBC and
					global-health resource libraries. The review focused on how those sites handle search,
					resource pages, contribution and curation, and which features they offer beyond a plain
					library.
				</p>
				<p>
					<a
						href="https://www.figma.com/board/R0Mr5pPeBylCr3rLp2K01a/SBC4E-Platform-Research?node-id=0-1&t=dHLw1BfE5kPiEXvm-1"
						target="_blank"
						rel="noopener noreferrer">Open the research board in FigJam</a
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
	</section>

	<!-- requirements and decisions -->
	<section>
		<div class="card">
			<h3 class="icon-heading">
				<ListChecked size={24} aria-hidden="true" />Requirements and Decisions
			</h3>
			<p>
				I wrote a short redesign plan and turned the open questions into decisions with the
				stakeholder:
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
					Before building screens, I created the design system and component library in Figma,
					based on the Wondrous Learning visual style and switched to Rubik:
				</p>
				<ul>
					<li>
						<b>Variables:</b> color and spacing variables (brand, accent, surface, text, border, spacing
						and radius).
					</li>
					<li><b>Styles:</b> text and effect styles.</li>
					<li>
						<b>Components:</b> more than 50, including buttons, inputs, tags, chips, navigation, cards,
						media players, the admin sidebar and table rows, modals, callouts, plan cards and step
						indicators. Each has its variants and states.
					</li>
				</ul>
				<p>
					Building the system first meant every screen could be assembled from shared components and
					tokens. Later changes, like replacing the display typeface with the H1 style or recoloring
					dark surfaces to yellow, could then be made once at the component level and apply
					everywhere.
				</p>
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
					reviewing as an admin (queue → review → approve or reject), and planning (intro → new plan
					→ plan step → summary).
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

			<div class="screens">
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
			</div>
		</div>
	</section>

	<!-- reflection -->
	<section>
		<h2 class="case-study__section-title">Project Reflection</h2>
		<div class="card">
			<p>
				The redesign turned the SBC4E Hub from a browse-only library into a full platform for
				finding, contributing, curating and planning. The system-first approach made a large scope
				(about 80 frames plus menus and popups) manageable, and made late visual changes quick and
				consistent.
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

	.screens__item {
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
</style>
