<script lang="ts">
	import { onMount } from 'svelte';
	import { achievementGroups, type AchievementItem } from '$lib/data/achievements';
	import Reveal from '$lib/components/Reveal.svelte';
	import { portal } from '$lib/actions/portal';

	const totalItems = achievementGroups.reduce((sum, group) => sum + group.items.length, 0);
	const pad = (n: number) => String(n).padStart(2, '0');
	const itemsPerPage = 6;

	let selectedCert = $state<AchievementItem | null>(null);
	let activeCategory = $state(achievementGroups[0].category);
	let currentPage = $state(1);

	let activeGroup = $derived(
		achievementGroups.find((g) => g.category === activeCategory) || achievementGroups[0]
	);
	let totalPages = $derived(Math.ceil(activeGroup.items.length / itemsPerPage));
	let currentItems = $derived(
		activeGroup.items.slice((currentPage - 1) * itemsPerPage, currentPage * itemsPerPage)
	);

	function setCategory(category: string) {
		activeCategory = category;
		currentPage = 1;
	}

	function setPage(page: number) {
		if (page >= 1 && page <= totalPages) currentPage = page;
	}

	$effect(() => {
		document.body.style.overflow = selectedCert ? 'hidden' : '';
	});

	onMount(() => {
		const onKey = (event: KeyboardEvent) => {
			if (event.key === 'Escape') selectedCert = null;
		};
		window.addEventListener('keydown', onKey);
		return () => window.removeEventListener('keydown', onKey);
	});
</script>

<svelte:head>
	<title>Certificates | Mark Joseph Potot</title>
	<meta
		name="description"
		content="A complete archive of my certifications and achievements across multiple disciplines."
	/>
</svelte:head>

