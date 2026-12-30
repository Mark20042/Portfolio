<script lang="ts">
	import { achievementGroups, type AchievementItem } from '$lib/data/achievements';
	import Reveal from '$lib/components/Reveal.svelte';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';
	import { portal } from '$lib/actions/portal';

	// Flatten all items and grab the ones explicitly marked as featured
	const allAchievements = achievementGroups.flatMap((group) => group.items);
	const explicitlyFeatured = allAchievements.filter((cert) => cert.featured);

	// Fallback to custom selection if no explicit flags are set
	const featuredAchievements =
		explicitlyFeatured.length > 0
			? explicitlyFeatured
			: [
					...achievementGroups[0].items.slice(0, 3), // Software Development
					...achievementGroups[1].items.slice(0, 1), // Networking & Cybersecurity
					...achievementGroups[2].items.slice(0, 2) // Scholastic & Extracurricular
				];

	let selectedCert = $state<AchievementItem | null>(null);
	let railEl = $state<HTMLDivElement | null>(null);

	function scrollRail(dir: number) {
		if (!railEl) return;
		const slide = railEl.querySelector('.cert-slide') as HTMLElement | null;
		const amount = slide ? slide.getBoundingClientRect().width + 20 : railEl.clientWidth * 0.8;
		railEl.scrollBy({ left: dir * amount, behavior: reducedMotion() ? 'auto' : 'smooth' });
	}

	const reducedMotion = () =>
		typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	function tilt(event: PointerEvent) {
		if (event.pointerType === 'touch' || reducedMotion()) return;
		const el = event.currentTarget as HTMLElement;
		const rect = el.getBoundingClientRect();
		const px = (event.clientX - rect.left) / rect.width - 0.5;
		const py = (event.clientY - rect.top) / rect.height - 0.5;
		el.style.setProperty('--ry', `${(px * 14).toFixed(2)}deg`);
		el.style.setProperty('--rx', `${(-py * 11).toFixed(2)}deg`);
	}

	function resetTilt(event: PointerEvent) {
		const el = event.currentTarget as HTMLElement;
		el.style.setProperty('--ry', '0deg');
		el.style.setProperty('--rx', '0deg');
	}

	$effect(() => {
		if (selectedCert) {
			document.body.style.overflow = 'hidden';
		} else {
			document.body.style.overflow = 'auto';
		}
	});
</script>

