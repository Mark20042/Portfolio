<script lang="ts">
	import { onMount } from 'svelte';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';
	import { portal } from '$lib/actions/portal';
	import crmcSeal from '$lib/images/schools/crmc.webp';
	import cbshsSeal from '$lib/images/schools/cbshs.webp';
	import flyrankRole from '$lib/images/experiences/FlyRankAIBackEndAIEngineering.png';
	import partTimeLogo from '$lib/images/experiences/6010.webp';
	import fairbankImmersion from '$lib/images/experiences/fairbank_immersion.jpg';
	import datacampLogo from '$lib/images/experiences/datacamp.png';

	type Proof = {
		src?: string;
		alt: string;
		fit?: 'cover' | 'contain';
		/** Logo proofs show as a small square mark, like the school seals. */
		logo?: boolean;
		monogram?: string;
		label?: string;
	};

	type TimelineItem = {
		kind: 'Experience' | 'Education';
		title: string;
		meta: string;
		years: string;
		stack?: string;
		highlights?: string[];
		note?: string;
		proofs: Proof[];
	};

	type Point = { x: number; y: number };
	type Box = { left: number; right: number };

	const LANE = 24;
	const EDGE = 14;
	const RADIUS = 48;

	let board = $state<HTMLDivElement | null>(null);
	let waterPath = $state<SVGPathElement | null>(null);
	let curvePath = $state('');
	let boardWidth = $state(1);
	let boardHeight = $state(1);
	let flowLen = $state(0);
	let reachedRows = $state<boolean[]>([]);
	let nodePoints: Point[] = [];
	let nodeLens: number[] = [];
	let pathLen = $state(0);
	let tipX = $state(0);
	let tipY = $state(0);
	let reducedMotion = $state(false);
	let viewer = $state<{ shots: Proof[]; index: number } | null>(null);
	let flowOffset = $derived(Math.max(pathLen - flowLen, 0));
	let showTip = $derived(flowLen > 4 && flowLen < pathLen - 2);

	const items: TimelineItem[] = [
		{
			kind: 'Experience',
			title: 'DataCamp Scholarship by Data Engineering Pilipinas',
			meta: 'DataCamp',
			years: 'December 2026 – Present',
			note: 'Selected scholar for data engineering learning on DataCamp.',
			proofs: [
				{
					src: datacampLogo,
					alt: 'DataCamp logo',
					fit: 'contain',
					logo: true
				}
			]
		},
		{
			kind: 'Experience',
			title: 'Full-Stack Web Developer · Part Time',
			meta: '6010 Digital Solutions · La Paz, Bogo City, Cebu',
			years: 'September 2026 – Present',
			stack: 'Laravel, React, Inertia.js, OAuth',
			highlights: [
				'Developed full-stack web applications with responsive React and Inertia.js frontends and Laravel APIs.',
				'Integrated OAuth authentication and role-based access control for reliable session management.',
				'Worked with stakeholders to translate business processes into maintainable, production-ready software.'
			],
			proofs: [
				{
					src: partTimeLogo,
					alt: '6010 Digital Solutions logo',
					fit: 'contain',
					logo: true
				}
			]
		},
		{
			kind: 'Experience',
			title: 'Backend AI Engineering Internship',
			meta: 'FlyRank AI · Chicago, Illinois, United States',
			years: 'July 2026 – December 2026',
			stack: 'Next.js, FastAPI, Express.js, Node.js, PostgreSQL, Supabase, Neon, SQLite, Zod',
			highlights: [
				'Architected retrieval-backed answer flows and RAG pipelines using semantic embeddings, vector retrieval, and custom chunking to reduce hallucinations and ground model outputs.',
				'Engineered API contracts and tool-calling workflows with Zod validation, structured outputs, and upstream API failure handling.',
				'Built automated evaluation harnesses to assess latency, answer correctness, and grounding quality; implemented fallbacks and error handling for rate limits and model degradation.'
			],
			proofs: [
				{
					src: flyrankRole,
					alt: 'FlyRank AI backend AI engineering certificate',
					fit: 'contain'
				}
			]
		},
		{
			kind: 'Education',
			title: 'Bachelor of Science in Information Technology',
			meta: 'Cebu Roosevelt Memorial Colleges',
			years: '2023 – Present',
			note: 'Undergraduate studies in information technology, with coursework across software, systems, and applied projects.',
			proofs: [{ src: crmcSeal, alt: 'Cebu Roosevelt Memorial Colleges seal', fit: 'contain' }]
		},
		{
			kind: 'Experience',
			title: 'IT Work Immersion Trainee',
			meta: 'First Agro-Industrial Bank Inc. · Bogo City, Cebu',
			years: 'April 2023',
			stack: 'Java, Java Swing, MySQL, NetBeans',
			note: 'Developed a Java Swing desktop application with authentication and basic CRUD features, backed by MySQL.',
			proofs: [
				{
					src: fairbankImmersion,
					alt: 'First Agro-Industrial Bank IT work immersion photo',
					fit: 'cover'
				}
			]
		},
		{
			kind: 'Education',
			title: 'Senior High School',
			meta: 'City of Bogo Senior High School',
			years: '2021 – 2023',
			note: 'Senior high school studies that led into the information technology degree.',
			proofs: [{ src: cbshsSeal, alt: 'City of Bogo Senior High School seal', fit: 'contain' }]
		}
	];

	function roundedPath(points: Point[], radius: number) {
		if (points.length < 2) return '';
		let d = `M ${points[0].x.toFixed(2)} ${points[0].y.toFixed(2)}`;
		for (let i = 1; i < points.length - 1; i += 1) {
			const p0 = points[i - 1];
			const p1 = points[i];
			const p2 = points[i + 1];
			const len1 = Math.hypot(p1.x - p0.x, p1.y - p0.y);
			const len2 = Math.hypot(p2.x - p1.x, p2.y - p1.y);
			if (len1 < 0.5 || len2 < 0.5) continue;
			const u1x = (p1.x - p0.x) / len1;
			const u1y = (p1.y - p0.y) / len1;
			const u2x = (p2.x - p1.x) / len2;
			const u2y = (p2.y - p1.y) / len2;
			const r = Math.min(radius, len1 / 2, len2 / 2);
			const ax = p1.x - u1x * r;
			const ay = p1.y - u1y * r;
			const bx = p1.x + u2x * r;
			const by = p1.y + u2y * r;
			const k = r * 0.5523;
			d += ` L ${ax.toFixed(2)} ${ay.toFixed(2)}`;
			d += ` C ${(ax + u1x * k).toFixed(2)} ${(ay + u1y * k).toFixed(2)}, ${(bx - u2x * k).toFixed(2)} ${(by - u2y * k).toFixed(2)}, ${bx.toFixed(2)} ${by.toFixed(2)}`;
		}
		const last = points[points.length - 1];
		d += ` L ${last.x.toFixed(2)} ${last.y.toFixed(2)}`;
		return d;
	}

	function buildRiver(points: Point[], leftLane: number, rightLane: number) {
		if (points.length < 2) return '';
		const route: Point[] = [points[0]];
		let side: 'left' | 'right' = 'right';
		for (let i = 1; i < points.length; i += 1) {
			const lane = side === 'right' ? rightLane : leftLane;
			route.push({ x: lane, y: points[i - 1].y }, { x: lane, y: points[i].y });
			side = side === 'right' ? 'left' : 'right';
			if (i < points.length - 1) {
				const nextLane = side === 'right' ? rightLane : leftLane;
				route.push({ x: nextLane, y: points[i].y });
			} else {
				route.push(points[i]);
			}
		}
		const clean = route.filter(
			(point, index) =>
				index === 0 ||
				Math.hypot(point.x - route[index - 1].x, point.y - route[index - 1].y) > 0.6
		);
		return roundedPath(clean, RADIUS);
	}

	function syncPath() {
		if (!board) return;
		const rect = board.getBoundingClientRect();
		boardWidth = Math.max(rect.width, 1);
		boardHeight = Math.max(rect.height, 1);
		const steps = Array.from(board.querySelectorAll<HTMLElement>('.snake-step'));
		const nodes = Array.from(board.querySelectorAll<HTMLElement>('.step-node'));
		if (steps.length === 0 || nodes.length === 0) return;
		const boxes: Box[] = steps.map((step) => {
			const r = step.getBoundingClientRect();
			return { left: r.left - rect.left, right: r.right - rect.left };
		});
		const points: Point[] = nodes.map((node) => {
			const r = node.getBoundingClientRect();
			return {
				x: r.left - rect.left + r.width / 2,
				y: r.top - rect.top + r.height / 2
			};
		});
		nodePoints = points;
		nodeLens = [];
		const narrow = window.matchMedia('(max-width: 767px)').matches;
		if (narrow) {
			const first = points[0];
			const last = points[points.length - 1];
			curvePath = roundedPath([first, { x: first.x, y: last.y }], RADIUS);
			return;
		}
		const left = Math.max(Math.min(...boxes.map((box) => box.left)) - LANE, EDGE);
		const right = Math.min(Math.max(...boxes.map((box) => box.right)) + LANE, boardWidth - EDGE);
		curvePath = buildRiver(points, left, right);
	}

	function computeNodeLens() {
		if (!waterPath || pathLen <= 0 || nodePoints.length === 0) {
			nodeLens = [];
			return;
		}
		const samples = Math.max(120, Math.ceil(pathLen / 6));
		const best = nodePoints.map(() => ({ dist: Infinity, len: 0 }));
		for (let s = 0; s <= samples; s += 1) {
			const len = (pathLen * s) / samples;
			const pt = waterPath.getPointAtLength(len);
			nodePoints.forEach((node, i) => {
				const d = Math.hypot(pt.x - node.x, pt.y - node.y);
				if (d < best[i].dist) best[i] = { dist: d, len };
			});
		}
		nodeLens = best.map((b) => b.len);
	}

	function updateScroll() {
		if (!board) return;
		const rect = board.getBoundingClientRect();
		const start = window.innerHeight * 0.85;
		const travel = Math.max(rect.height + window.innerHeight * 0.2, 1);
		const progress = reducedMotion
			? 1
			: Math.min(1, Math.max(0, (start - rect.top) / travel));
		flowLen = progress * pathLen;
		if (waterPath && pathLen > 0) {
			const tip = waterPath.getPointAtLength(Math.min(flowLen, pathLen));
			tipX = tip.x;
			tipY = tip.y;
		}
		reachedRows = items.map((_, i) => {
			const mark = nodeLens[i];
			return mark === undefined ? false : flowLen >= mark - 2;
		});
	}

	function tiltMedia(event: PointerEvent) {
		const el = event.currentTarget as HTMLElement;
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		const rect = el.getBoundingClientRect();
		const px = (event.clientX - rect.left) / rect.width - 0.5;
		const py = (event.clientY - rect.top) / rect.height - 0.5;
		el.style.setProperty('--ry', `${(px * 9).toFixed(2)}deg`);
		el.style.setProperty('--rx', `${(-py * 9).toFixed(2)}deg`);
		el.style.setProperty('--mx', `${((px + 0.5) * 100).toFixed(1)}%`);
		el.style.setProperty('--my', `${((py + 0.5) * 100).toFixed(1)}%`);
	}

	function resetMedia(event: PointerEvent) {
		const el = event.currentTarget as HTMLElement;
		el.style.setProperty('--ry', '0deg');
		el.style.setProperty('--rx', '0deg');
	}

	function openViewer(shots: Proof[], index: number) {
		viewer = { shots, index };
	}

	function closeViewer() {
		viewer = null;
	}

	function moveViewer(delta: number) {
		if (!viewer) return;
		const total = viewer.shots.length;
		viewer = { shots: viewer.shots, index: (viewer.index + delta + total) % total };
	}

	$effect(() => {
		document.body.style.overflow = viewer ? 'hidden' : '';
	});

	onMount(() => {
		const onKey = (event: KeyboardEvent) => {
			if (!viewer) return;
			if (event.key === 'Escape') closeViewer();
			else if (event.key === 'ArrowRight') moveViewer(1);
			else if (event.key === 'ArrowLeft') moveViewer(-1);
		};
		window.addEventListener('keydown', onKey);
		let frame = 0;
		let needsSync = true;
		let measure = false;

		const motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
		reducedMotion = motionQuery.matches;

		function onFrame() {
			frame = 0;
			if (needsSync) {
				needsSync = false;
				syncPath();
				measure = true;
				frame = requestAnimationFrame(onFrame);
				return;
			}
			if (measure && waterPath) {
				measure = false;
				const len = waterPath.getTotalLength();
				if (len > 0) pathLen = len;
				computeNodeLens();
			}
			updateScroll();
		}

		function schedule(resync: boolean) {
			if (resync) needsSync = true;
			if (frame) return;
			frame = requestAnimationFrame(onFrame);
		}

		const onScroll = () => schedule(false);
		const onResize = () => schedule(true);
		const onMotion = () => {
			reducedMotion = motionQuery.matches;
			schedule(true);
		};

		schedule(true);
		const observer = new ResizeObserver(() => schedule(true));
		if (board) observer.observe(board);
		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onResize);
		motionQuery.addEventListener('change', onMotion);
		document.fonts?.ready.then(() => schedule(true));

		return () => {
			cancelAnimationFrame(frame);
			observer.disconnect();
			window.removeEventListener('scroll', onScroll);
			window.removeEventListener('resize', onResize);
			window.removeEventListener('keydown', onKey);
			motionQuery.removeEventListener('change', onMotion);
		};
	});