<div class="mx-auto min-h-screen w-full max-w-screen-2xl px-4 pt-8 pb-24 sm:px-8 xl:px-12">
	<header class="mb-12">
		<a
			href="/"
			class="mb-8 inline-flex items-center gap-2 text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 dark:text-slate-400 dark:hover:text-white"
		>
			<svg
				class="h-4 w-4"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"><line x1="19" y1="12" x2="5" y2="12"></line><polyline
					points="12 19 5 12 12 5"
				></polyline></svg
			>
			Back to Home
		</a>
		<p
			class="font-mono text-[10px] font-medium tracking-[0.14em] text-slate-500 uppercase dark:text-slate-400"
		>
			05 — Achievements
		</p>
		<div class="mt-7 grid gap-7 md:grid-cols-2 md:gap-12">
			<h1
				class="font-mono text-4xl leading-[1.05] font-bold tracking-[-0.06em] text-slate-950 sm:text-5xl dark:text-white"
			>
				All<br />certificates.
			</h1>
			<div class="flex flex-col items-start gap-3">
				<p class="max-w-md text-base leading-7 text-slate-600 dark:text-slate-400">
					A complete archive of my certifications and achievements across multiple disciplines.
				</p>
				<span class="font-mono text-[10px] tracking-[0.14em] text-slate-400 uppercase dark:text-slate-500">
					{pad(totalItems)} certificates · {pad(achievementGroups.length)} fields
				</span>
			</div>
		</div>
	</header>

	<nav class="cat-tabs" aria-label="Certificate fields">
		{#each achievementGroups as group}
			<button
				type="button"
				class="cat-tab {activeCategory === group.category
					? 'is-active text-slate-950 dark:text-white'
					: 'text-slate-500 hover:text-slate-900 dark:text-slate-400 dark:hover:text-white'}"
				aria-pressed={activeCategory === group.category}
				onclick={() => setCategory(group.category)}
			>
				{group.category}
				<span class="cat-count">{pad(group.items.length)}</span>
			</button>
		{/each}
	</nav>

	<div class="mt-8 mb-8 flex flex-wrap items-baseline justify-between gap-x-6 gap-y-1">
		<h2 class="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl dark:text-white">
			{activeCategory}
		</h2>
		<p class="font-mono text-[10px] tracking-[0.14em] text-slate-400 uppercase dark:text-slate-500">
			{pad(currentItems.length)} of {pad(activeGroup.items.length)} shown
		</p>
	</div>

	<div class="cert-grid">
		{#each currentItems as cert, idx}
			<Reveal delay={60 + idx * 60} distance={18}>
				<button
					type="button"
					class="cert-item group"
					onclick={() => (selectedCert = cert)}
					aria-label={`View certificate: ${cert.title}`}
				>
					<span class="cert-shot">
						<img
							width="800"
							height="600"
							loading="lazy"
							decoding="async"
							draggable="false"
							src={cert.image}
							alt={cert.title}
						/>
					</span>
					<span class="cert-copy">
						<span class="cert-issuer">{cert.issuer}</span>
						<span class="cert-title">{cert.title}</span>
						<span class="cert-date">{cert.date}</span>
					</span>
				</button>
			</Reveal>
		{/each}
	</div>

	{#if totalPages > 1}
		<div class="pager">
			<span class="font-mono text-[10px] tracking-[0.14em] text-slate-400 uppercase dark:text-slate-500">
				Page {currentPage} of {totalPages}
			</span>
			<div class="flex items-center gap-2">
				<button
					type="button"
					class="pager-btn"
					disabled={currentPage === 1}
					onclick={() => setPage(currentPage - 1)}
				>
					Previous
				</button>
				<button
					type="button"
					class="pager-btn"
					disabled={currentPage === totalPages}
					onclick={() => setPage(currentPage + 1)}
				>
					Next
				</button>
			</div>
		</div>
	{/if}
</div>

{#if selectedCert}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		use:portal
		class="cert-modal"
		tabindex="-1"
		role="dialog"
		aria-modal="true"
		aria-label={`Certificate: ${selectedCert.title}`}
		onclick={() => (selectedCert = null)}
	>
		<div class="cert-modal-inner" onclick={(e) => e.stopPropagation()}>
			<img
				width="800"
				height="600"
				loading="lazy"
				decoding="async"
				src={selectedCert.image}
				alt={selectedCert.title}
			/>
			<div class="cert-modal-copy">
				<p class="cert-modal-title">{selectedCert.title}</p>
				<p class="cert-modal-meta">{selectedCert.issuer} · {selectedCert.date}</p>
			</div>
		</div>
		<button
			type="button"
			class="cert-modal-close"
			onclick={() => (selectedCert = null)}
			aria-label="Close certificate"
		>
			<svg
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg
			>
		</button>
	</div>
{/if}

<style>
	.cat-tabs {
		display: flex;
		gap: 1.5rem;
		overflow-x: auto;
		border-bottom: 1px solid rgb(226 232 240);
		scrollbar-width: none;
	}

	.cat-tabs::-webkit-scrollbar {
		display: none;
	}

	.cat-tab {
		display: inline-flex;
		flex: 0 0 auto;
		align-items: center;
		gap: 0.5rem;
		padding: 0.35rem 0 0.7rem;
		border: 0;
		border-bottom: 2px solid transparent;
		margin-bottom: -1px;
		background: transparent;
		font-size: 0.82rem;
		font-weight: 600;
		white-space: nowrap;
		cursor: pointer;
		transition:
			color 200ms ease,
			border-color 200ms ease;
	}

	.cat-tab.is-active {
		border-bottom-color: rgb(14 165 233);
	}

	.cat-count {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.62rem;
		font-weight: 600;
		letter-spacing: 0.08em;
		opacity: 0.6;
	}

	.cert-grid {
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		gap: 2.5rem 1.75rem;
	}

	.cert-item {
		display: block;
		width: 100%;
		padding: 0;
		border: 0;
		background: transparent;
		text-align: left;
		cursor: zoom-in;
	}

	.cert-item:focus-visible {
		outline: 2px solid rgb(14 165 233);
		outline-offset: 8px;
		border-radius: 0.75rem;
	}

	.cert-shot {
		display: block;
		overflow: hidden;
		border-radius: 0.6rem;
		aspect-ratio: 4 / 3;
	}

	.cert-shot img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
		transition: transform 600ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.cert-item:hover .cert-shot img,
	.cert-item:focus-visible .cert-shot img {
		transform: scale(1.03);
	}

	.cert-copy {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		margin-top: 0.9rem;
	}

	.cert-issuer {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: rgb(2 132 199);
	}

	.cert-title {
		font-size: 0.98rem;
		line-height: 1.35;
		font-weight: 700;
		letter-spacing: -0.01em;
		color: rgb(15 23 42);
		transition: color 200ms ease;
	}

	.cert-item:hover .cert-title,
	.cert-item:focus-visible .cert-title {
		color: rgb(2 132 199);
	}

	.cert-date {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.68rem;
		font-weight: 500;
		letter-spacing: 0.04em;
		color: rgb(100 116 139);
	}

	:global(.dark) .cat-tabs {
		border-bottom-color: #222222;
	}

	:global(.dark) .cat-tab.is-active {
		border-bottom-color: #38bdf8;
	}

	:global(.dark) .cert-issuer {
		color: #7dd3fc;
	}

	:global(.dark) .cert-title {
		color: #ffffff;
	}

	:global(.dark) .cert-item:hover .cert-title,
	:global(.dark) .cert-item:focus-visible .cert-title {
		color: #7dd3fc;
	}

	:global(.dark) .cert-date {
		color: rgb(148 163 184);
	}

	:global(html.hacker-mode) .cat-tab.is-active {
		border-bottom-color: #4ade80;
	}

	.pager {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		margin-top: 3rem;
		padding-top: 1.75rem;
		border-top: 1px solid rgb(226 232 240);
	}

	:global(.dark) .pager {
		border-top-color: #222222;
	}

	.pager-btn {
		padding: 0.45rem 0.9rem;
		border: 1px solid rgb(226 232 240);
		border-radius: 0.5rem;
		background: transparent;
		font-size: 0.82rem;
		font-weight: 600;
		color: rgb(51 65 85);
		cursor: pointer;
		transition:
			border-color 200ms ease,
			color 200ms ease,
			opacity 200ms ease;
	}

	.pager-btn:hover:not(:disabled) {
		border-color: rgb(14 165 233);
		color: rgb(2 132 199);
	}

	.pager-btn:disabled {
		cursor: not-allowed;
		opacity: 0.4;
	}

	:global(.dark) .pager-btn {
		border-color: #2a2a2a;
		color: rgb(203 213 225);
	}

	:global(.dark) .pager-btn:hover:not(:disabled) {
		border-color: #38bdf8;
		color: #7dd3fc;
	}

	.cert-modal {
		position: fixed;
		inset: 0;
		z-index: 200;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 1rem;
		padding: 1rem;
		background: rgb(0 0 0 / 0.85);
		backdrop-filter: blur(10px);
	}

	.cert-modal-inner {
		display: flex;
		flex-direction: column;
		align-items: center;
		max-width: min(100%, 64rem);
	}

	.cert-modal-inner img {
		display: block;
		width: auto;
		height: auto;
		max-width: 100%;
		max-height: 76dvh;
		object-fit: contain;
		border-radius: 0.6rem;
	}

	.cert-modal-copy {
		margin-top: 1rem;
		text-align: center;
	}

	.cert-modal-title {
		font-size: 1.05rem;
		font-weight: 700;
		color: #ffffff;
	}

	.cert-modal-meta {
		margin-top: 0.2rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.7rem;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		color: rgb(255 255 255 / 0.65);
	}

	.cert-modal-close {
		position: absolute;
		top: 1rem;
		right: 1rem;
		display: grid;
		place-items: center;
		width: 2.5rem;
		height: 2.5rem;
		padding: 0;
		border: 1px solid rgb(255 255 255 / 0.18);
		border-radius: 999px;
		background: rgb(17 17 17 / 0.72);
		color: #ffffff;
		cursor: pointer;
		transition:
			background 200ms ease,
			border-color 200ms ease;
	}

	.cert-modal-close:hover {
		background: rgb(255 255 255 / 0.16);
		border-color: rgb(255 255 255 / 0.35);
	}

	.cert-modal-close svg {
		width: 1.1rem;
		height: 1.1rem;
	}

	@media (min-width: 640px) {
		.cert-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (min-width: 1024px) {
		.cert-grid {
			grid-template-columns: repeat(3, minmax(0, 1fr));
			gap: 2.75rem 2rem;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.cat-tab,
		.cert-shot img,
		.cert-title,
		.pager-btn,
		.cert-modal-close {
			transition: none !important;
		}

		.cert-item:hover .cert-shot img,
		.cert-item:focus-visible .cert-shot img {
			transform: none;
		}
	}
</style>
