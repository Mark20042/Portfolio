<script lang="ts">
	import { projectsData, type ProjectItem } from '$lib/data/projects';
	import { onMount } from 'svelte';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';
	import AwardWinningWork from '$lib/components/AwardWinningWork.svelte';
	import { awardsData } from '$lib/data/awards';
	import { portal } from '$lib/actions/portal';

	const awardProjectIds = new Set(awardsData.map((award) => award.projectId));
	const featuredProjects = projectsData.filter((p) => p.featured && !awardProjectIds.has(p.id));
	const count = featuredProjects.length;

	let selectedProject = $state<ProjectItem | null>(null);
	let viewIndex = $state(0);

	let shots = $derived(
		selectedProject
			? selectedProject.images && selectedProject.images.length > 0
				? selectedProject.images
				: [selectedProject.image]
			: []
	);

	const pad = (n: number) => String(n).padStart(2, '0');

	function imagesOf(project: ProjectItem) {
		return project.images && project.images.length > 0 ? project.images : [project.image];
	}

	function openProject(project: ProjectItem, index = 0) {
		viewIndex = index;
		selectedProject = project;
	}

	function closeProject() {
		selectedProject = null;
	}

	function moveView(delta: number) {
		if (shots.length === 0) return;
		viewIndex = (viewIndex + delta + shots.length) % shots.length;
	}

	let selectedIdx = $derived.by(() => {
		if (!selectedProject) return -1;
		const current = selectedProject;
		return featuredProjects.findIndex((p) => p.id === current.id);
	});

	function stepProject(delta: number) {
		if (!selectedProject || count === 0) return;
		const idx = featuredProjects.findIndex((p) => p.id === selectedProject?.id);
		if (idx === -1) return;
		viewIndex = 0;
		selectedProject = featuredProjects[(idx + delta + count) % count];
	}

	$effect(() => {
		document.body.style.overflow = selectedProject ? 'hidden' : '';
	});

	onMount(() => {
		const onKey = (event: KeyboardEvent) => {
			if (!selectedProject) return;
			if (event.key === 'Escape') closeProject();
			else if (event.key === 'ArrowRight') moveView(1);
			else if (event.key === 'ArrowLeft') moveView(-1);
		};
		window.addEventListener('keydown', onKey);

		const motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
		let reduced = motionQuery.matches;
		let frame = 0;

		const clearCover = () => {
			document
				.querySelectorAll<HTMLElement>('#projects .case-shot')
				.forEach((el) => el.style.setProperty('--cover', '0'));
		};

		// Depth of each image card while the next card slides over it.
		const update = () => {
			if (reduced) return;
			const cards = Array.from(document.querySelectorAll<HTMLElement>('#projects .case-shot'));
			for (let i = 0; i < cards.length; i++) {
				const el = cards[i];
				const next = cards[i + 1];
				if (!next || el.parentElement !== next.parentElement) {
					el.style.setProperty('--cover', '0');
					continue;
				}
				const stick = parseFloat(getComputedStyle(el).top) || 0;
				const span = Math.min(280, Math.max(140, el.offsetHeight * 0.9));
				const p = Math.min(1, Math.max(0, (stick + span - next.getBoundingClientRect().top) / span));
				el.style.setProperty('--cover', p.toFixed(3));
			}
		};

		const onScroll = () => {
			if (frame) return;
			frame = requestAnimationFrame(() => {
				frame = 0;
				update();
			});
		};

		const onMotion = () => {
			reduced = motionQuery.matches;
			if (reduced) clearCover();
			else update();
		};

		update();
		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onScroll);
		motionQuery.addEventListener('change', onMotion);

		return () => {
			window.removeEventListener('keydown', onKey);
			cancelAnimationFrame(frame);
			window.removeEventListener('scroll', onScroll);
			window.removeEventListener('resize', onScroll);
			motionQuery.removeEventListener('change', onMotion);
		};
	});
</script>

