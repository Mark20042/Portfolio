<script lang="ts">
	import azoreworldImg from '$lib/images/games/azoreworld.png';
	import luminarylogicImg from '$lib/images/games/luminarylogic.png';
	import cosmicmatchImg from '$lib/images/games/cosmicmatch.png';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';

	const games = [
		{
			id: 1,
			title: 'Azore World',
			url: 'https://azore-world.vercel.app',
			description: 'Dive into a fantastic web-based adventure and explore the Azore World.',
			tag1: 'TOP RATED',
			tag2: 'FANTASY RPG',
			image: azoreworldImg
		},
		{
			id: 2,
			title: 'Luminary Logic',
			url: 'https://luminary-logic.vercel.app',
			description: 'Challenge your mind with this brilliant puzzle and logic game.',
			tag1: 'BRAIN TEASER',
			tag2: 'PUZZLE',
			image: luminarylogicImg
		},
		{
			id: 3,
			title: 'Cosmic Match Pearl',
			url: 'https://cosmic-match-pearl.vercel.app',
			description: 'Match pearls in this exciting cosmic adventure across the galaxy.',
			tag1: 'CASUAL FUN',
			tag2: 'MATCHING PUZZLE',
			image: cosmicmatchImg
		}
	];

	let innerWidth = $state(1024);
	let isMobile = $derived(innerWidth < 1024);
	let active = $state(0);
	let stageEl = $state<HTMLElement | null>(null);
	let dragStartX: number | null = null;

	function stepProject(dir: number) {
		active = (active + dir + games.length) % games.length;
	}

	function setActive(index: number) {
		if (isMobile) return;
		active = index;
	}

	const getStyles = (index: number) => {
		const offset = (index - active + games.length) % games.length;
		if (offset === 0) {
			return '--x: 0%; --z: 38px; --ry: 0deg; --s: 1; --op: 1; --zl: 30;';
		}
		if (offset === 1) {
			return '--x: 60%; --z: -150px; --ry: -34deg; --s: 0.85; --op: 0.8; --zl: 20;';
		}
		return '--x: -60%; --z: -150px; --ry: 34deg; --s: 0.85; --op: 0.8; --zl: 10;';
	};

	const reducedMotion = () =>
		typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	function handleTilt(event: PointerEvent) {
		if (isMobile || reducedMotion() || event.pointerType !== 'mouse' || !stageEl) return;
		const rect = stageEl.getBoundingClientRect();
		const px = (event.clientX - rect.left) / rect.width - 0.5;
		const py = (event.clientY - rect.top) / rect.height - 0.5;
		stageEl.style.setProperty('--ty', `${(px * 10).toFixed(2)}deg`);
		stageEl.style.setProperty('--tx', `${(-4 - py * 6).toFixed(2)}deg`);
	}

	function resetTilt() {
		if (!stageEl) return;
		stageEl.style.setProperty('--ty', '0deg');
		stageEl.style.setProperty('--tx', '-4deg');
	}

	function onPointerDown(event: PointerEvent) {
		if (isMobile || event.pointerType !== 'mouse') return;
		dragStartX = event.clientX;
	}

	function onPointerUp(event: PointerEvent) {
		if (dragStartX === null || event.pointerType !== 'mouse') return;
		const dx = event.clientX - dragStartX;
		dragStartX = null;
		if (dx <= -45) stepProject(1);
		else if (dx >= 45) stepProject(-1);
	}
</script>

<svelte:window bind:innerWidth />