</script>

{#snippet step(item: TimelineItem)}
	{@const tags = item.stack?.split(',').map((tag) => tag.trim()) ?? []}
	{@const shots = item.proofs.filter((proof) => proof.src)}
	{@const visible = shots.slice(0, 4)}
	{@const extra = shots.length - visible.length}
	{@const isMark = item.kind === 'Education' || visible[0]?.logo === true}
	<article class="snake-step" class:is-edu={item.kind === 'Education'}>
		<div class="step-rail">
			<span class="step-node" aria-hidden="true">
				{#if item.kind === 'Experience'}
					<svg
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="1.9"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<rect x="2.5" y="7" width="19" height="13" rx="2.5" />
						<path d="M8.5 7V5.2A2.2 2.2 0 0 1 10.7 3h2.6a2.2 2.2 0 0 1 2.2 2.2V7" />
						<path d="M2.5 12.5h19" />
					</svg>
				{:else}
					<svg
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="1.9"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path d="M22 9.5 12 4.5 2 9.5l10 5 10-5Z" />
						<path d="M6 11.8v5.2c0 1.5 2.7 2.8 6 2.8s6-1.3 6-2.8v-5.2" />
					</svg>
				{/if}
			</span>
		</div>
		<div class="step-eyebrow">
			<span class="step-kind">{item.kind}</span>
			<span class="step-years">{item.years}</span>
		</div>
		<div class="step-head">
			<h3>{item.title}</h3>
			<p class="step-meta">{item.meta}</p>
		</div>
		<div class="step-rule"></div>
		{#if item.highlights}
			<ul class="step-copy">
				{#each item.highlights as highlight}
					<li>{highlight}</li>
				{/each}
			</ul>
		{:else if item.note}
			<p class="step-note">{item.note}</p>
		{/if}
		{#if tags.length}
			<ul class="step-tags">
				{#each tags as tag, tagIndex}
					<li class="step-tag" style={`--t:${tagIndex};`}>{tag}</li>
				{/each}
			</ul>
		{/if}
	</article>
	{#if shots.length > 0}
		<figure class="step-media" class:is-seal={isMark && visible.length === 1}>
			<div class="media-grid" class:is-single={visible.length === 1}>
				{#each visible as shot, i}
					<button
						type="button"
						class="media-frame"
						class:is-contain={shot.fit === 'contain'}
						class:is-lead={visible.length > 1 && i === 0}
						onpointermove={tiltMedia}
						onpointerleave={resetMedia}
						onpointercancel={resetMedia}
						onclick={() => openViewer(shots, i)}
						aria-label={shots.length > 1
							? `Open image ${i + 1} of ${shots.length}: ${shot.alt}`
							: `Open image: ${shot.alt}`}
					>
						<img src={shot.src} alt={shot.alt} loading="lazy" decoding="async" />
						{#if extra > 0 && i === visible.length - 1}
							<span class="media-more">+{extra}</span>
						{/if}
						<span class="media-zoom" aria-hidden="true">
							<svg
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
							>
								<path d="M17 3h4v4" />
								<path d="M21 3l-7 7" />
								<path d="M7 21H3v-4" />
								<path d="M3 21l7-7" />
							</svg>
						</span>
					</button>
				{/each}
			</div>
		</figure>
	{:else if item.proofs.length > 0}
		<figure class="step-media">
			<div class="media-grid is-single">
				{#each item.proofs as proof}
					<div
						class="media-frame is-plate"
						role="presentation"
						onpointermove={tiltMedia}
						onpointerleave={resetMedia}
						onpointercancel={resetMedia}
					>
						<div class="media-plate" role="img" aria-label={proof.alt}>
							<span class="plate-mono">{proof.monogram}</span>
							{#if proof.label}
								<span class="plate-label">{proof.label}</span>
							{/if}
						</div>
					</div>
				{/each}
			</div>
		</figure>
	{/if}
{/snippet}

<section
	id="experience-education"
	class="scroll-mt-10 lg:relative lg:left-1/2 lg:w-[min(1080px,calc(100vw_-_19rem))] lg:-translate-x-1/2 xl:w-[min(1080px,calc(100vw_-_22rem))]"
	aria-labelledby="experience-education-heading"
>
	<StaggerReveal delay={40} stagger={90} duration={650}>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			Experience / Education
		</p>
	</StaggerReveal>
	<div class="mt-7 mb-10 grid gap-7 md:grid-cols-2 md:gap-12">
		<StaggerReveal delay={90} stagger={90} duration={700}>
			<h2
				id="experience-education-heading"
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				Learning by<br />building.
			</h2>
		</StaggerReveal>
		<StaggerReveal delay={150} stagger={90} duration={700}>
			<p class="max-w-md text-base leading-7 text-slate-600 dark:text-slate-400">
				Hands-on experience across AI, web development, and software engineering, grounded in my
				studies.
			</p>
		</StaggerReveal>
	</div>

	<div bind:this={board} class="snake">
		<svg class="river" viewBox={`0 0 ${boardWidth} ${boardHeight}`} aria-hidden="true">
			<defs>
				<linearGradient
					id="edu-line-grad"
					gradientUnits="userSpaceOnUse"
					x1="0"
					y1="0"
					x2={boardWidth}
					y2="0"
					spreadMethod="repeat"
				>
					<stop offset="0" style="stop-color: var(--edu-grad-1)" />
					<stop offset="0.34" style="stop-color: var(--edu-grad-2)" />
					<stop offset="0.68" style="stop-color: var(--edu-grad-3)" />
					<stop offset="1" style="stop-color: var(--edu-grad-1)" />
					{#if !reducedMotion}
						<animateTransform
							attributeName="gradientTransform"
							type="translate"
							from={`${-boardWidth} 0`}
							to="0 0"
							dur="6s"
							repeatCount="indefinite"
						/>
					{/if}
				</linearGradient>
				<mask
					id="edu-line-mask"
					maskUnits="userSpaceOnUse"
					x="-24"
					y="-24"
					width={boardWidth + 48}
					height={boardHeight + 48}
				>
					<path
						d={curvePath}
						fill="none"
						stroke="#ffffff"
						stroke-width="24"
						stroke-linecap="round"
						stroke-dasharray={pathLen}
						stroke-dashoffset={flowOffset}
					/>
				</mask>
			</defs>
			<g mask="url(#edu-line-mask)">
				<path class="river-glow" d={curvePath}></path>
				<path bind:this={waterPath} class="river-fill" d={curvePath}></path>
				{#if !reducedMotion && curvePath}
					<circle class="river-spark" r="2.4">
						<animateMotion path={curvePath} dur="6s" repeatCount="indefinite" begin="0s" />
					</circle>
					<circle class="river-spark is-soft" r="1.7">
						<animateMotion path={curvePath} dur="6s" repeatCount="indefinite" begin="-3s" />
					</circle>
				{/if}
			</g>
			{#if showTip}
				<g class="river-tip" transform={`translate(${tipX.toFixed(1)} ${tipY.toFixed(1)})`}>
					<circle class="tip-ring" r="7" />
					<circle class="tip-dot" r="4" />
				</g>
			{/if}
		</svg>

		{#each items as item, index}
			<div
				class="snake-row"
				class:is-reverse={index % 2 === 1}
				class:is-reached={reachedRows[index]}
			>
				{@render step(item)}
			</div>
		{/each}
	</div>
</section>

{#if viewer}
	{@const shot = viewer.shots[viewer.index]}
	<div
		use:portal
		class="lightbox"
		role="dialog"
		aria-modal="true"
		aria-label={`Image viewer: ${shot.alt}`}
	>
		<button type="button" class="lightbox-backdrop" onclick={closeViewer} aria-label="Close image"></button>
		<img class="lightbox-img" src={shot.src} alt={shot.alt} />
		<button type="button" class="lightbox-btn lightbox-close" onclick={closeViewer} aria-label="Close image">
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
		{#if viewer.shots.length > 1}
			<button
				type="button"
				class="lightbox-btn lightbox-prev"
				onclick={() => moveViewer(-1)}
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
				class="lightbox-btn lightbox-next"
				onclick={() => moveViewer(1)}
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
			<p class="lightbox-count">{viewer.index + 1} / {viewer.shots.length}</p>
		{/if}
	</div>
{/if}

<style>
	.snake {
		--edu-grad-1: #0284c7;
		--edu-grad-2: #06b6d4;
		--edu-grad-3: #6366f1;
		position: relative;
		display: grid;
		gap: 4.5rem;
		padding: 0.75rem 3rem 2.5rem;
		overflow: visible;
	}

	.river {
		position: absolute;
		inset: 0;
		z-index: 0;
		width: 100%;
		height: 100%;
		overflow: visible;
		pointer-events: none;
	}

	.river-glow,
	.river-fill {
		fill: none;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.river-glow {
		stroke: url(#edu-line-grad);
		stroke-width: 12;
		opacity: 0.24;
		filter: blur(4px);
		animation: line-glow 3.6s ease-in-out infinite;
	}

	@keyframes line-glow {
		0%,
		100% {
			opacity: 0.18;
		}
		50% {
			opacity: 0.4;
		}
	}

	.river-fill {
		stroke: url(#edu-line-grad);
		stroke-width: 3;
	}

	.river-spark {
		fill: #f0f9ff;
		opacity: 0.9;
		filter: drop-shadow(0 0 5px rgb(56 189 248 / 0.9));
	}

	.river-spark.is-soft {
		opacity: 0.6;
	}

	.tip-ring {
		fill: none;
		stroke: var(--edu-grad-2);
		stroke-width: 2;
		transform-box: fill-box;
		transform-origin: center;
		animation: tip-pulse 1.8s ease-out infinite;
	}

	.tip-dot {
		fill: var(--edu-grad-3);
		stroke: #ffffff;
		stroke-width: 2;
	}

	@keyframes tip-pulse {
		0% {
			transform: scale(0.5);
			opacity: 0.85;
		}
		100% {
			transform: scale(2.1);
			opacity: 0;
		}
	}

	.snake-row {
		position: relative;
		z-index: 1;
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
		column-gap: 3.5rem;
		align-items: start;
	}

	.snake-step {
		position: relative;
		width: 100%;
		max-width: 30rem;
		grid-column: 1;
		grid-row: 1;
		justify-self: start;
	}

	.snake-row.is-reverse .snake-step {
		grid-column: 2;
		justify-self: end;
	}

	.step-rail {
		display: flex;
		align-items: center;
		margin-bottom: 1.15rem;
	}

	.step-node {
		display: grid;
		place-items: center;
		width: 2rem;
		height: 2rem;
		flex-shrink: 0;
		border: 1px solid rgb(255 255 255 / 0.9);
		border-radius: 999px;
		background: #ffffff;
		color: rgb(12 74 110);
		box-shadow: 0 0 0 1px rgb(3 105 161 / 0.35);
		opacity: 0;
		transform: scale(0.35);
		transition:
			opacity 220ms ease,
			transform 620ms cubic-bezier(0.34, 1.56, 0.64, 1),
			background 250ms ease,
			border-color 250ms ease,
			color 250ms ease;
	}

	.step-node svg {
		width: 1rem;
		height: 1rem;
	}

	.snake-row.is-reached .step-node {
		opacity: 1;
		transform: scale(1);
		border-color: transparent;
		background: linear-gradient(135deg, #0284c7, #4f46e5);
		color: #ffffff;
		animation: node-pulse 2.4s ease-out infinite;
	}

	.snake-row.is-reached .step-node svg {
		animation: node-icon 3.6s ease-in-out infinite;
	}

	@keyframes node-icon {
		0%,
		100% {
			transform: translateY(0) rotate(0deg);
		}
		50% {
			transform: translateY(-1.5px) rotate(-5deg);
		}
	}

	@keyframes node-pulse {
		0% {
			box-shadow:
				inset 0 1px 1px rgb(255 255 255 / 0.45),
				0 0 0 0 rgb(56 189 248 / 0.45);
		}
		100% {
			box-shadow:
				inset 0 1px 1px rgb(255 255 255 / 0.45),
				0 0 0 12px rgb(56 189 248 / 0);
		}
	}

	.step-eyebrow {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.35rem 0.65rem;
		margin-bottom: 0.5rem;
	}

	.step-kind {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: rgb(3 105 161);
		white-space: nowrap;
	}

	.snake-step.is-edu .step-kind {
		color: rgb(180 83 9);
	}

	.step-years {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.74rem;
		font-weight: 600;
		letter-spacing: 0.02em;
		color: rgb(51 65 85);
		white-space: nowrap;
	}

	.snake-step h3 {
		font-size: 1.1rem;
		line-height: 1.3;
		font-weight: 700;
		letter-spacing: -0.02em;
		color: rgb(15 23 42);
	}

	.step-meta {
		margin-top: 0.25rem;
		font-size: 0.85rem;
		line-height: 1.45;
		color: rgb(100 116 139);
	}

	.step-rule {
		height: 1px;
		margin-top: 0.85rem;
		background: rgb(226 232 240);
	}

	.step-copy {
		display: grid;
		gap: 0.35rem;
		margin-top: 0.85rem;
		font-size: 0.86rem;
		line-height: 1.6;
		color: rgb(71 85 105);
	}

	.step-copy li {
		position: relative;
		padding-left: 0.95rem;
		list-style: none;
	}

	.step-copy li::before {
		content: '–';
		position: absolute;
		left: 0;
		color: rgb(148 163 184);
	}

	.step-note {
		margin-top: 0.85rem;
		font-size: 0.86rem;
		line-height: 1.6;
		color: rgb(71 85 105);
	}

	.step-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin-top: 0.9rem;
		padding: 0;
	}

	.step-tag {
		list-style: none;
		padding: 0.12rem 0.45rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 0.375rem;
		font-size: 0.68rem;
		font-weight: 500;
		line-height: 1.45;
		color: rgb(51 65 85);
	}

	.step-eyebrow,
	.step-head,
	.step-rule,
	.step-copy,
	.step-note,
	.step-tags {
		opacity: 0;
		transition:
			opacity 650ms ease,
			transform 800ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.step-eyebrow {
		transform: translateY(8px);
	}

	.step-head {
		transform: translateY(14px);
		transition-delay: 60ms;
	}

	.step-rule {
		transform: scaleX(0);
		transform-origin: left;
		transition-delay: 110ms;
	}

	.step-copy,
	.step-note {
		transform: translateY(14px);
		transition-delay: 150ms;
	}

	.step-tags {
		transform: translateY(12px);
		transition-delay: 200ms;
	}

	.step-copy li,
	.step-tag {
		transform: translateY(6px);
		transition: transform 650ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.step-copy li {
		transition-delay: 190ms;
	}

	.step-copy li:nth-child(2) {
		transition-delay: 230ms;
	}

	.step-copy li:nth-child(3) {
		transition-delay: 290ms;
	}

	.step-copy li:nth-child(4) {
		transition-delay: 350ms;
	}

	.step-tag {
		transition-delay: calc(230ms + var(--t, 0) * 40ms);
	}

	.snake-row.is-reached .step-eyebrow,
	.snake-row.is-reached .step-head,
	.snake-row.is-reached .step-rule,
	.snake-row.is-reached .step-copy,
	.snake-row.is-reached .step-note,
	.snake-row.is-reached .step-tags,
	.snake-row.is-reached .step-copy li,
	.snake-row.is-reached .step-tag {
		opacity: 1;
		transform: none;
	}

	.step-media {
		position: relative;
		grid-column: 2;
		grid-row: 1;
		justify-self: end;
		width: 100%;
		max-width: 34rem;
		margin: 2.5rem 0 0;
		opacity: 0;
		filter: saturate(0.7);
		transform: perspective(1000px) translateY(24px) rotateX(6deg);
		transform-origin: center top;
		transition:
			opacity 600ms ease,
			filter 600ms ease,
			transform 750ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.snake-row.is-reverse .step-media {
		grid-column: 1;
		justify-self: start;
	}

	.step-media.is-seal {
		max-width: 12rem;
	}

	.step-media.is-seal .media-frame {
		aspect-ratio: 1 / 1;
	}

	.snake-row.is-reached .step-media {
		opacity: 1;
		filter: none;
		transform: none;
	}

	.media-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		grid-auto-rows: 6.5rem;
		gap: 0.6rem;
	}

	.media-grid.is-single {
		grid-template-columns: minmax(0, 1fr);
		grid-auto-rows: auto;
	}

	.media-frame {
		position: relative;
		display: block;
		width: 100%;
		height: 100%;
		min-height: 6.5rem;
		padding: 0;
		overflow: hidden;
		border: 0;
		border-radius: 0.6rem;
		background: transparent;
		transform: perspective(900px) rotateX(var(--rx, 0deg)) rotateY(var(--ry, 0deg));
		transition: transform 260ms ease;
		will-change: transform;
	}

	.media-grid.is-single .media-frame {
		aspect-ratio: 4 / 3;
		height: auto;
	}

	.media-frame.is-lead {
		grid-column: span 2;
		grid-row: span 2;
	}

	.media-grid:not(.is-single) .media-frame:nth-child(2) {
		grid-column: span 2;
	}

	.media-grid:not(.is-single) .media-frame:nth-child(3):last-child {
		grid-column: span 2;
	}

	.media-frame::after {
		content: '';
		position: absolute;
		inset: 0;
		z-index: 2;
		pointer-events: none;
		background: radial-gradient(
			circle at var(--mx, 50%) var(--my, 50%),
			rgb(255 255 255 / 0.32),
			transparent 55%
		);
		opacity: 0;
		transition: opacity 260ms ease;
	}

	.media-frame:hover::after {
		opacity: 1;
	}

	button.media-frame {
		cursor: zoom-in;
	}

	.media-frame img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
		transition: transform 400ms ease;
	}

	button.media-frame:hover img,
	button.media-frame:focus-visible img {
		transform: scale(1.04);
	}

	.media-frame.is-contain img {
		object-fit: contain;
		padding: 0.5rem;
	}

	.media-more {
		position: absolute;
		inset: 0;
		z-index: 2;
		display: grid;
		place-items: center;
		background: rgb(15 23 42 / 0.55);
		color: #ffffff;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 1.1rem;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	.media-zoom {
		position: absolute;
		top: 0.6rem;
		right: 0.6rem;
		z-index: 3;
		display: grid;
		place-items: center;
		width: 1.75rem;
		height: 1.75rem;
		border-radius: 999px;
		background: rgb(15 23 42 / 0.6);
		color: #ffffff;
		opacity: 0;
		transform: scale(0.9);
		transition:
			opacity 200ms ease,
			transform 200ms ease;
	}

	.media-zoom svg {
		width: 0.85rem;
		height: 0.85rem;
	}

	button.media-frame:hover .media-zoom,
	button.media-frame:focus-visible .media-zoom {
		opacity: 1;
		transform: none;
	}

	.lightbox {
		position: fixed;
		inset: 0;
		z-index: 200;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 1rem;
		background: rgb(0 0 0 / 0.82);
		backdrop-filter: blur(10px);
	}

	.lightbox-backdrop {
		position: absolute;
		inset: 0;
		z-index: 0;
		border: 0;
		background: transparent;
		cursor: zoom-out;
	}

	.lightbox-img {
		position: relative;
		z-index: 1;
		width: auto;
		height: auto;
		max-width: min(100%, 72rem);
		max-height: 84dvh;
		object-fit: contain;
		border-radius: 0.75rem;
	}

	.lightbox-btn {
		position: absolute;
		z-index: 2;
		display: grid;
		place-items: center;
		width: 2.5rem;
		height: 2.5rem;
		border: 1px solid rgb(255 255 255 / 0.18);
		border-radius: 999px;
		background: rgb(17 17 17 / 0.72);
		color: #ffffff;
		cursor: pointer;
		transition:
			background 200ms ease,
			border-color 200ms ease;
	}

	.lightbox-btn:hover {
		background: rgb(255 255 255 / 0.16);
		border-color: rgb(255 255 255 / 0.35);
	}

	.lightbox-btn svg {
		width: 1.1rem;
		height: 1.1rem;
	}

	.lightbox-close {
		top: 1rem;
		right: 1rem;
	}

	.lightbox-prev,
	.lightbox-next {
		top: 50%;
		transform: translateY(-50%);
	}

	.lightbox-prev {
		left: 1rem;
	}

	.lightbox-next {
		right: 1rem;
	}

	.lightbox-count {
		position: absolute;
		bottom: 1.1rem;
		left: 50%;
		z-index: 2;
		margin: 0;
		transform: translateX(-50%);
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.72rem;
		letter-spacing: 0.08em;
		color: rgb(255 255 255 / 0.8);
	}

	.media-plate {
		position: absolute;
		inset: 0;
		display: grid;
		place-items: center;
		background: linear-gradient(135deg, rgb(240 249 255), rgb(238 242 255) 55%, rgb(224 242 254));
		background-size: 160% 160%;
		animation: plate-shift 9s ease-in-out infinite;
	}

	@keyframes plate-shift {
		0%,
		100% {
			background-position: 0% 0%;
		}
		50% {
			background-position: 100% 100%;
		}
	}

	.media-plate::before {
		content: '';
		position: absolute;
		inset: 0;
		background-image: radial-gradient(rgb(100 116 139 / 0.32) 1px, transparent 1px);
		background-size: 14px 14px;
		-webkit-mask-image: radial-gradient(circle at 50% 45%, black, transparent 78%);
		mask-image: radial-gradient(circle at 50% 45%, black, transparent 78%);
	}

	.plate-mono {
		position: relative;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: clamp(2.6rem, 6vw, 4rem);
		font-weight: 800;
		letter-spacing: -0.05em;
		line-height: 1;
		background: linear-gradient(120deg, var(--edu-grad-1), var(--edu-grad-2) 50%, var(--edu-grad-3));
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;
	}

	.plate-label {
		position: absolute;
		left: 1rem;
		bottom: 0.85rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.6rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: rgb(71 85 105);
	}

	:global(.dark) .snake {
		--edu-grad-1: #38bdf8;
		--edu-grad-2: #22d3ee;
		--edu-grad-3: #a5b4fc;
	}

	:global(.dark) .tip-dot {
		stroke: #111111;
	}

	:global(.dark) .step-node {
		border-color: rgb(255 255 255 / 0.85);
		box-shadow: 0 0 0 1px rgb(7 89 133 / 0.8);
	}

	:global(.dark) .snake-row.is-reached .step-node {
		border-color: transparent;
		background: linear-gradient(135deg, #0ea5e9, #6366f1);
		color: #ffffff;
	}

	:global(.dark) .step-kind {
		color: #7dd3fc;
	}

	:global(.dark) .snake-step.is-edu .step-kind {
		color: #fcd34d;
	}

	:global(.dark) .step-years {
		color: rgb(203 213 225);
	}

	:global(.dark) .snake-step h3 {
		color: #ffffff;
	}

	:global(.dark) .step-meta,
	:global(.dark) .step-note,
	:global(.dark) .step-copy {
		color: rgb(148 163 184);
	}

	:global(.dark) .step-rule {
		background: rgb(255 255 255 / 0.1);
	}

	:global(.dark) .step-tag {
		border-color: rgb(58 58 58);
		color: rgb(203 213 225);
	}


	:global(.dark) .media-plate {
		background: linear-gradient(
			135deg,
			rgb(8 47 73 / 0.9),
			rgb(30 27 75 / 0.9) 55%,
			rgb(8 51 68 / 0.9)
		);
	}

	:global(.dark) .media-plate::before {
		background-image: radial-gradient(rgb(255 255 255 / 0.12) 1px, transparent 1px);
	}

	:global(.dark) .plate-label {
		color: rgb(148 163 184);
	}

	@media (prefers-reduced-motion: reduce) {
		.step-node {
			opacity: 1;
			transform: none;
			transition: none;
		}

		.step-media {
			opacity: 1;
			filter: none;
			transform: none;
			transition: none;
		}

		.snake-row.is-reached .step-node,
		.snake-row.is-reached .step-node svg,
		.tip-ring,
		.river-glow,
		.media-plate {
			animation: none;
		}

		.step-eyebrow,
		.step-head,
		.step-rule,
		.step-copy,
		.step-note,
		.step-tags,
		.step-eyebrow,
		.step-head,
		.step-rule,
		.step-copy,
		.step-note,
		.step-tags,
		.step-copy li,
		.step-tag {
			opacity: 1;
			transform: none;
			transition: none;
		}

		.media-frame {
			transform: none;
			transition: none;
		}

		.media-frame::after {
			display: none;
		}

		.river-spark {
			display: none;
		}

		.media-frame img,
		.media-zoom {
			transition: none;
		}

		button.media-frame:hover img,
		button.media-frame:focus-visible img {
			transform: none;
		}
	}

	@media (max-width: 1023px) and (min-width: 768px) {
		.snake {
			padding: 0.75rem 2rem 2.5rem;
			gap: 3.5rem;
		}

		.snake-row {
			column-gap: 2rem;
		}
	}

	@media (max-width: 767px) {
		.snake {
			gap: 2.75rem;
			padding: 0.5rem 0 1.5rem 1.25rem;
		}

		.snake-row {
			grid-template-columns: minmax(0, 1fr);
			column-gap: 0;
		}

		.snake-step,
		.snake-row.is-reverse .snake-step {
			grid-column: 1;
			grid-row: 1;
			justify-self: stretch;
			max-width: none;
			padding-left: 2.25rem;
		}

		.step-media,
		.snake-row.is-reverse .step-media {
			grid-column: 1;
			grid-row: 2;
			justify-self: stretch;
			width: auto;
			max-width: 22rem;
			margin: 1.1rem 0 0 2.25rem;
		}

		.step-media.is-seal,
		.snake-row.is-reverse .step-media.is-seal {
			max-width: 7.5rem;
		}

		.step-rail {
			margin: 0 0 0.9rem -2.25rem;
		}

		.media-frame,
		.media-grid:not(.is-single) .media-frame.is-lead {
			aspect-ratio: 16 / 10;
		}

		.lightbox-prev {
			left: 0.5rem;
		}

		.lightbox-next {
			right: 0.5rem;
		}

		.step-eyebrow {
			gap: 0.3rem 0.5rem;
			margin-bottom: 0.4rem;
		}

		.snake-step h3 {
			font-size: 1.04rem;
		}

		.step-meta {
			font-size: 0.82rem;
		}

		.step-copy,
		.step-note {
			margin-top: 0.7rem;
			font-size: 0.84rem;
			line-height: 1.55;
		}

		.step-tags {
			margin-top: 0.75rem;
			gap: 0.35rem;
		}
	}
</style>
