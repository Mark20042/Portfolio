<script lang="ts">
	import { onMount } from 'svelte';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';

	const overview = [
		{
			area: 'Frontend',
			title: 'Interfaces',
			description:
				'React, TypeScript, JavaScript, Next.js, SvelteKit, React Native, Vue.js, Tailwind CSS, and responsive interfaces.'
		},
		{
			area: 'Backend',
			title: 'Systems',
			description:
				'Laravel, Express, Spring Boot, .NET, Node.js, FastAPI, MySQL, Supabase, PostgreSQL, and maintainable applications.'
		},
		{
			area: 'Delivery',
			title: 'Products',
			description: 'Full-stack workflows, Google Cloud, Git, and software built for real people.'
		},
		{
			area: 'AI & ML',
			title: 'Intelligence',
			description:
				'Machine learning, natural language processing, computer vision, Claude, Gemini, Google AI Studio, TensorFlow and practical AI tools.'
		}
	];

	const palettes = [
		{
			top: ['#7dd3fc', '#c4b5fd'],
			left: ['#0ea5e9', '#6366f1'],
			right: ['#075985', '#4338ca'],
			glow: '56 189 248',
			line: ['#0284c7', '#6366f1']
		},
		{
			top: ['#86efac', '#6ee7b7'],
			left: ['#10b981', '#0d9488'],
			right: ['#065f46', '#115e59'],
			glow: '52 211 153',
			line: ['#059669', '#0d9488']
		},
		{
			top: ['#fdba74', '#fcd34d'],
			left: ['#f59e0b', '#f97316'],
			right: ['#b45309', '#9a3412'],
			glow: '251 191 36',
			line: ['#d97706', '#ea580c']
		},
		{
			top: ['#fda4af', '#fecdd3'],
			left: ['#f43f5e', '#e11d48'],
			right: ['#9f1239', '#881337'],
			glow: '244 63 94',
			line: ['#e11d48', '#be123c']
		}
	];

	function paletteVars(i: number) {
		const p = palettes[i % palettes.length];
		return `--cube-top-1:${p.top[0]}; --cube-top-2:${p.top[1]}; --cube-left-1:${p.left[0]}; --cube-left-2:${p.left[1]}; --cube-right-1:${p.right[0]}; --cube-right-2:${p.right[1]}; --cube-glow:${p.glow}; --line-a:${p.line[0]}; --line-b:${p.line[1]};`;
	}

	type V3 = [number, number, number];

	const FIT = 0.866;

	function makeFaces(size: number, ox: number, oy: number, z0: number, z1: number) {
		const point = (u: number, v: number, z: number) =>
			[ox + (u - v) * FIT * size, oy + (u + v) * 0.5 * size - z * size]
				.map((n) => n.toFixed(1))
				.join(',');
		const poly = (points: V3[]) => points.map(([u, v, z]) => point(u, v, z)).join(' ');
		return {
			top: poly([
				[0, 0, z1],
				[1, 0, z1],
				[1, 1, z1],
				[0, 1, z1]
			]),
			right: poly([
				[1, 0, z0],
				[1, 1, z0],
				[1, 1, z1],
				[1, 0, z1]
			]),
			left: poly([
				[0, 1, z0],
				[1, 1, z0],
				[1, 1, z1],
				[0, 1, z1]
			])
		};
	}

	const S = 64;
	const OX = 70;
	const OY = 180;

	const steps = [1, 2, 3, 4].map((height, i) =>
		makeFaces(S, OX + i * FIT * S, OY + i * 0.5 * S, 0, height)
	);

	const miniCube = makeFaces(18, 18, 22, 0, 1);

	let fills = $state<number[]>(overview.map(() => 0));
	let pinEl = $state<HTMLDivElement | null>(null);
	let activeIndex = $derived.by(() => {
		let idx = 0;
		for (let i = 0; i < fills.length; i++) {
			if (fills[i] > 0.001) idx = i;
		}
		return idx;
	});

	let tiltX = $state(0);
	let tiltY = $state(0);

	function handleTilt(event: PointerEvent) {
		const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
		const px = (event.clientX - rect.left) / rect.width - 0.5;
		const py = (event.clientY - rect.top) / rect.height - 0.5;
		tiltY = px * 14;
		tiltX = -py * 12;
	}

	function resetTilt() {
		tiltX = 0;
		tiltY = 0;
	}

	onMount(() => {
		const motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
		let reducedMotion = motionQuery.matches;
		let frame = 0;
		let anim = 0;
		let target = overview.map(() => 0);

		const applyFills = (next: number[]) => {
			let changed = next.length !== fills.length;
			if (!changed) {
				for (let i = 0; i < next.length; i++) {
					if (Math.abs(next[i] - fills[i]) > 0.001) {
						changed = true;
						break;
					}
				}
			}
			if (changed) fills = next;
		};

		const tick = () => {
			anim = 0;
			let done = true;
			const next = fills.map((value, i) => {
				const diff = target[i] - value;
				if (Math.abs(diff) <= 0.0015) return target[i];
				done = false;
				return value + diff * 0.07;
			});
			applyFills(next);
			if (!done) anim = requestAnimationFrame(tick);
		};

		const queueAnim = () => {
			if (!anim) anim = requestAnimationFrame(tick);
		};

		const measure = () => {
			if (reducedMotion) {
				target = overview.map(() => 1);
				fills = overview.map(() => 1);
				return;
			}

			if (!pinEl) return;
			const total = pinEl.offsetHeight - window.innerHeight;
			const top = pinEl.getBoundingClientRect().top;
			const scrolled = Math.min(Math.max(-top, 0), Math.max(total, 0));
			const progress = total > 0 ? scrolled / total : 1;
			target = overview.map((_, i) => Math.min(1, Math.max(0, (progress - i * 0.24) / 0.28)));
			queueAnim();
		};

		const onScroll = () => {
			if (frame) return;
			frame = requestAnimationFrame(() => {
				frame = 0;
				measure();
			});
		};

		const onMotion = () => {
			reducedMotion = motionQuery.matches;
			if (reducedMotion) {
				cancelAnimationFrame(anim);
				anim = 0;
				target = overview.map(() => 1);
				fills = overview.map(() => 1);
			} else {
				target = overview.map(() => 0);
				fills = overview.map(() => 0);
				measure();
			}
		};

		measure();
		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onScroll);
		motionQuery.addEventListener('change', onMotion);

		return () => {
			cancelAnimationFrame(frame);
			cancelAnimationFrame(anim);
			window.removeEventListener('scroll', onScroll);
			window.removeEventListener('resize', onScroll);
			motionQuery.removeEventListener('change', onMotion);
		};
	});
