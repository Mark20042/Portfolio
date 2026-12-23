<script lang="ts">
	import { onMount } from 'svelte';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';
	import crmcSeal from '$lib/images/schools/crmc.webp';
	import cbshsSeal from '$lib/images/schools/cbshs.webp';

	type Proof = {
		src?: string;
		alt: string;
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
	let reached = $state(0);
	let pathLen = $state(0);
	let tipX = $state(0);
	let tipY = $state(0);
	let flowOffset = $derived(Math.max(pathLen - flowLen, 0));
	let showTip = $derived(flowLen > 4 && flowLen < pathLen - 2);

	const items: TimelineItem[] = [
		{
			kind: 'Experience',
			title: 'Backend AI Engineering Internship',
			meta: 'FlyRank AI · Chicago, Illinois, United States',
			years: 'October 2026 – Present',
			stack: 'Next.js, FastAPI, Express.js, Node.js, PostgreSQL, Supabase, Neon, SQLite, Zod',
			highlights: [
				'Architected retrieval-backed answer flows and RAG pipelines using semantic embeddings, vector retrieval, and custom chunking to reduce hallucinations and ground model outputs.',
				'Engineered API contracts and tool-calling workflows with Zod validation, structured outputs, and upstream API failure handling.',
				'Built automated evaluation harnesses to assess latency, answer correctness, and grounding quality; implemented fallbacks and error handling for rate limits and model degradation.'
			],
			proofs: [{ alt: 'FlyRank internship proof photo' }]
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
			proofs: [{ alt: '6010 Digital Solutions work photo' }]
		},
		{
			kind: 'Education',
			title: 'Bachelor of Science in Information Technology',
			meta: 'Cebu Roosevelt Memorial Colleges',
			years: '2023 – Present',
			note: 'Undergraduate studies in information technology, with coursework across software, systems, and applied projects.',
			proofs: [{ src: crmcSeal, alt: 'Cebu Roosevelt Memorial Colleges seal' }]
		},
		{
			kind: 'Experience',
			title: 'IT Work Immersion Trainee',
			meta: 'First Agro-Industrial Bank Inc. · Bogo City, Cebu',
			years: 'April 2023',
			stack: 'Java, Java Swing, MySQL, NetBeans',
			note: 'Developed a Java Swing desktop application with authentication and basic CRUD features, backed by MySQL.',
			proofs: [{ alt: 'IT immersion proof photo' }]
		},
		{
			kind: 'Education',
			title: 'Senior High School',
			meta: 'City of Bogo Senior High School',
			years: '2021 – 2023',
			note: 'Senior high school studies that led into the information technology degree.',
			proofs: [{ src: cbshsSeal, alt: 'City of Bogo Senior High School seal' }]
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

	function updateScroll() {
		if (!board) return;
		const rect = board.getBoundingClientRect();
		const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		const start = window.innerHeight * 0.85;
		const travel = Math.max(rect.height + window.innerHeight * 0.2, 1);
		const progress = reduced ? 1 : Math.min(1, Math.max(0, (start - rect.top) / travel));
		flowLen = progress * pathLen;
		if (waterPath && pathLen > 0) {
			const tip = waterPath.getPointAtLength(Math.min(flowLen, pathLen));
			tipX = tip.x;
			tipY = tip.y;
		}
		const nodes = Array.from(board.querySelectorAll<HTMLElement>('.step-node'));
		reached = nodes.filter((node) => node.getBoundingClientRect().top < window.innerHeight * 0.78).length;
	}

	onMount(() => {
		let frame = 0;
		let needsSync = true;
		let measure = false;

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

		schedule(true);
		const observer = new ResizeObserver(() => schedule(true));
		if (board) observer.observe(board);
		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onResize);
		document.fonts?.ready.then(() => schedule(true));

		return () => {
			cancelAnimationFrame(frame);
			observer.disconnect();
			window.removeEventListener('scroll', onScroll);
			window.removeEventListener('resize', onResize);
		};
	});
</script>

{#snippet step(item: TimelineItem, index: number)}
	{@const tags = item.stack?.split(',').map((tag) => tag.trim()) ?? []}
	<article
		class="snake-step"
		class:is-edu={item.kind === 'Education'}
		class:is-reached={reached > index}
	>
		<div class="step-rail">
			<span class="step-node">{index + 1}</span>
		</div>
		<div class="step-eyebrow">
			<span class="step-kind">{item.kind}</span>
			<span class="step-years">{item.years}</span>
		</div>
		<div class="step-head">
			<div class="step-heading">
				<h3>{item.title}</h3>
				<p class="step-meta">{item.meta}</p>
			</div>
			{#if item.proofs[0]?.src}
				<img class="step-seal" src={item.proofs[0].src} alt={item.proofs[0].alt} />
			{/if}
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
				{#each tags as tag}
					<li class="step-tag">{tag}</li>
				{/each}
			</ul>
		{/if}
	</article>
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
					y2={boardHeight}
				>
					<stop offset="0" style="stop-color: var(--edu-grad-1)" />
					<stop offset="0.5" style="stop-color: var(--edu-grad-2)" />
					<stop offset="1" style="stop-color: var(--edu-grad-3)" />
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
			<path class="river-track" d={curvePath}></path>
			<g mask="url(#edu-line-mask)">
				<path class="river-glow" d={curvePath}></path>
				<path bind:this={waterPath} class="river-fill" d={curvePath}></path>
				<path class="river-shine" d={curvePath}></path>
			</g>
			{#if showTip}
				<g class="river-tip" transform={`translate(${tipX.toFixed(1)} ${tipY.toFixed(1)})`}>
					<circle class="tip-ring" r="7" />
					<circle class="tip-dot" r="4" />
				</g>
			{/if}
		</svg>

		{#each items as item, index}
			<div class="snake-row" class:is-reverse={index % 2 === 1}>
				{@render step(item, index)}
			</div>
		{/each}
	</div>
</section>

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

	.river-track,
	.river-glow,
	.river-fill,
	.river-shine {
		fill: none;
		stroke-linecap: round;
		stroke-linejoin: round;
	}

	.river-track {
		stroke: rgb(226 232 240);
		stroke-width: 2.5;
	}

	.river-glow {
		stroke: var(--edu-grad-2);
		stroke-width: 12;
		opacity: 0.24;
		filter: blur(4px);
		animation: line-glow 3.6s ease-in-out infinite;
	}

	@keyframes line-glow {
		0%,
		100% {
			opacity: 0.2;
		}
		50% {
			opacity: 0.42;
		}
	}

	.river-fill {
		stroke: url(#edu-line-grad);
		stroke-width: 3;
	}

	.river-shine {
		stroke: #ffffff;
		stroke-width: 2.2;
		stroke-dasharray: 18 160;
		opacity: 0.85;
		animation: line-shine 2.6s linear infinite;
	}

	@keyframes line-shine {
		to {
			stroke-dashoffset: -178;
		}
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
		grid-template-columns: minmax(0, 1fr);
		align-items: start;
	}

	.snake-row.is-reverse .snake-step {
		justify-self: end;
	}

	.snake-step {
		position: relative;
		width: 100%;
		max-width: 30rem;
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
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.72rem;
		font-weight: 700;
		color: rgb(12 74 110);
		box-shadow: 0 0 0 1px rgb(3 105 161 / 0.35);
		transition:
			background 250ms ease,
			border-color 250ms ease,
			color 250ms ease;
	}

	.snake-step.is-reached .step-node {
		border-color: rgb(15 23 42);
		background: rgb(15 23 42);
		color: #ffffff;
		animation: node-pulse 2.4s ease-out infinite;
	}

	@keyframes node-pulse {
		0% {
			box-shadow: 0 0 0 0 rgb(56 189 248 / 0.45);
		}
		100% {
			box-shadow: 0 0 0 12px rgb(56 189 248 / 0);
		}
	}

	.step-eyebrow {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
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

	.step-head {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 0.9rem;
	}

	.step-heading {
		min-width: 0;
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

	.step-seal {
		width: 2.6rem;
		height: 2.6rem;
		flex-shrink: 0;
		object-fit: contain;
		opacity: 0.9;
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

	:global(.dark) .snake {
		--edu-grad-1: #38bdf8;
		--edu-grad-2: #22d3ee;
		--edu-grad-3: #a5b4fc;
	}

	:global(.dark) .river-track {
		stroke: rgb(255 255 255 / 0.14);
	}

	:global(.dark) .tip-dot {
		stroke: #111111;
	}

	:global(.dark) .step-node {
		border-color: rgb(255 255 255 / 0.85);
		box-shadow: 0 0 0 1px rgb(7 89 133 / 0.8);
	}

	:global(.dark) .snake-step.is-reached .step-node {
		border-color: #ffffff;
		background: #ffffff;
		color: #0f172a;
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

	@media (prefers-reduced-motion: reduce) {
		.step-node {
			transition: none;
		}

		.snake-step.is-reached .step-node,
		.tip-ring,
		.river-glow,
		.river-shine {
			animation: none;
		}

		.river-shine {
			opacity: 0;
		}
	}

	@media (max-width: 767px) {
		.snake {
			gap: 2.5rem;
			padding: 0.5rem 0 1.5rem 1.25rem;
		}

		.snake-row.is-reverse .snake-step {
			justify-self: start;
		}

		.snake-step {
			max-width: none;
			padding-left: 2.25rem;
		}

		.step-rail {
			margin: 0 0 0.9rem -2.25rem;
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

		.step-seal {
			width: 2.3rem;
			height: 2.3rem;
		}

		.step-tags {
			margin-top: 0.75rem;
			gap: 0.35rem;
		}
	}
</style>