<div class="scroll-mt-10" id="games">
	<StaggerReveal delay={40} stagger={90} duration={650}>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			04 — Games
		</p>
	</StaggerReveal>
	<div class="mt-7 mb-12 grid gap-7 sm:mb-16 md:grid-cols-2 md:gap-12">
		<StaggerReveal delay={90} stagger={90} duration={700}>
			<h2
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				Play my<br />games.
			</h2>
		</StaggerReveal>
		<StaggerReveal delay={150} stagger={90} duration={700}>
			<p class="max-w-md text-base leading-7 text-slate-600 dark:text-slate-400">
				Explore the web games I’ve built. Pick a game below and jump in to play.
			</p>
		</StaggerReveal>
	</div>

	<div
		class="game-stage"
		role="group"
		aria-roledescription="carousel"
		aria-label="Featured games"
		bind:this={stageEl}
		onpointermove={handleTilt}
		onpointerleave={resetTilt}
		onpointerdown={onPointerDown}
		onpointerup={onPointerUp}
		onpointercancel={() => (dragStartX = null)}
	>
		<span class="game-floor" aria-hidden="true"></span>
		<div class="game-ring">
			{#each games as game, i (game.id)}
				<div class="game-slot" class:is-active={i === active} style={getStyles(i)}>
					<div
						class="game-card rounded-2xl border border-slate-200 bg-white p-3 dark:border-[#222] dark:bg-[#111]"
					>
						<div class="game-cover lift">
							<img
								src={game.image}
								alt={`${game.title} cover`}
								width="360"
								height="300"
								loading="lazy"
								decoding="async"
								draggable="false"
							/>
							<span
								class="absolute top-2.5 left-2.5 flex items-center gap-1.5 rounded-full bg-slate-900/85 px-2.5 py-1 text-[10px] font-bold tracking-wide text-white backdrop-blur-sm dark:bg-white/90 dark:text-slate-900"
							>
								<svg
									class="h-2.5 w-2.5"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="3"
									stroke-linecap="round"
									stroke-linejoin="round"
									aria-hidden="true"
									><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"
									></polyline><line x1="21" y1="3" x2="14" y2="10"></line><line
										x1="3"
										y1="21"
										x2="10"
										y2="14"
									></line></svg
								>
								{game.tag1}
							</span>
						</div>

						<div class="px-1.5 pt-4 pb-2">
							<h3 class="lift-title text-lg leading-tight font-bold text-slate-900 dark:text-white">
								{game.title}
							</h3>
							<p class="mt-1.5 text-sm leading-relaxed text-slate-600 dark:text-slate-400">
								{game.description}
							</p>
							<div class="mt-4 flex items-center justify-between gap-3">
								<span
									class="font-mono text-[10px] font-semibold tracking-[0.1em] text-slate-500 uppercase dark:text-slate-400"
								>
									{game.tag2}
								</span>
								<a
									href={game.url}
									target="_blank"
									rel="noopener noreferrer"
									class="group lift-play flex shrink-0 items-center gap-2 rounded-full border border-slate-200 py-1 pr-1 pl-4 text-sm font-bold text-slate-800 transition-colors hover:border-slate-300 dark:border-[#333] dark:text-slate-200 dark:hover:border-[#444]"
								>
									Play
									<span
										class="flex h-7 w-7 items-center justify-center rounded-full bg-slate-100 transition-all duration-300 group-hover:bg-sky-500 group-hover:text-white dark:bg-[#222] dark:group-hover:bg-sky-500"
									>
										<svg
											class="h-3 w-3 translate-x-[1px]"
											viewBox="0 0 24 24"
											fill="currentColor"
											stroke="currentColor"
											stroke-width="1"
											stroke-linecap="round"
											stroke-linejoin="round"
											aria-hidden="true"
											><polygon points="5 3 19 12 5 21 5 3"></polygon></svg
										>
									</span>
								</a>
							</div>
						</div>
					</div>
					{#if !isMobile && i !== active}
						<button
							type="button"
							class="game-pick"
							aria-label={`Show ${game.title}`}
							onclick={() => setActive(i)}
						></button>
					{/if}
				</div>
			{/each}
		</div>
	</div>

	<div class="game-controls">
		<button
			type="button"
			class="game-btn border border-slate-200 bg-white text-slate-900 dark:border-[#333] dark:bg-[#111] dark:text-white"
			aria-label="Previous game"
			onclick={() => stepProject(-1)}
		>
			<svg
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"><path d="M19 12H5"></path><path d="m11 18-6-6 6-6"></path></svg
			>
		</button>
		<button
			type="button"
			class="game-btn border border-slate-200 bg-white text-slate-900 dark:border-[#333] dark:bg-[#111] dark:text-white"
			aria-label="Next game"
			onclick={() => stepProject(1)}
		>
			<svg
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"><path d="M5 12h14"></path><path d="m13 6 6 6-6 6"></path></svg
			>
		</button>
	</div>
</div>

<style>
	.game-stage {
		--tx: -4deg;
		--ty: 0deg;
		position: relative;
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		gap: 1.5rem;
	}

	.game-ring {
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		gap: 1.5rem;
	}

	.game-slot {
		min-width: 0;
	}

	.game-floor {
		display: none;
	}

	.game-card {
		position: relative;
		min-width: 0;
	}

	.game-cover {
		position: relative;
		aspect-ratio: 4 / 3;
		overflow: hidden;
		border-radius: 0.6rem;
		background-color: rgb(241 245 249);
	}

	.game-cover img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	:global(.dark) .game-cover {
		background-color: #1a1a1a;
	}

	.game-controls {
		display: none;
	}

	@media (min-width: 640px) {
		.game-stage,
		.game-ring {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 1024px) {
		.game-stage {
			display: block;
			height: 31rem;
			perspective: 1600px;
			perspective-origin: 50% 45%;
			user-select: none;
			touch-action: pan-y;
		}

		.game-floor {
			display: block;
			position: absolute;
			bottom: 2.2rem;
			left: 50%;
			width: 66%;
			height: 3.6rem;
			transform: translateX(-50%);
			border-radius: 999px;
			background: radial-gradient(ellipse at center, rgb(56 189 248 / 0.3), transparent 70%);
			filter: blur(24px);
			pointer-events: none;
		}

		:global(.dark) .game-floor {
			background: radial-gradient(ellipse at center, rgb(56 189 248 / 0.22), transparent 70%);
		}

		:global(html.hacker-mode) .game-floor {
			background: radial-gradient(ellipse at center, rgb(34 197 94 / 0.32), transparent 70%);
		}

		.game-ring {
			position: absolute;
			inset: 0;
			display: block;
			transform-style: preserve-3d;
			transform: rotateX(var(--tx)) rotateY(var(--ty));
			transition: transform 260ms ease-out;
		}

		.game-slot {
			position: absolute;
			top: 50%;
			left: 50%;
			width: clamp(16.5rem, 24vw, 19.5rem);
			transform-style: preserve-3d;
			transform: translate(-50%, -50%) translateX(var(--x)) translateZ(var(--z))
				rotateY(var(--ry)) scale(var(--s));
			opacity: var(--op);
			z-index: var(--zl);
			transition:
				transform 650ms cubic-bezier(0.22, 1, 0.36, 1),
				opacity 500ms ease;
			will-change: transform;
		}

		.game-pick {
			position: absolute;
			inset: 0;
			z-index: 2;
			padding: 0;
			border: 0;
			border-radius: 1.2rem;
			background: transparent;
			cursor: pointer;
		}

		.game-pick:focus-visible {
			outline: 2px solid rgb(14 165 233);
			outline-offset: 6px;
		}

		.game-card {
			transform-style: preserve-3d;
			box-shadow: 0 34px 60px -18px rgb(15 23 42 / 0.42);
		}

		:global(.dark) .game-card {
			box-shadow: 0 34px 60px -18px rgb(0 0 0 / 0.7);
		}

		.game-slot:not(.is-active) .game-card {
			filter: brightness(0.72);
		}

		.game-slot.is-active .game-card {
			box-shadow:
				0 40px 70px -16px rgb(15 23 42 / 0.5),
				0 0 0 1px rgb(56 189 248 / 0.14);
			transition:
				box-shadow 500ms ease,
				filter 500ms ease;
		}

		:global(.dark) .game-slot.is-active .game-card {
			box-shadow:
				0 40px 70px -16px rgb(0 0 0 / 0.75),
				0 0 0 1px rgb(56 189 248 / 0.18);
		}

		:global(html.hacker-mode) .game-slot.is-active .game-card {
			box-shadow:
				0 40px 70px -16px rgb(0 0 0 / 0.75),
				0 0 0 1px rgb(34 197 94 / 0.35);
		}

		.game-slot:not(.is-active) .game-card {
			transition:
				box-shadow 500ms ease,
				filter 500ms ease;
		}

		.game-cover {
			transform: translateZ(34px);
		}

		.lift-title {
			display: block;
			transform: translateZ(22px);
		}

		.lift-play {
			transform: translateZ(30px);
		}

		.game-controls {
			display: flex;
			align-items: center;
			justify-content: center;
			gap: 0.75rem;
			margin-top: 0.4rem;
		}

		.game-btn {
			display: grid;
			place-items: center;
			width: 2.5rem;
			height: 2.5rem;
			padding: 0;
			border-radius: 999px;
			cursor: pointer;
			transition:
				border-color 200ms ease,
				color 200ms ease,
				background-color 200ms ease;
		}

		.game-btn svg {
			width: 1rem;
			height: 1rem;
		}

		.game-btn:hover {
			border-color: rgb(14 165 233) !important;
			color: rgb(14 165 233) !important;
		}

		:global(.dark) .game-btn:hover {
			border-color: #38bdf8 !important;
			color: #38bdf8 !important;
		}

		:global(html.hacker-mode) .game-btn:hover {
			border-color: #4ade80 !important;
			color: #4ade80 !important;
		}
	}

	@media (max-width: 1023px) {
		.game-slot {
			transform: none !important;
			opacity: 1 !important;
			z-index: auto !important;
			cursor: default !important;
		}

		.game-slot .game-card {
			filter: none !important;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.game-slot,
		.game-ring,
		.game-card,
		.game-btn {
			transition: none !important;
		}

		.game-ring {
			transform: none !important;
		}
	}
</style>
