<script>
	import LaptopMockup from '$lib/LaptopMockup.svelte';
	import mockupScreen from '$lib/assets/mockups/mission-threads-screen.webp';
	import Idea from 'carbon-icons-svelte/lib/Idea.svelte';
	import ListChecked from 'carbon-icons-svelte/lib/ListChecked.svelte';
	import Microphone from 'carbon-icons-svelte/lib/Microphone.svelte';
	import Zoom from 'svelte-medium-image-zoom';
	import 'svelte-medium-image-zoom/dist/styles.css';
	import userPersona1 from '$lib/assets/mission threads/persona1.webp';
	import userPersona2 from '$lib/assets/mission threads/persona2.webp';
	import searchResults from '$lib/assets/mission threads/search-results.webp';
	import contribute from '$lib/assets/mission threads/contribute.webp';
	import myContributions from '$lib/assets/mission threads/my-contributions.webp';
	import reportIssue from '$lib/assets/mission threads/report-issue.webp';
	import requestInfo from '$lib/assets/mission threads/request-info.webp';

	// the final design: each card pairs a screen with the features it shows
	const screens = [
		{
			name: 'Scannable search results',
			intro:
				'Each result is split into zones so writers can tell at a glance whether it’s worth opening.',
			features: [
				'A short description written by the contributor',
				'Up to 3 in-document matches, with the search term highlighted',
				'Key facts as label / value pairs: heritage, customer, period, contacts',
				'A “Request information” entry point when nothing fits'
			],
			img: searchResults,
			alt: 'Search results for “HUD hits”, each result card showing a short description, highlighted matches from inside the document and a key facts column'
		},
		{
			name: 'Contribute a document',
			intro: 'Uploading takes about two minutes, and only the title is required.',
			features: [
				'Drag-and-drop upload for any file type',
				'AI auto-fills the title, summary, tags and heritage company',
				'Points of contact added by default, so colleagues know who to ask',
				'An impact panel showing views, contributor score and the open requests the document answers'
			],
			img: contribute,
			alt: 'Contribute page with a drag-and-drop upload, auto-filled document details and an impact panel'
		},
		{
			name: 'My Contributions',
			intro:
				'A home base that shows contributors the value of their work and what needs them next.',
			features: [
				'Contributor score and a quarterly leaderboard',
				'Expertise tags that route matching requests to you',
				'“Needs your attention” flags outdated or reported content',
				'Open requests from colleagues, with upvotes',
				'Document status (Published, In review, Draft, Needs update) with views and helpful ratings'
			],
			img: myContributions,
			alt: 'My Contributions dashboard with a contributor score, stats, documents needing attention and requests matched to the user’s expertise'
		},
		{
			name: 'Report an issue',
			intro: 'The thumbs-down on a result opens a structured report instead of a dead end.',
			features: [
				'Common reasons: outdated, incorrect, missing contact, unsearchable',
				'Optional details and a newer-version upload',
				'Routes to the author and the content team',
				'The reporter is notified when the document is updated'
			],
			img: reportIssue,
			alt: 'Report an issue dialog listing common problems, a details field and an option to be notified when the document is updated'
		},
		{
			name: 'Request information',
			intro: 'When the knowledge base doesn’t have it, writers can ask the people who might.',
			features: [
				'A plain-language request with optional details',
				'Topic tags route it to colleagues with matching expertise',
				'Shows who is likely to help before sending',
				'Posted to open requests, where others can upvote it'
			],
			img: requestInfo,
			alt: 'Request information dialog with a request field, topic tags and the colleagues likely to help'
		}
	];
</script>

<svelte:head>
	<title>Projects | Mission Threads</title>
</svelte:head>