<div class="scroll-mt-10" id="achievements">
	<StaggerReveal delay={40} stagger={90} duration={650}>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			05 — Achievements
		</p>
	</StaggerReveal>
	<div class="mt-7 mb-12 grid gap-7 sm:mb-16 md:grid-cols-2 md:gap-12">
		<StaggerReveal delay={90} stagger={90} duration={700}>
			<h2
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				Always<br />learning.
			</h2>
		</StaggerReveal>
		<StaggerReveal
			delay={150}
			stagger={90}
			duration={700}
			className="flex flex-col items-start gap-4"
		>
			<p class="max-w-md text-base leading-7 text-slate-600 dark:text-slate-400">
				Certifications and milestones that reflect the skills I keep building.
			</p>
			<div class="flex flex-wrap items-center gap-x-5 gap-y-3">
				<a
					href="/certificates"
					class="font-semibold text-sky-600 underline-offset-4 hover:underline focus-visible:underline dark:text-sky-400"
				>
					View all certificates
				</a>
				<div class="flex items-center gap-2">
					<button
						type="button"
						class="rail-btn border border-slate-200 bg-white text-slate-900 dark:border-[#333] dark:bg-[#111] dark:text-white"
						aria-label="Scroll certificates left"
						onclick={() => scrollRail(-1)}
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
						class="rail-btn border border-slate-200 bg-white text-slate-900 dark:border-[#333] dark:bg-[#111] dark:text-white"
						aria-label="Scroll certificates right"
						onclick={() => scrollRail(1)}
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
		</StaggerReveal>
	</div>

	<div class="cert-rail mb-12" bind:this={railEl}>
		{#each featuredAchievements as cert, idx}
			<div class="cert-slide">
				<Reveal delay={80 + (idx % 4) * 70} distance={20}>
					<div class="cert-stage">
					<button
						type="button"
						class="cert-card group"
						onclick={() => (selectedCert = cert)}
						onpointermove={tilt}
						onpointerleave={resetTilt}
						onpointercancel={resetTilt}
						aria-label={`View certificate: ${cert.title}`}
					>
						<span class="cert-inner">
							<img
								src={cert.image}
								alt={cert.title}
								width="800"
								height="600"
								loading="lazy"
								decoding="async"
								draggable="false"
								class="cert-img rounded-2xl border border-slate-200 bg-white object-cover dark:border-[#222] dark:bg-[#111]"
							/>
							<span
								class="cert-panel rounded-2xl bg-linear-to-t from-slate-900/95 via-slate-900/55 to-transparent"
							>
								<span
									class="mb-2 block text-xs font-bold tracking-wider text-sky-400 uppercase drop-shadow-md sm:text-sm"
								>
									{cert.issuer}
								</span>
								<span
									class="mb-2 block text-lg leading-tight font-bold text-white drop-shadow-lg sm:text-xl"
								>
									{cert.title}
								</span>
								<span class="mt-auto flex items-center gap-2 text-xs font-medium text-white/80">
									View Certificate
									<svg
										class="h-3 w-3 transition-transform duration-300 group-hover:translate-x-1"
										viewBox="0 0 24 24"
										fill="none"
										stroke="currentColor"
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
										aria-hidden="true"
										><line x1="5" y1="12" x2="19" y2="12"></line><polyline
											points="12 5 19 12 12 19"
										></polyline></svg
									>
								</span>
							</span>
						</span>
						</button>
					</div>
				</Reveal>
			</div>
		{/each}
	</div>
</div>

<!-- Modal for Certificate Image -->
{#if selectedCert}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		use:portal
		class="fixed inset-0 z-[200] flex items-center justify-center bg-black/80 p-4 backdrop-blur-md sm:p-8"
		style="position: fixed; top: 0; left: 0; right: 0; bottom: 0; width: 100vw; height: 100dvh;"
		onclick={() => (selectedCert = null)}
	>
		<div
			class="animate-in fade-in zoom-in-95 relative flex w-full max-w-5xl flex-col items-center duration-300"
			onclick={(e) => e.stopPropagation()}
		>
			<!-- Close button -->
			<button
				onclick={() => (selectedCert = null)}
				class="absolute -top-12 right-0 rounded-full bg-white/10 p-2 text-white backdrop-blur-md transition-all hover:scale-110 hover:bg-white/20"
				aria-label="Close modal"
			>
				<svg
					class="h-6 w-6"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"
					></line></svg
				>
			</button>

			<img
				src={selectedCert.image}
				alt={selectedCert.title}
				width="800"
				height="600"
				loading="lazy"
				decoding="async"
				class="h-auto max-h-[85vh] w-full rounded-lg object-contain shadow-2xl"
			/>

			<div class="mt-6 text-center">
				<h3 class="mb-2 text-2xl font-bold text-white">{selectedCert.title}</h3>
				<p class="font-medium text-white/70">{selectedCert.issuer} • {selectedCert.date}</p>
			</div>
		</div>
	</div>
{/if}

<style>
	.cert-rail {
		display: flex;
		gap: 1.25rem;
		overflow-x: auto;
		scroll-snap-type: x mandatory;
		padding: 0.5rem 0.25rem 1.25rem;
		scrollbar-width: none;
		-ms-overflow-style: none;
	}

	.cert-rail::-webkit-scrollbar {
		display: none;
	}

	.cert-slide {
		flex: 0 0 auto;
		width: clamp(15rem, 72vw, 20rem);
		scroll-snap-align: start;
	}

	.rail-btn {
		display: grid;
		place-items: center;
		width: 2.25rem;
		height: 2.25rem;
		padding: 0;
		border-radius: 999px;
		cursor: pointer;
		transition:
			border-color 200ms ease,
			color 200ms ease;
	}

	.rail-btn svg {
		width: 0.95rem;
		height: 0.95rem;
	}

	.rail-btn:hover {
		border-color: rgb(14 165 233) !important;
		color: rgb(14 165 233) !important;
	}

	:global(.dark) .rail-btn:hover {
		border-color: #38bdf8 !important;
		color: #38bdf8 !important;
	}

	:global(html.hacker-mode) .rail-btn:hover {
		border-color: #4ade80 !important;
		color: #4ade80 !important;
	}

	.cert-stage {
		perspective: 1300px;
		perspective-origin: 50% 45%;
	}

	.cert-card {
		--rx: 0deg;
		--ry: 0deg;
		display: block;
		width: 100%;
		padding: 0;
		border: 0;
		background: transparent;
		cursor: zoom-in;
		text-align: left;
	}

	.cert-card:focus-visible {
		outline: 2px solid rgb(14 165 233);
		outline-offset: 8px;
		border-radius: 1.2rem;
	}

	.cert-inner {
		position: relative;
		display: block;
		transform-style: preserve-3d;
		transform: rotateX(var(--rx)) rotateY(var(--ry));
		transition: transform 260ms ease-out;
	}

	.cert-img {
		display: block;
		width: 100%;
		aspect-ratio: 4 / 3;
		height: auto;
		box-shadow: 0 18px 40px -18px rgb(15 23 42 / 0.32);
		transition:
			transform 700ms cubic-bezier(0.22, 1, 0.36, 1),
			box-shadow 400ms ease;
	}

	.cert-card:hover .cert-img,
	.cert-card:focus-visible .cert-img {
		transform: scale(1.04);
		box-shadow:
			0 20px 44px -18px rgb(15 23 42 / 0.4),
			0 0 0 1px rgb(56 189 248 / 0.22);
	}

	:global(.dark) .cert-img {
		box-shadow: 0 18px 40px -18px rgb(0 0 0 / 0.7);
	}

	:global(.dark) .cert-card:hover .cert-img,
	:global(.dark) .cert-card:focus-visible .cert-img {
		box-shadow:
			0 22px 46px -18px rgb(0 0 0 / 0.8),
			0 0 0 1px rgb(56 189 248 / 0.28);
	}

	:global(html.hacker-mode) .cert-card:hover .cert-img,
	:global(html.hacker-mode) .cert-card:focus-visible .cert-img {
		box-shadow:
			0 22px 46px -18px rgb(0 0 0 / 0.8),
			0 0 0 1px rgb(34 197 94 / 0.4);
	}

	.cert-panel {
		position: absolute;
		inset: 0;
		display: flex;
		flex-direction: column;
		justify-content: flex-end;
		padding: 1.5rem;
		opacity: 0;
		pointer-events: none;
		transform: translateZ(0) translateY(14px);
		transition:
			opacity 300ms ease,
			transform 420ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.cert-card:hover .cert-panel,
	.cert-card:focus-visible .cert-panel {
		opacity: 1;
		transform: translateZ(34px) translateY(0);
	}

	@media (prefers-reduced-motion: reduce) {
		.cert-inner,
		.cert-img,
		.cert-panel {
			transition: none !important;
		}

		.cert-inner {
			transform: none !important;
		}
	}
</style>