</script>

<section id="about" class="scroll-mt-10" aria-labelledby="about-heading">
	<StaggerReveal delay={40} stagger={90} duration={650}>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			02 — About
		</p>
	</StaggerReveal>

	<div class="mt-7">
		<StaggerReveal delay={90} stagger={90} duration={700}>
			<h2
				id="about-heading"
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				Building with<br />purpose.
			</h2>
		</StaggerReveal>
	</div>

	<div bind:this={pinEl} class="about-pin">
		<div class="about-pin-inner">
			<div class="about-stage">
		<StaggerReveal
			delay={150}
			stagger={90}
			duration={700}
			className="flex justify-center md:block"
		>
			<figure
				class="about-art"
				onpointermove={handleTilt}
				onpointerleave={resetTilt}
				onpointercancel={resetTilt}
			>
				<div
					class="art-tilt"
					style={`transform: perspective(1000px) rotateX(${tiltX.toFixed(2)}deg) rotateY(${tiltY.toFixed(2)}deg);`}
				>
					<svg
						viewBox="0 0 304 360"
						role="img"
						aria-label="3D isometric staircase of four blocks. Each block lights up as its layer scrolls into view."
					>
						<defs>
							<radialGradient id="about-cube-glow" cx="0.5" cy="0.5" r="0.5">
								<stop offset="0" class="glow-stop-a" />
								<stop offset="1" class="glow-stop-b" />
							</radialGradient>
						</defs>

						<ellipse
							class="art-glow"
							cx="160"
							cy="218"
							rx="146"
							ry="116"
							fill="url(#about-cube-glow)"
						/>
						<ellipse class="art-shadow" cx="155" cy="337" rx="122" ry="13" />

						{#each steps as step, i}
							{@const raw = fills[i]}
							{@const eased = raw * raw * (3 - 2 * raw)}
							<g
								class="cube-col"
								class:is-on={raw >= 1}
								style={`--i:${i}; --fill:${eased.toFixed(3)}; ${paletteVars(i)}`}
							>
								<defs>
									<linearGradient id={`about-top-${i}`} x1="0" y1="0" x2="1" y2="1">
										<stop offset="0" style="stop-color: var(--cube-top-1)" />
										<stop offset="1" style="stop-color: var(--cube-top-2)" />
									</linearGradient>
									<linearGradient id={`about-left-${i}`} x1="0" y1="0" x2="0" y2="1">
										<stop offset="0" style="stop-color: var(--cube-left-1)" />
										<stop offset="1" style="stop-color: var(--cube-left-2)" />
									</linearGradient>
									<linearGradient id={`about-right-${i}`} x1="0" y1="0" x2="0" y2="1">
										<stop offset="0" style="stop-color: var(--cube-right-1)" />
										<stop offset="1" style="stop-color: var(--cube-right-2)" />
									</linearGradient>
								</defs>
								<g class="cube-base">
									<polygon class="face face-off" points={step.left}></polygon>
									<polygon class="face face-off" points={step.right}></polygon>
									<polygon class="face face-off" points={step.top}></polygon>
								</g>
								<g class="cube-lit">
									<polygon
										class="face face-g-left"
										points={step.left}
										fill={`url(#about-left-${i})`}
									></polygon>
									<polygon
										class="face face-g-right"
										points={step.right}
										fill={`url(#about-right-${i})`}
									></polygon>
									<polygon
										class="face face-g-top"
										points={step.top}
										fill={`url(#about-top-${i})`}
									></polygon>
								</g>
							</g>
						{/each}
					</svg>
				</div>
				<figcaption class="art-caption">Built step by step</figcaption>
			</figure>
		</StaggerReveal>

			<div class="steps-col">
			<ol class="stack-list">
			{#each overview as item, i}
				{@const fill = fills[i]}
				{@const eased = fill * fill * (3 - 2 * fill)}
				<li
					class="stack-step"
					class:is-on={fill >= 1}
					class:is-current={i === activeIndex}
					style={`--i:${i}; --fill:${eased.toFixed(3)}; ${paletteVars(i)}`}
				>
					<span class="step-cube" aria-hidden="true">
						<svg viewBox="0 0 36 44">
							<defs>
								<linearGradient id={`mini-top-${i}`} x1="0" y1="0" x2="1" y2="1">
									<stop offset="0" style="stop-color: var(--cube-top-1)" />
									<stop offset="1" style="stop-color: var(--cube-top-2)" />
								</linearGradient>
								<linearGradient id={`mini-left-${i}`} x1="0" y1="0" x2="0" y2="1">
									<stop offset="0" style="stop-color: var(--cube-left-1)" />
									<stop offset="1" style="stop-color: var(--cube-left-2)" />
								</linearGradient>
								<linearGradient id={`mini-right-${i}`} x1="0" y1="0" x2="0" y2="1">
									<stop offset="0" style="stop-color: var(--cube-right-1)" />
									<stop offset="1" style="stop-color: var(--cube-right-2)" />
								</linearGradient>
							</defs>
							<g class="cube-base">
								<polygon class="face face-off" points={miniCube.left}></polygon>
								<polygon class="face face-off" points={miniCube.right}></polygon>
								<polygon class="face face-off" points={miniCube.top}></polygon>
							</g>
							<g class="cube-lit">
								<polygon
									class="face face-g-left"
									points={miniCube.left}
									fill={`url(#mini-left-${i})`}
								></polygon>
								<polygon
									class="face face-g-right"
									points={miniCube.right}
									fill={`url(#mini-right-${i})`}
								></polygon>
								<polygon
									class="face face-g-top"
									points={miniCube.top}
									fill={`url(#mini-top-${i})`}
								></polygon>
							</g>
						</svg>
					</span>

					<div class="step-copy">
						<p
							class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
						>
							{String(i + 1).padStart(2, '0')} / {item.area}
						</p>
						<h3
							class="mt-2.5 text-lg font-semibold tracking-tight text-slate-950 sm:text-xl dark:text-white"
						>
							{item.title}
						</h3>
						<p class="mt-2 max-w-xl text-sm leading-relaxed text-slate-600 dark:text-slate-400">
							{item.description}
						</p>
					</div>
				</li>
			{/each}
			</ol>

			<div class="desktop-link hidden md:block">
				<a href="/skills" class="stack-link">
					View all stacks
					<svg
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						aria-hidden="true"
					>
						<path d="M5 12h14" />
						<path d="m13 6 6 6-6 6" />
					</svg>
				</a>
			</div>
			</div>
			</div>
		</div>
	</div>

	<div class="mobile-link mt-6 md:hidden">
		<a href="/skills" class="stack-link">
			View all stacks
			<svg
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"
			>
				<path d="M5 12h14" />
				<path d="m13 6 6 6-6 6" />
			</svg>
		</a>
	</div>
</section>

<style>
	.about-pin {
		position: relative;
		height: 400vh;
	}

	.about-pin-inner {
		position: sticky;
		top: 0;
		display: flex;
		height: 100vh;
		align-items: center;
	}

	.about-stage {
		display: grid;
		width: 100%;
		gap: 2.25rem;
		margin-top: 0;
	}

	.about-art {
		--cube-top-1: #7dd3fc;
		--cube-top-2: #c4b5fd;
		--cube-left-1: #0ea5e9;
		--cube-left-2: #6366f1;
		--cube-right-1: #075985;
		--cube-right-2: #4338ca;
		--cube-edge: rgb(15 23 42 / 0.24);
		--cube-off: rgb(226 232 240);
		--cube-off-edge: rgb(203 213 225);
		--art-glow: rgb(56 189 248 / 0.24);
		--art-shadow: rgb(15 23 42 / 0.16);
		margin: 0 auto;
		width: 100%;
		max-width: 17rem;
		user-select: none;
	}

	.art-tilt {
		width: 100%;
		transform-style: preserve-3d;
		transition: transform 200ms ease-out;
		will-change: transform;
	}

	.about-art svg {
		display: block;
		width: 100%;
		height: auto;
		overflow: visible;
	}

	.art-glow {
		opacity: 0.95;
	}

	.art-shadow {
		fill: var(--art-shadow);
		filter: blur(6px);
	}

	.glow-stop-a {
		stop-color: var(--art-glow);
		stop-opacity: 1;
	}

	.glow-stop-b {
		stop-color: var(--art-glow);
		stop-opacity: 0;
	}

	.face {
		stroke-width: 1;
		stroke-linejoin: round;
	}

	.face-off {
		fill: var(--cube-off);
		stroke: var(--cube-off-edge);
	}

	.face-g-top,
	.face-g-left,
	.face-g-right {
		stroke: var(--cube-edge);
	}

	.cube-col {
		transform-box: fill-box;
		transform-origin: center bottom;
	}

	.cube-lit {
		opacity: var(--fill, 0);
		transform: translateY(calc((1 - var(--fill, 0)) * 24px));
		will-change: transform, opacity;
	}

	.step-cube .cube-lit {
		transform: translateY(calc((1 - var(--fill, 0)) * 9px));
	}

	.cube-col.is-on .cube-lit {
		filter: drop-shadow(0 0 10px rgb(var(--cube-glow, 56 189 248) / 0.45));
		animation: cube-flash 900ms ease-out;
	}

	@keyframes cube-flash {
		0% {
			filter: drop-shadow(0 0 0 rgb(var(--cube-glow, 56 189 248) / 0));
		}
		45% {
			filter: drop-shadow(0 0 20px rgb(var(--cube-glow, 56 189 248) / 0.75));
		}
		100% {
			filter: drop-shadow(0 0 10px rgb(var(--cube-glow, 56 189 248) / 0.45));
		}
	}

	.art-caption {
		margin-top: 0.7rem;
		text-align: center;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.62rem;
		font-weight: 500;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.steps-col {
		--step-gap: 0.65rem;
		min-width: 0;
	}

	.stack-list {
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.stack-step {
		position: relative;
		display: grid;
		grid-template-columns: auto minmax(0, 1fr);
		gap: 1rem;
		margin-left: calc(var(--i) * var(--step-gap));
		padding: 1.7rem 0 1.8rem;
		border-top: 1px solid rgb(226 232 240);
	}

	.desktop-link {
		margin-top: 1.75rem;
		margin-left: calc(3 * var(--step-gap));
	}

	.stack-link {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.7rem 1.15rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 0.5rem;
		font-size: 0.875rem;
		font-weight: 600;
		line-height: 1.25;
		color: rgb(15 23 42);
		text-decoration: none;
		transition:
			border-color 200ms ease,
			color 200ms ease,
			background 200ms ease;
	}

	.stack-link svg {
		width: 1rem;
		height: 1rem;
		transition: transform 200ms ease;
	}

	.stack-link:hover {
		border-color: #0ea5e9;
		color: #0284c7;
	}

	.stack-link:hover svg {
		transform: translateX(3px);
	}

	.stack-link:focus-visible {
		outline: 2px solid #0ea5e9;
		outline-offset: 2px;
	}

	:global(.dark) .stack-link {
		border-color: rgb(51 65 85);
		color: #ffffff;
	}

	:global(.dark) .stack-link:hover {
		border-color: #38bdf8;
		color: #38bdf8;
	}

	.stack-step::before {
		content: '';
		position: absolute;
		top: -1px;
		left: 0;
		height: 2px;
		width: calc(var(--fill, 0) * 100%);
		background: linear-gradient(90deg, var(--line-a, #0284c7), var(--line-b, #6366f1));
		transition: width 140ms linear;
	}

	.stack-step:last-child {
		border-bottom: 1px solid rgb(226 232 240);
	}

	.step-cube {
		display: block;
		width: 1.9rem;
		height: auto;
		margin-top: -0.2rem;
		flex-shrink: 0;
	}

	.step-cube svg {
		display: block;
		width: 100%;
		height: auto;
		overflow: visible;
	}

	.is-on .step-cube .cube-lit {
		filter: drop-shadow(0 4px 10px rgb(var(--cube-glow, 56 189 248) / 0.45));
	}

	.step-copy {
		opacity: calc(0.18 + 0.82 * var(--fill, 0));
		transform: translateY(calc((1 - var(--fill, 0)) * 1rem));
	}

	:global(.dark) .about-art,
	:global(.dark) .stack-list {
		--cube-top-1: #bae6fd;
		--cube-top-2: #c4b5fd;
		--cube-left-1: #22d3ee;
		--cube-left-2: #6366f1;
		--cube-right-1: #1e40af;
		--cube-right-2: #312e81;
		--cube-edge: rgb(255 255 255 / 0.2);
		--cube-off: rgb(38 38 38);
		--cube-off-edge: rgb(72 72 72);
		--art-glow: rgb(56 189 248 / 0.32);
		--art-shadow: rgb(0 0 0 / 0.5);
	}

	:global(.dark) .stack-step {
		border-color: rgb(38 38 38);
	}

	:global(.dark) .art-caption {
		color: rgb(148 163 184);
	}

	@media (min-width: 768px) {
		.about-pin {
			height: 500vh;
		}

		.about-stage {
			grid-template-columns: minmax(0, 1.08fr) minmax(0, 1fr);
			gap: 2.5rem;
			align-items: center;
		}

		.about-art {
			max-width: none;
			width: 26rem;
			margin-left: -2rem;
			margin-right: 0;
		}

		.steps-col {
			--step-gap: 2.2rem;
		}
	}

	@media (min-width: 1024px) {
		.about-art {
			width: 27rem;
			margin-left: -3rem;
		}
	}

	@media (min-width: 1280px) {
		.about-art {
			width: 32rem;
			margin-left: -4.5rem;
		}

		.steps-col {
			--step-gap: 2.6rem;
		}
	}

	@media (max-width: 767px) {
		.about-art {
			max-width: 12.5rem;
		}

		.about-stage {
			gap: 1.75rem;
		}

		.stack-step {
			display: none;
			padding: 1.4rem 0 1.5rem;
		}

		.stack-step.is-current {
			display: grid;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.about-pin {
			height: auto;
		}

		.about-pin-inner {
			position: static;
			display: block;
			height: auto;
		}

		.about-stage {
			margin-top: 2.25rem;
		}

		.stack-step {
			display: grid;
		}

		.art-tilt,
		.stack-step::before {
			transition: none;
		}

		.stack-step::before {
			width: 100%;
		}

		.cube-lit,
		.step-cube .cube-lit {
			opacity: 1;
			transform: none;
		}

		.step-copy {
			opacity: 1;
			transform: none;
		}

		.cube-col.is-on .cube-lit {
			animation: none;
		}
	}
</style>