<div class="case-study">
	<!-- overview -->
	<section>
		<div>
			<div class="case-study__title">
				<p>Case Study</p>
				<h1>Mission Threads</h1>
				<LaptopMockup
					src={mockupScreen}
					position="top left"
					alt="Mission Threads My Contributions dashboard, with a contributor score, contribution stats and documents that need the user's attention"
				/>
			</div>
			<div class="case-study__container">
				<div>
					<h2>Overview</h2>
					<p>
						During my time at <b>Peraton</b>, I worked with a small team to transform the company's
						fragmented knowledge base, consolidating thousands of critical internal documents spread
						across multiple heritage companies.
					</p>
					<p>
						Employees relied on this system for government contract applications and daily
						operations, yet it was difficult to search and maintain. Our goal was to create a
						structured, intuitive system that simplified access and encouraged engagement.
					</p>
					<p>
						The final design pairs scannable search results with a set of contributor features
						(quick uploads, a personal dashboard, issue reports and information requests) so the
						people who know the content are motivated to keep it current.
					</p>
				</div>
				<div>
					<h2>Tools & Roles</h2>
					<p>UX/UI Design, User Research, Usability Testing, Product Strategy</p>
					<ul class="tag-container">
						<li class="project-tag"><span>Figma</span></li>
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
					Peraton's rapid growth through acquisitions makes maintaining an up-to-date database
					challenging. Information is often missing, outdated, or lacks proper points of contact.
					Employees frequently keep documents on personal devices or share them informally, and
					uploaded files are often unsearchable.
				</p>
				<p>
					The existing knowledge base was a disorganized collection of thousands of documents,
					making it difficult to find or update information. Our goal was to build a system that
					allows employees to easily access and contribute valuable knowledge.
				</p>
			</div>
		</section>
	</div>

	<!-- information gathering -->
	<section>
		<h2 class="case-study__section-title">Information Gathering</h2>
		<div class="case-study__two-col">
			<div class="case-study__row">
				<h3 class="icon-heading"><Microphone size={24} aria-hidden="true" />User Interviews</h3>
				<p>
					We conducted user interviews to understand how employees interacted with the current
					system and what improvements they needed. Key pain points included:
				</p>

				<div class="interview__card-grid" style="margin-top: 40px">
					<div class="interview__card">
						<p>
							"Information is siloed. I know my work, but I have no visibility into what others are
							doing."
						</p>
						<p><b>Director</b></p>
					</div>
					<div class="interview__card">
						<p>
							"Finding resources and contacts is frustrating—there’s no clear way to navigate the
							system."
						</p>
						<p><b>General Manager</b></p>
					</div>
					<div class="interview__card">
						<p>
							"The system is underutilized. If no one’s using it, why should I bother updating it?"
						</p>
						<p><b>Senior Program Director</b></p>
					</div>
					<div class="interview__card">
						<p>
							"Duplicated efforts are common. Everyone keeps their own documents, leading to
							inefficiencies."
						</p>
						<p><b>Senior Systems Architect</b></p>
					</div>
				</div>
			</div>
			<div class="card">
				<h3 class="icon-heading"><Idea size={24} aria-hidden="true" />Key Insights</h3>
				<p>
					We conducted user interviews with employees at Peraton to gather insights on their
					experiences with the existing knowledge base. The feedback highlighted several key issues:
				</p>
				<ul>
					<li>
						The knowledge base was difficult to navigate and search, leading to frustration and
						inefficiency.
					</li>
					<li>
						Employees were less motivated to update the knowledge base because they felt it was
						underutilized.
					</li>
					<li>
						Information was often siloed, making it hard to get a comprehensive view of the
						company's knowledge.
					</li>
					<li>
						It was difficult to quickly identify relevant documents from search results and then
						pull out relevant info from them.
					</li>
					<li>
						There was a need for a more user-friendly interface and better search functionality.
					</li>
				</ul>
			</div>
		</div>
	</section>

	<!-- requirements brainstorming -->
	<section>
		<div class="card">
			<h3 class="icon-heading">
				<ListChecked size={24} aria-hidden="true" />Requirements Brainstorming
			</h3>
			<p>
				We took the information we gathered from our interviews and conversations with stakeholders
				and started to brainstorm requirements for the new system.
			</p>
			<iframe
				title="Requirements brainstorming"
				style="border: 1px solid rgba(0, 0, 0, 0.1);"
				max-width="1000px"
				width="100%"
				height="700"
				src="https://embed.figma.com/board/Wd2gCx7QmdTaD8RgBGOzhT/Mission-Thread-%7C-User-Interview-Data---Requirements--Public-?node-id=0-1&embed-host=share"
				allowfullscreen
			></iframe>
		</div>
	</section>

	<!-- Key Insights -->
	<section>
		<h2 class="case-study__section-title">Personas & Features</h2>
		<div class="card">
			<p>
				Based on the information gathered from our interviews, we created the following personas.
			</p>
			<div class="case-study__flex">
				<Zoom>
					<img
						class="case-study__img case-study__img--small"
						src={userPersona1}
						alt=""
						loading="lazy"
					/>
				</Zoom>
				<Zoom>
					<img
						class="case-study__img case-study__img--small"
						src={userPersona2}
						alt=""
						loading="lazy"
					/>
				</Zoom>
			</div>

			<p>
				This further helped us to create a potential list of features, which we would later refine
				through more interviews and feedback. It included:
			</p>
			<ul class="pill-list">
				<li>Industry trends - Customized per user</li>
				<li>Recent content</li>
				<li>Search bar</li>
				<li>Filters</li>
				<li>Contribute Info Button</li>
				<li>Upload Documents Page</li>
				<li>
					Search Results Page
					<ul>
						<li>Breadcrumbs</li>
						<li>Displays results of a search/filter</li>
						<li>See how old/new each item is</li>
						<li>Report & request missing information button</li>
					</ul>
				</li>
				<li>
					Individual Search Result
					<ul>
						<li>Author, date, title, brief description, accuracy rating</li>
						<li>Document tags</li>
					</ul>
				</li>
				<li>
					Mission Threads Document Page
					<ul>
						<li>Breadcrumbs</li>
						<li>Core nodes</li>
						<li>Author, date, title, brief description, accuracy rating</li>
						<li>Report & request missing information button</li>
						<li>Tags for heritage companies</li>
					</ul>
				</li>
			</ul>
		</div>
	</section>

	<section>
		<h2 class="case-study__section-title">Early Prototypes</h2>
		<div class="card">
			<p>
				From there, we boiled down our features list to just a few items that we wanted to focus on
				and created a first prototype to present to our stakeholders.
			</p>

			<p><strong>Showcased Features:</strong></p>
			<ul>
				<li>Search dropdown for more nuances searches</li>
				<li>Filter by date range</li>
				<li>Feedback and copy buttons</li>
				<li>Content pagination</li>
				<li>View counter</li>
			</ul>

			<iframe
				title="Figma prototype"
				style="border: 1px solid rgba(0, 0, 0, 0.1);"
				max-width="1000"
				width="100%"
				height="700"
				src="https://embed.figma.com/proto/5bpS9Ho7KMtn21RFviLHa1/Mission-Thread-%7C-Prototypes--Public-?page-id=0%3A1&node-id=809-2329&viewport=-3909%2C36%2C0.37&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=809%3A2329&embed-host=share"
				allowfullscreen
			></iframe>

			<p>
				We also explored AI-enabled ideas to see what a far-future version of the system could look
				like. We modeled it after ChatGPT's UI and AI search result UIs from browsers like Brave.
				This kind of system would sit next to the new proposed UI as a separate feature and would
				allow users to quickly search for specific points of interest across multiple documents.
			</p>

			<iframe
				title="Figma AI prototype"
				style="border: 1px solid rgba(0, 0, 0, 0.1);"
				max-width="1000"
				width="100%"
				height="700"
				src="https://embed.figma.com/proto/5bpS9Ho7KMtn21RFviLHa1/Mission-Thread-%7C-Prototypes--Public-?page-id=1%3A3&node-id=299-9360&viewport=-2235%2C82%2C0.14&scaling=scale-down-width&content-scaling=fixed&starting-point-node-id=299%3A9360&embed-host=share"
				allowfullscreen
			></iframe>
		</div>
	</section>

	<!-- final design: search results and contributor features -->
	<section>
		<h2 class="case-study__section-title">Final Design</h2>
		<p>
			The early prototypes made documents easier to find, but one interview quote kept coming
			back: <i>"If no one’s using it, why should I bother updating it?"</i> A knowledge base is
			only as good as the people keeping it current, so the final round of designs focused on
			contributors as much as searchers.
		</p>
		<p>
			We tightened the search results so good contributions are easy to spot, then designed four
			contributor flows that make sharing knowledge quick, show contributors their impact, and
			give everyone a way to flag what’s wrong or ask for what’s missing.
		</p>
		{#each screens as screen}
			<div class="card stage">
				<div class="stage__copy">
					<h3>{screen.name}</h3>
					<p>{screen.intro}</p>
					<ul>
						{#each screen.features as feature}
							<li>{feature}</li>
						{/each}
					</ul>
				</div>
				<div class="stage__img">
					<Zoom>
						<img class="case-study__img" src={screen.img} alt={screen.alt} loading="lazy" />
					</Zoom>
				</div>
			</div>
		{/each}
	</section>

	<!-- Future Plans -->
	<section>
		<h2 class="case-study__section-title">Project Reflection</h2>
		<div class="card">
			<p>
				Our redesign transformed Peraton’s outdated knowledge base into an intuitive, searchable
				system with improved document organization and discoverability, and gave contributors clear
				reasons and easy ways to keep it up to date.
			</p>

			<p>Key challenges remain that offer opportunities for further refinement:</p>
			<ol>
				<li>
					<b>Driving Adoption:</b> Better usability alone didn't get everyone contributing, which led
					to the contributor score, leaderboard and request routing in the final design. Measuring how
					those incentives change participation after launch, and adding onboarding for first-time
					contributors, would be the next step.
				</li>
				<li>
					<b>Iterative Testing:</b> Additional user testing throughout development would have surfaced
					pain points earlier. A phased rollout with real-time analytics could provide continuous feedback.
				</li>
				<li>
					<b>Search Optimization:</b> Inconsistent metadata made finding specific documents challenging.
					AI-driven tagging and metadata standardization could improve search accuracy.
				</li>
			</ol>
		</div>
	</section>
</div>

<style>
	/* .interview__card-grid-wrapper {
		display: flex;
		flex-direction: column;
		margin: auto;
		max-width: 1600px;
		padding: 100px 5% 20dvh 5%;
	} */

	.case-study__title p {
		margin-bottom: 0px;
		font-weight: bold;
		color: rgb(94, 94, 94);
	}

	.interview__card-grid {
		display: flex;
		flex-direction: row;
		margin: auto;
		justify-content: start;
		align-items: stretch;
		gap: 16px;
		flex-wrap: wrap;
	}

	.interview__card {
		background-color: rgba(114, 114, 114, 0.08);
		border-radius: 8px;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		text-align: left;
		padding: 24px 28px;
		max-width: 500px;
		box-shadow:
			inset 0px 0px 30px -10px rgba(255, 255, 255, 0.249),
			inset 0px -10px 20px 0px rgba(50, 1, 130, 0.249);
	}

	.interview__card > p:nth-of-type(2) {
		margin-top: 8px;
		margin-bottom: 0;
	}
	/* final design: features beside a screenshot, cropped to the top of the screen (same as SBC4E) */
	.stage {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1.2fr);
		gap: 32px;
		align-items: start;
		margin-top: 24px;
	}

	/* position: relative so the zoom library's full-size overlay is clipped too */
	.stage__img {
		position: relative;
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

	@media (max-width: 760px) {
		.stage {
			grid-template-columns: 1fr;
		}
	}

	/* feature list as pills: plain items are pills, items with sub-items become labelled groups */
	.pill-list {
		list-style: none;
		padding: 12px;
		margin: 16px 0 0;
		display: flex;
		flex-wrap: wrap;
		gap: 10px;
	}

	.pill-list > li {
		padding: 6px 14px;
		border-radius: 999px;
		background-color: rgba(228, 0, 102, 0.08);
		border: 1px solid rgba(228, 0, 102, 0.25);
		line-height: 1.4;
	}

	/* a feature with sub-features: full-width group, label on top, smaller pills below */
	.pill-list > li:has(> ul) {
		flex-basis: 100%;
		border-radius: 12px;
		padding: 14px 16px;
		background-color: rgba(114, 114, 114, 0.06);
		border: 1px solid rgba(0, 0, 0, 0.08);
		font-weight: 700;
	}

	.pill-list > li:has(> ul):first-of-type,
	.pill-list > li:not(:has(> ul)) + li:has(> ul) {
		margin-top: 8px;
	}

	.pill-list li ul {
		list-style: none;
		padding: 0;
		margin: 10px 0 0;
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		font-weight: 400;
	}

	.pill-list li ul li {
		padding: 4px 12px;
		border-radius: 999px;
		background-color: #ffffff;
		border: 1px solid rgba(0, 0, 0, 0.12);
		font-size: var(--font-small);
	}
</style>