{#snippet tagList(tags: string[], limit?: number)}
	<ul class="work-tags">
		{#each limit ? tags.slice(0, limit) : tags as tag}
			<li class="work-tag">{tag}</li>
		{/each}
		{#if limit && tags.length > limit}
			<li class="work-tag is-more">+{tags.length - limit}</li>
		{/if}
	</ul>
{/snippet}

{#snippet arrowRight()}
	<svg
		class="work-arrow"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
	>
		<path d="M5 12h14" />
		<path d="m13 6 6 6-6 6" />
	</svg>
{/snippet}

{#snippet arrowOut()}
	<svg
		class="work-arrow"
		viewBox="0 0 24 24"
		fill="none"
		stroke="currentColor"
		stroke-width="2"
		stroke-linecap="round"
		stroke-linejoin="round"
	>
		<path d="M7 17 17 7" />
		<path d="M8 7h9v9" />
	</svg>
{/snippet}

<section id="projects" class="scroll-mt-10" aria-labelledby="work-heading">
	<StaggerReveal delay={40} stagger={90} duration={650}>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			03 — Work
		</p>
	</StaggerReveal>
	<div class="mt-7 mb-12 grid gap-7 sm:mb-16 md:grid-cols-2 md:gap-12">
		<StaggerReveal delay={90} stagger={90} duration={700}>
			<h2
				id="work-heading"
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				Selected<br />work.
			</h2>
		</StaggerReveal>
		<StaggerReveal
			delay={150}
			stagger={90}
			duration={700}
			className="flex flex-col items-start gap-4"
		>
			<p class="max-w-md text-base leading-7 text-slate-600 dark:text-slate-400">
				Award-winning and featured projects I’ve built with care, from useful ideas to working
				products.
			</p>
			<div class="flex flex-wrap items-center gap-x-5 gap-y-2">
				<a
					href="/projects"
					class="font-semibold text-sky-600 underline-offset-4 hover:underline focus-visible:underline dark:text-sky-400"
				>
					View all projects
				</a>
				<span class="font-mono text-[10px] tracking-[0.14em] text-slate-400 uppercase dark:text-slate-500">
					{pad(count)} featured
				</span>
			</div>
		</StaggerReveal>
	</div>

	<AwardWinningWork />

	<div class="work-head">
		<p class="font-mono text-[10px] tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400">
			Featured work
		</p>
		<div class="work-head-line" aria-hidden="true"></div>
		<p class="font-mono text-[10px] tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400">
			01 — {pad(count)}
		</p>
	</div>

	<div class="cases">
		{#each featuredProjects as project, i (project.id)}
			{@const shotsOf = imagesOf(project)}
			<article class="case" class:is-flip={i % 2 === 1}>
				<div class="case-info">
					<div class="case-sticky">
						<StaggerReveal delay={40} stagger={80} duration={700}>
							<div class="case-body">
							<p class="case-eyebrow">
								<span class="case-index">{pad(i + 1)}</span>
								<span>/{project.category}</span>
							</p>
							<h3 class="case-title">{project.title}</h3>
							<div class="case-rule"></div>
							<p class="case-copy">{project.description}</p>
							{@render tagList(project.techStack, 5)}
							<div class="case-actions">
								<button type="button" class="work-link is-strong" onclick={() => openProject(project)}>
									Open project
									{@render arrowRight()}
								</button>
								{#if project.githubLink}
									<a
										href={project.githubLink}
										target="_blank"
										rel="noopener noreferrer"
										class="work-link"
									>
										GitHub
										{@render arrowOut()}
									</a>
								{/if}
								{#if project.liveDemoLink}
									<a
										href={project.liveDemoLink}
										target="_blank"
										rel="noopener noreferrer"
										class="work-link"
									>
										Live demo
										{@render arrowOut()}
									</a>
								{/if}
							</div>
							<p class="case-note">{pad(shotsOf.length)} images</p>
							</div>
						</StaggerReveal>
					</div>
				</div>

				<div class="case-gallery">
						{#each shotsOf as src, j (src + j)}
							<figure class="case-shot" style={`--i:${j}`}>
								<button
									type="button"
									class="case-card"
									onclick={() => openProject(project, j)}
									aria-label={`Open ${project.title}, image ${j + 1} of ${shotsOf.length}`}
								>
									<img
										src={src}
										alt={`${project.title} — view ${j + 1}`}
										width="1200"
										height="750"
										loading="lazy"
										decoding="async"
									/>
									<span class="case-open" aria-hidden="true">
										Open
										<svg
											viewBox="0 0 24 24"
											fill="none"
											stroke="currentColor"
											stroke-width="2"
											stroke-linecap="round"
											stroke-linejoin="round"
										>
											<path d="M7 17 17 7" />
											<path d="M8 7h9v9" />
										</svg>
									</span>
									<span class="case-line" aria-hidden="true"></span>
								</button>
							</figure>
						{/each}
					</div>
			</article>
		{/each}
	</div>
</section>

<!-- Modal -->
{#if selectedProject}
	<div
		use:portal
		class="work-modal"
		role="dialog"
		aria-modal="true"
		aria-label={selectedProject.title}
	>
		<button type="button" class="work-backdrop" onclick={closeProject} aria-label="Close project"
		></button>
		<div class="work-panel">
			<span class="work-panel-line" aria-hidden="true"></span>
			<button type="button" class="work-close" onclick={closeProject} aria-label="Close project">
				<svg
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				>
					<path d="M18 6 6 18" />
					<path d="m6 6 12 12" />
				</svg>
			</button>

			<div class="work-viewer">
				<div class="work-stage">
					<img
						src={shots[viewIndex]}
						alt={`${selectedProject.title} image ${viewIndex + 1}`}
						width="1200"
						height="750"
						decoding="async"
					/>
					{#if shots.length > 1}
						<button
							type="button"
							class="work-nav is-prev"
							onclick={() => moveView(-1)}
							aria-label="Previous image"
						>
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="m15 18-6-6 6-6" />
							</svg>
						</button>
						<button
							type="button"
							class="work-nav is-next"
							onclick={() => moveView(1)}
							aria-label="Next image"
						>
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="m9 18 6-6-6-6" />
							</svg>
						</button>
					{/if}
				</div>

				{#if shots.length > 1}
					<div class="work-thumbs">
						{#each shots as thumb, k (thumb + k)}
							<button
								type="button"
								class="work-thumb"
								class:is-active={k === viewIndex}
								onclick={() => (viewIndex = k)}
								aria-label={`Show image ${k + 1} of ${shots.length}`}
								aria-current={k === viewIndex}
							>
								<img
									src={thumb}
									alt=""
									width="160"
									height="100"
								/>
							</button>
						{/each}
					</div>
				{/if}
			</div>

			<div class="work-info">
				<div class="work-info-head">
					<p class="work-panel-kind">{selectedProject.category}</p>
					<p class="work-info-idx">{pad(selectedIdx + 1)} / {pad(featuredProjects.length)}</p>
				</div>
				<h2 class="work-panel-title">{selectedProject.title}</h2>
				<span class="work-panel-rule" aria-hidden="true"></span>
				<p class="work-panel-copy">{selectedProject.description}</p>

					<div class="work-panel-links">
						{#if selectedProject.liveDemoLink}
							<a
								href={selectedProject.liveDemoLink}
								target="_blank"
								rel="noopener noreferrer"
								class="work-link is-strong"
							>
								Live site
								{@render arrowOut()}
							</a>
						{/if}
						{#if selectedProject.githubLink}
							<a
								href={selectedProject.githubLink}
								target="_blank"
								rel="noopener noreferrer"
								class="work-link"
							>
								Source code
								{@render arrowOut()}
							</a>
						{/if}
					</div>

					<p class="work-panel-label">Technologies used</p>
					{@render tagList(selectedProject.techStack)}

					<div class="work-panel-nav">
						<button type="button" class="work-panel-step" onclick={() => stepProject(-1)}>
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="M19 12H5" />
								<path d="m11 18-6-6 6-6" />
							</svg>
							Previous project
						</button>
						<button type="button" class="work-panel-step" onclick={() => stepProject(1)}>
							Next project
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="M5 12h14" />
								<path d="m13 6 6 6-6 6" />
							</svg>
						</button>
					</div>
				</div>
			</div>
		</div>
{/if}

<style>
	/* Section head */
	.work-head {
		display: flex;
		align-items: center;
		gap: 1rem;
		margin-bottom: 3rem;
	}

	.work-head-line {
		flex: 1;
		height: 1px;
		background: linear-gradient(90deg, rgb(2 132 199 / 0.55), rgb(226 232 240));
	}

	/* Case chapters */
	.cases {
		display: flex;
		flex-direction: column;
		gap: 4.5rem;
	}

	.case {
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		gap: 1.75rem;
		align-items: start;
	}

	.case-info {
		min-width: 0;
		align-self: stretch;
	}

	.case-sticky {
		min-width: 0;
	}

	.case-body {
		min-width: 0;
	}

	.case-eyebrow {
		display: flex;
		align-items: center;
		gap: 0.55rem;
		margin: 0 0 0.9rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.66rem;
		font-weight: 600;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.case-index {
		display: inline-grid;
		place-items: center;
		min-width: 1.85rem;
		padding: 0.14rem 0.32rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 0.375rem;
		color: rgb(3 105 161);
	}

	.case-title {
		margin: 0;
		font-size: 1.9rem;
		line-height: 1.05;
		font-weight: 700;
		letter-spacing: -0.04em;
		color: rgb(15 23 42);
	}

	.case-rule {
		height: 1px;
		margin: 1.15rem 0;
		background: rgb(226 232 240);
	}

	.case-copy {
		display: -webkit-box;
		margin: 0;
		overflow: hidden;
		-webkit-line-clamp: 9;
		line-clamp: 9;
		-webkit-box-orient: vertical;
		font-size: 0.88rem;
		line-height: 1.7;
		color: rgb(100 116 139);
	}

	.case-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 1.4rem;
		margin-top: 1.4rem;
	}

	.case-note {
		margin: 1.2rem 0 0;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.62rem;
		font-weight: 500;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: rgb(148 163 184);
	}

	/* Stacked image cards */
	.case-gallery {
		--shot-h: clamp(180px, 27vh, 230px);
		--shot-step: 26vh;
		display: flex;
		min-width: 0;
		flex-direction: column;
	}

	.case-shot {
		position: sticky;
		top: calc(11vh + var(--i, 0) * 12px);
		z-index: calc(10 + var(--i, 0));
		margin: 0;
		perspective: 1200px;
	}

	.case-shot + .case-shot {
		margin-top: calc(var(--shot-step) - var(--shot-h));
	}

	.case-card {
		position: relative;
		display: block;
		width: 100%;
		height: var(--shot-h);
		padding: 0;
		border: 0;
		border-radius: 0.6rem;
		background: transparent;
		overflow: hidden;
		cursor: pointer;
		transform-origin: center top;
		transform: translateY(calc(var(--cover, 0) * -10px)) scale(calc(1 - var(--cover, 0) * 0.06))
			rotateX(calc(var(--cover, 0) * 7deg));
		filter: brightness(calc(1 - var(--cover, 0) * 0.3));
		transition:
			transform 140ms linear,
			filter 140ms linear;
		will-change: transform;
	}

	.case-card img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.case-open {
		position: absolute;
		top: 0.7rem;
		right: 0.7rem;
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		padding: 0.3rem 0.55rem;
		border-radius: 0.375rem;
		background: rgb(15 23 42 / 0.62);
		backdrop-filter: blur(6px);
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.6rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: #ffffff;
		opacity: 0;
		transform: translateY(-4px);
		transition:
			opacity 240ms ease,
			transform 240ms ease;
		pointer-events: none;
	}

	.case-open svg {
		width: 0.75rem;
		height: 0.75rem;
	}

	.case-line {
		position: absolute;
		right: 0;
		bottom: 0;
		left: 0;
		height: 2px;
		background: linear-gradient(90deg, rgb(2 132 199), rgb(6 182 212) 55%, rgb(99 102 241));
		transform: scaleX(0);
		transform-origin: left;
		transition: transform 700ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.case-card:hover .case-open,
	.case-card:focus-visible .case-open {
		opacity: 1;
		transform: translateY(0);
	}

	.case-card:hover .case-line,
	.case-card:focus-visible .case-line {
		transform: scaleX(1);
	}

	/* Tags + links */
	.work-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin: 1rem 0 0;
		padding: 0;
	}

	.work-tag {
		list-style: none;
		padding: 0.12rem 0.45rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 0.375rem;
		font-size: 0.68rem;
		font-weight: 500;
		line-height: 1.45;
		color: rgb(51 65 85);
	}

	.work-tag.is-more {
		border-style: dashed;
		color: rgb(100 116 139);
	}

	.work-link {
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		padding: 0;
		border: 0;
		background: none;
		font-size: 0.84rem;
		font-weight: 600;
		color: rgb(71 85 105);
		text-decoration: none;
		cursor: pointer;
		transition: color 200ms ease;
	}

	.work-link.is-strong {
		color: rgb(15 23 42);
	}

	.work-link:hover,
	.work-link:focus-visible {
		color: rgb(2 132 199);
	}

	.work-arrow {
		width: 0.9rem;
		height: 0.9rem;
		transition: transform 220ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.work-link:hover .work-arrow,
	.work-link:focus-visible .work-arrow {
		transform: translate(2px, -2px);
	}

	/* Modal */
	.work-modal {
		position: fixed;
		inset: 0;
		z-index: 200;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 1rem;
		background: rgb(2 6 23 / 0.66);
		backdrop-filter: blur(8px);
	}

	.work-backdrop {
		position: absolute;
		inset: 0;
		border: 0;
		background: transparent;
		cursor: zoom-out;
	}

	.work-panel {
		position: relative;
		z-index: 1;
		display: grid;
		grid-template-columns: minmax(0, 1.5fr) minmax(0, 1fr);
		width: 100%;
		max-width: 74rem;
		height: min(46rem, calc(100dvh - 2rem));
		overflow: hidden;
		border: 1px solid rgb(226 232 240);
		border-radius: 0.85rem;
		background: #ffffff;
		animation: work-panel-in 260ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	@keyframes work-panel-in {
		from {
			opacity: 0;
			transform: translateY(14px) scale(0.985);
		}
	}

	.work-panel-line {
		position: absolute;
		top: 0;
		right: 0;
		left: 0;
		z-index: 3;
		height: 2px;
		background: linear-gradient(90deg, rgb(2 132 199), rgb(6 182 212), rgb(99 102 241));
	}

	.work-close {
		position: absolute;
		top: 0.85rem;
		right: 0.85rem;
		z-index: 5;
		display: grid;
		place-items: center;
		width: 2.1rem;
		height: 2.1rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 999px;
		background: #ffffff;
		color: rgb(15 23 42);
		cursor: pointer;
		transition:
			border-color 200ms ease,
			color 200ms ease;
	}

	.work-close:hover {
		border-color: rgb(2 132 199);
		color: rgb(2 132 199);
	}

	.work-close svg {
		width: 1rem;
		height: 1rem;
	}

	.work-viewer {
		display: flex;
		min-width: 0;
		min-height: 0;
		flex-direction: column;
		border-right: 1px solid rgb(226 232 240);
	}

	.work-stage {
		position: relative;
		display: flex;
		flex: 1;
		min-height: 0;
		align-items: center;
		justify-content: center;
		padding: 1.5rem 1.25rem 1rem;
	}

	.work-stage img {
		display: block;
		width: auto;
		height: auto;
		max-width: 100%;
		max-height: 100%;
		border-radius: 0.5rem;
	}

	.work-nav {
		position: absolute;
		top: 50%;
		display: grid;
		place-items: center;
		width: 2.4rem;
		height: 2.4rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 999px;
		background: rgb(255 255 255 / 0.92);
		backdrop-filter: blur(6px);
		color: rgb(15 23 42);
		cursor: pointer;
		transform: translateY(-50%);
		transition:
			border-color 200ms ease,
			color 200ms ease;
	}

	.work-nav:hover {
		border-color: rgb(2 132 199);
		color: rgb(2 132 199);
	}

	.work-nav svg {
		width: 1rem;
		height: 1rem;
	}

	.work-nav.is-prev {
		left: 0.4rem;
	}

	.work-nav.is-next {
		right: 0.4rem;
	}

	.work-thumbs {
		display: flex;
		flex-shrink: 0;
		gap: 0.5rem;
		padding: 0.85rem 1.25rem 1.1rem;
		overflow-x: auto;
		border-top: 1px solid rgb(226 232 240);
		scrollbar-width: thin;
	}

	.work-thumb {
		flex: 0 0 auto;
		width: 4.5rem;
		aspect-ratio: 16 / 10;
		padding: 0;
		border: 0;
		border-radius: 0.375rem;
		background: transparent;
		overflow: hidden;
		cursor: pointer;
		opacity: 0.4;
		transition: opacity 200ms ease;
	}

	.work-thumb img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.work-thumb:hover {
		opacity: 0.75;
	}

	.work-thumb.is-active {
		opacity: 1;
		outline: 2px solid rgb(2 132 199);
		outline-offset: -2px;
	}

	.work-info {
		min-width: 0;
		min-height: 0;
		overflow-y: auto;
		padding: 1.85rem 1.75rem 2rem;
		scrollbar-width: thin;
	}

	.work-info-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		margin-bottom: 0.85rem;
		padding-right: 2.75rem;
	}

	.work-info-idx {
		margin: 0;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		color: rgb(148 163 184);
	}

	.work-panel-kind {
		margin: 0;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: rgb(3 105 161);
	}

	.work-panel-title {
		margin: 0;
		font-size: 1.75rem;
		line-height: 1.08;
		font-weight: 700;
		letter-spacing: -0.04em;
		color: rgb(15 23 42);
	}

	.work-panel-rule {
		display: block;
		width: 2.5rem;
		height: 2px;
		margin: 1.1rem 0 1.25rem;
		border-radius: 2px;
		background: linear-gradient(90deg, rgb(2 132 199), rgb(99 102 241));
	}

	.work-panel-copy {
		margin: 0;
		font-size: 0.9rem;
		line-height: 1.75;
		color: rgb(71 85 105);
	}

	.work-panel-links {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem 1.4rem;
		margin-top: 1.4rem;
	}

	.work-panel-label {
		margin: 1.9rem 0 0;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.work-panel-nav {
		display: flex;
		justify-content: space-between;
		gap: 1rem;
		margin-top: 2rem;
		padding-top: 1.25rem;
		border-top: 1px solid rgb(226 232 240);
	}

	.work-panel-step {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0;
		border: 0;
		background: none;
		font-size: 0.84rem;
		font-weight: 600;
		color: rgb(71 85 105);
		cursor: pointer;
		transition: color 200ms ease;
	}

	.work-panel-step:hover,
	.work-panel-step:focus-visible {
		color: rgb(2 132 199);
	}

	.work-panel-step svg {
		width: 0.95rem;
		height: 0.95rem;
	}

	/* Dark theme */
	:global(.dark) .case-eyebrow,
	:global(.dark) .work-head p {
		color: rgb(148 163 184);
	}

	:global(.dark) .case-index {
		border-color: rgb(255 255 255 / 0.16);
		color: #7dd3fc;
	}

	:global(.dark) .work-head-line {
		background: linear-gradient(90deg, rgb(56 189 248 / 0.5), rgb(255 255 255 / 0.1));
	}

	:global(.dark) .case-title {
		color: #ffffff;
	}

	:global(.dark) .case-rule {
		background: rgb(255 255 255 / 0.1);
	}

	:global(.dark) .case-copy {
		color: rgb(148 163 184);
	}

	:global(.dark) .case-note {
		color: rgb(100 116 139);
	}

	:global(.dark) .work-tag {
		border-color: rgb(58 58 58);
		color: rgb(203 213 225);
	}

	:global(.dark) .work-tag.is-more {
		color: rgb(148 163 184);
	}

	:global(.dark) .work-link {
		color: rgb(148 163 184);
	}

	:global(.dark) .work-link.is-strong {
		color: #ffffff;
	}

	:global(.dark) .work-link:hover,
	:global(.dark) .work-link:focus-visible {
		color: #7dd3fc;
	}

	:global(.dark) .work-close {
		border-color: rgb(58 58 58);
		background: #111111;
		color: #ffffff;
	}

	:global(.dark) .work-close:hover {
		border-color: #38bdf8;
		color: #38bdf8;
	}

	:global(.dark) .work-viewer {
		border-right-color: rgb(38 38 38);
		border-bottom-color: rgb(38 38 38);
	}

	:global(.dark) .work-nav {
		border-color: rgb(58 58 58);
		background: rgb(17 17 17 / 0.88);
		color: #ffffff;
	}

	:global(.dark) .work-nav:hover {
		border-color: #38bdf8;
		color: #38bdf8;
	}

	:global(.dark) .work-thumbs {
		border-top-color: rgb(38 38 38);
	}

	:global(.dark) .work-thumb.is-active {
		outline-color: #38bdf8;
	}

	:global(.dark) .work-info-idx {
		color: rgb(100 116 139);
	}

	:global(.dark) .work-panel-nav {
		border-top-color: rgb(38 38 38);
	}

	:global(.dark) .work-panel-step {
		color: rgb(148 163 184);
	}

	:global(.dark) .work-panel-step:hover,
	:global(.dark) .work-panel-step:focus-visible {
		color: #7dd3fc;
	}

	:global(.dark) .work-panel {
		border-color: rgb(38 38 38);
		background: #111111;
	}

	:global(.dark) .work-panel-title {
		color: #ffffff;
	}

	:global(.dark) .work-panel-copy {
		color: rgb(148 163 184);
	}

	:global(.dark) .work-panel-kind {
		color: #7dd3fc;
	}

	@media (min-width: 640px) {
		.work-head {
			margin-bottom: 4rem;
		}

		.case-title {
			font-size: 2.15rem;
		}

		.case-open {
			top: 0.9rem;
			right: 0.9rem;
		}

		.work-panel-title {
			font-size: 2.4rem;
		}
	}

	@media (min-width: 768px) {
		.cases {
			gap: 7rem;
		}

		.case {
			grid-template-columns: minmax(0, 0.86fr) minmax(0, 1.14fr);
			gap: 3rem;
		}

		.case.is-flip {
			grid-template-columns: minmax(0, 1.14fr) minmax(0, 0.86fr);
		}

		.case.is-flip .case-info {
			order: 2;
		}

		.case.is-flip .case-gallery {
			order: 1;
		}

		.case-sticky {
			position: sticky;
			top: 22vh;
		}

		.case-gallery {
			--shot-h: clamp(220px, 31vh, 280px);
			--shot-step: 32vh;
		}

		.case-shot {
			top: calc(15vh + var(--i, 0) * 12px);
		}

		.case-title {
			font-size: 2.4rem;
		}
	}

	@media (max-width: 899px) {
		.work-panel {
			grid-template-columns: minmax(0, 1fr);
			grid-template-rows: minmax(0, 42vh) minmax(0, 1fr);
			height: calc(100dvh - 1.5rem);
		}

		.work-viewer {
			border-right: 0;
			border-bottom: 1px solid rgb(226 232 240);
		}

		.work-stage {
			padding: 1rem 0.85rem 0.65rem;
		}

		.work-thumbs {
			padding: 0.65rem 1rem 0.8rem;
		}

		.work-thumb {
			width: 3.6rem;
		}

		.work-info {
			padding: 1.4rem 1.25rem 1.75rem;
		}

		.work-info-head {
			padding-right: 2.5rem;
		}

		.work-panel-title {
			font-size: 1.65rem;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.work-panel {
			animation: none;
		}

		.case-sticky {
			position: static;
		}

		.case-shot {
			position: static;
		}

		.case-shot + .case-shot {
			margin-top: 1.25rem;
		}

		.case-card {
			transform: none;
			filter: none;
			transition: none;
		}

		.case-open,
		.case-line,
		.work-arrow,
		.work-link {
			transition: none;
		}
	}
</style>
