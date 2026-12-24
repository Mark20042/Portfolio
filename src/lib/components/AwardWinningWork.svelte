<script lang="ts">
	import { Trophy, Github, Play, ExternalLink } from 'lucide-svelte';
	import { awardsData } from '$lib/data/awards';
	import StaggerReveal from '$lib/components/StaggerReveal.svelte';

	const awards = [...awardsData].sort((a, b) => b.date.localeCompare(a.date));
	const dateFormatter = new Intl.DateTimeFormat('en-US', {
		month: 'long',
		day: 'numeric',
		year: 'numeric',
		timeZone: 'UTC'
	});

	const pad = (n: number) => String(n).padStart(2, '0');

	// Laurel wreath geometry for the medal face (viewBox 140 x 190, disc at 70,128).
	const LEAF_PATH = 'M0 0 C3.2 -3.6 8 -3.6 11.5 0 C8 3.6 3.2 3.6 0 0 Z';
	const WREATH_R = 27.5;
	const WREATH_CX = 70;
	const WREATH_CY = 128;
	const LEAF_ANGLES = Array.from({ length: 12 }, (_, k) => k);

	function wreathLeaf(side: 1 | -1, k: number) {
		const base = ((108 + k * 14) * Math.PI) / 180;
		const theta = side === 1 ? base : Math.PI - base;
		const x = WREATH_CX + WREATH_R * Math.cos(theta);
		const y = WREATH_CY + WREATH_R * Math.sin(theta);
		const deg = (theta * 180) / Math.PI;
		const rot = side === 1 ? deg + 60 : deg - 60;
		return { x: x.toFixed(1), y: y.toFixed(1), rot: rot.toFixed(1) };
	}

	function wreathStem(side: 1 | -1) {
		const a1 = (99 * Math.PI) / 180;
		const a2 = (267 * Math.PI) / 180;
		const t1 = side === 1 ? a1 : Math.PI - a1;
		const t2 = side === 1 ? a2 : Math.PI - a2;
		const x1 = (WREATH_CX + WREATH_R * Math.cos(t1)).toFixed(1);
		const y1 = (WREATH_CY + WREATH_R * Math.sin(t1)).toFixed(1);
		const x2 = (WREATH_CX + WREATH_R * Math.cos(t2)).toFixed(1);
		const y2 = (WREATH_CY + WREATH_R * Math.sin(t2)).toFixed(1);
		return `M${x1} ${y1} A ${WREATH_R} ${WREATH_R} 0 0 ${side === 1 ? 1 : 0} ${x2} ${y2}`;
	}

	function tilt(event: PointerEvent) {
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		const el = event.currentTarget as HTMLElement;
		const rect = el.getBoundingClientRect();
		const px = (event.clientX - rect.left) / rect.width - 0.5;
		const py = (event.clientY - rect.top) / rect.height - 0.5;
		el.style.setProperty('--pry', `${((el.dataset.flip === 'true' ? 5 : -5) + px * 12).toFixed(2)}deg`);
		el.style.setProperty('--prx', `${(4 - py * 9).toFixed(2)}deg`);
	}

	function resetTilt(event: PointerEvent) {
		const el = event.currentTarget as HTMLElement;
		el.style.setProperty('--pry', el.dataset.flip === 'true' ? '5deg' : '-5deg');
		el.style.setProperty('--prx', '4deg');
	}

</script>

{#if awards.length > 0}
	<section
		id="award-winning-work"
		class="aw w-full scroll-mt-10"
		aria-label="Award-winning work"
	>
		<StaggerReveal delay={40} stagger={90} duration={650}>
			<div class="aw-head">
				<p class="aw-label">Award-winning work</p>
				<span class="aw-head-line" aria-hidden="true"></span>
				<p class="aw-label">01 — {pad(awards.length)}</p>
			</div>
		</StaggerReveal>

		<div class="aw-list">
			{#each awards as award, i (award.id)}
				<article
					class="aw-item"
					class:is-flip={i % 2 === 1}
					aria-labelledby={`award-${award.id}`}
				>
					<figure
						class="aw-stage"
						data-flip={i % 2 === 1 ? 'true' : 'false'}
						onpointermove={tilt}
						onpointerleave={resetTilt}
						onpointercancel={resetTilt}
					>
						<span class="aw-floor" aria-hidden="true"></span>
						<div class="aw-plaque">
							<div class="aw-tilt">
								<div class="aw-photo">
									<img
										src={award.image}
										alt={award.imageAlt}
										width="1040"
										height="780"
										loading="lazy"
										decoding="async"
									/>
								</div>
								<span class="aw-medal" aria-hidden="true">
									<svg viewBox="0 0 140 190" fill="none" xmlns="http://www.w3.org/2000/svg">
										<defs>
											<radialGradient
												id={`awm-face-${award.id}`}
												cx="0.5"
												cy="0.42"
												r="0.62"
											>
												<stop offset="0" stop-color="#fdf0a6" />
												<stop offset="0.7" stop-color="#f6da6a" />
												<stop offset="1" stop-color="#ecc650" />
											</radialGradient>
										</defs>
										<!-- Flat ribbon sling: red, white and blue stripes, cut by the top edge -->
										<polygon points="16.9,0.1 56.5,95.2 64.8,91.7 25.2,-3.4" fill="#c62828" />
										<polygon points="25.2,-3.4 64.8,91.7 73.2,88.3 33.6,-6.8" fill="#f5f5f5" />
										<polygon points="33.6,-6.8 73.2,88.3 81.5,84.8 41.9,-10.3" fill="#1e56b0" />
										<polygon points="123.1,0.1 83.5,95.2 75.2,91.7 114.8,-3.4" fill="#c62828" />
										<polygon points="114.8,-3.4 75.2,91.7 66.8,88.3 106.4,-6.8" fill="#f5f5f5" />
										<polygon points="106.4,-6.8 66.8,88.3 58.5,84.8 98.1,-10.3" fill="#1e56b0" />
										<!-- Flat gold disc -->
										<circle cx="70" cy="128" r="48" fill="#e0ae35" />
										<circle cx="70" cy="128" r="44.5" fill={`url(#awm-face-${award.id})`} />
										<circle cx="70" cy="128" r="41" stroke="#f9eaa6" stroke-width="1.2" />
										<!-- Flat laurel wreath around a blank center -->
										{#each [1, -1] as side (side)}
											<path
												d={wreathStem(side as 1 | -1)}
												stroke="#d8a832"
												stroke-width="1.8"
												stroke-linecap="round"
											/>
											{#each LEAF_ANGLES as k (k)}
												{@const leaf = wreathLeaf(side as 1 | -1, k)}
												<path
													d={LEAF_PATH}
													fill="#f9e68f"
													stroke="#d4a22c"
													stroke-width="0.8"
													transform={`translate(${leaf.x} ${leaf.y}) rotate(${leaf.rot})`}
												/>
											{/each}
										{/each}
									</svg>
								</span>
							</div>
						</div>
					</figure>

					<div class="aw-info">
						<StaggerReveal delay={40} stagger={80} duration={650} once>
							<div class="aw-info-in">
								<p class="aw-award">
									<Trophy size={15} aria-hidden="true" />
									{award.award}
								</p>
								<h3 id={`award-${award.id}`} class="aw-title">{award.title}</h3>
								<span class="aw-rule" aria-hidden="true"></span>
								<p class="aw-meta">
									{award.event}
									<span aria-hidden="true"> · </span>
									<time datetime={award.date}
										>{dateFormatter.format(new Date(`${award.date}T00:00:00Z`))}</time
									>
								</p>
								<p class="aw-copy">{award.description}</p>

								{#if award.techStack.length > 0}
									<ul class="aw-tags" aria-label="Technologies used">
										{#each award.techStack as technology}
											<li class="aw-tag">{technology}</li>
										{/each}
									</ul>
								{/if}

								{#if award.liveDemoLink || award.githubLink || award.videoLink || award.certificateImage}
									<div class="aw-links">
										{#if award.liveDemoLink}
											<a
												href={award.liveDemoLink}
												target="_blank"
												rel="noopener noreferrer"
												class="aw-link is-strong"
											>
												<ExternalLink size={15} aria-hidden="true" /> Visit website<span class="sr-only">
													(opens in a new tab)</span
												>
											</a>
										{/if}
										{#if award.githubLink}
											<a
												href={award.githubLink}
												target="_blank"
												rel="noopener noreferrer"
												class="aw-link"
											>
												<Github size={15} aria-hidden="true" /> Source code<span class="sr-only">
													(opens in a new tab)</span
												>
											</a>
										{/if}
										{#if award.videoLink}
											<a
												href={award.videoLink}
												target="_blank"
												rel="noopener noreferrer"
												class="aw-link"
											>
												<Play size={15} aria-hidden="true" /> Watch video<span class="sr-only">
													(opens in a new tab)</span
												>
											</a>
										{/if}
										{#if award.certificateImage}
											<a
												href={award.certificateImage}
												target="_blank"
												rel="noopener noreferrer"
												class="aw-link"
											>
												<Trophy size={15} aria-hidden="true" /> View certificate<span class="sr-only">
													(opens in a new tab)</span
												>
											</a>
										{/if}
									</div>
								{/if}

								{#if award.videoSrc}
									<figure class="aw-video">
										<video
											controls
											playsinline
											preload="none"
											poster={award.image}
											aria-label={`${award.title} demonstration`}
										>
											<source src={award.videoSrc} />
											{#if award.videoCaptionsSrc}
												<track
													kind="captions"
													src={award.videoCaptionsSrc}
													srclang="en"
													label="English"
												/>
											{/if}
											Your browser does not support video.
											<a href={award.videoSrc}>Download the video</a>.
										</video>
										<figcaption class="aw-video-caption">
											{award.title} — project demonstration
										</figcaption>
									</figure>
								{/if}
							</div>
						</StaggerReveal>
					</div>
				</article>
			{/each}
		</div>
	</section>
{/if}

<style>
	.aw {
		margin-bottom: 5rem;
	}

	.aw-head {
		display: flex;
		align-items: center;
		gap: 1rem;
		margin-bottom: 3rem;
	}

	.aw-label {
		margin: 0;
		flex-shrink: 0;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.64rem;
		font-weight: 600;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.aw-head-line {
		flex: 1;
		height: 1px;
		background: linear-gradient(90deg, rgb(217 119 6 / 0.55), rgb(226 232 240));
	}

	.aw-list {
		display: flex;
		flex-direction: column;
		gap: 4.5rem;
	}

	.aw-item {
		display: grid;
		grid-template-columns: minmax(0, 1fr);
		gap: 2rem;
		align-items: center;
	}

	/* 3D award plaque */
	.aw-stage {
		--prx: 4deg;
		--pry: -5deg;
		position: relative;
		display: grid;
		place-items: center;
		margin: 0;
		min-width: 0;
		padding: 1.4rem 1.1rem 0.6rem;
		perspective: 1400px;
		perspective-origin: 50% 45%;
		user-select: none;
		touch-action: pan-y;
	}

	.aw-item.is-flip .aw-stage {
		--pry: 5deg;
	}

	.aw-floor {
		position: absolute;
		left: 50%;
		bottom: 8%;
		width: 68%;
		height: 2.4rem;
		transform: translateX(-50%);
		border-radius: 999px;
		background: radial-gradient(ellipse at center, rgb(251 191 36 / 0.34), transparent 70%);
		filter: blur(20px);
		pointer-events: none;
	}

	.aw-plaque {
		position: relative;
		width: 100%;
		aspect-ratio: 4 / 3;
		transform-style: preserve-3d;
	}

	.aw-tilt {
		position: absolute;
		inset: 0;
		transform-style: preserve-3d;
		transform: rotateX(var(--prx)) rotateY(var(--pry));
		transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1);
	}

	.aw-photo {
		position: absolute;
		inset: 0;
		overflow: hidden;
		border-radius: 0.6rem;
		transform: translateZ(0);
	}

	.aw-photo img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	/* Medal with a long sling. The sling hangs from the top edge of the photo. */
	.aw-medal {
		position: absolute;
		top: 0;
		right: 0.9rem;
		width: 5.2rem;
		pointer-events: none;
		transform: translateZ(34px);
		filter: drop-shadow(0 4px 8px rgb(0 0 0 / 0.3));
	}

	.aw-medal svg {
		display: block;
		width: 100%;
		height: auto;
	}

	/* Text column */
	.aw-info {
		min-width: 0;
	}

	.aw-info-in {
		min-width: 0;
	}

	.aw-award {
		display: flex;
		align-items: flex-start;
		gap: 0.45rem;
		margin: 0 0 0.9rem;
		font-size: 0.78rem;
		font-weight: 600;
		line-height: 1.4;
		color: rgb(146 64 14);
	}

	.aw-award :global(svg) {
		margin-top: 0.15rem;
		flex-shrink: 0;
		color: rgb(217 119 6);
	}

	.aw-title {
		margin: 0;
		font-size: clamp(1.7rem, 4.2vw, 2.3rem);
		line-height: 1.08;
		font-weight: 700;
		letter-spacing: -0.04em;
		color: rgb(15 23 42);
	}

	.aw-rule {
		display: block;
		width: 2.5rem;
		height: 2px;
		margin: 1.15rem 0 1rem;
		border-radius: 2px;
		background: linear-gradient(90deg, rgb(245 158 11), rgb(217 119 6));
	}

	.aw-meta {
		margin: 0 0 1rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.68rem;
		font-weight: 500;
		line-height: 1.6;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.aw-copy {
		margin: 0;
		font-size: 0.9rem;
		line-height: 1.75;
		color: rgb(71 85 105);
	}

	.aw-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		margin: 1.1rem 0 0;
		padding: 0;
	}

	.aw-tag {
		list-style: none;
		padding: 0.12rem 0.45rem;
		border: 1px solid rgb(203 213 225);
		border-radius: 0.375rem;
		font-size: 0.68rem;
		font-weight: 500;
		line-height: 1.45;
		color: rgb(51 65 85);
	}

	.aw-links {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 1.4rem;
		margin-top: 1.4rem;
	}

	.aw-link {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		font-size: 0.84rem;
		font-weight: 600;
		color: rgb(71 85 105);
		text-decoration: none;
		transition: color 200ms ease;
	}

	.aw-link.is-strong {
		color: rgb(15 23 42);
	}

	.aw-link:hover,
	.aw-link:focus-visible {
		color: rgb(2 132 199);
	}

	/* Video */
	.aw-video {
		margin: 2rem 0 0;
	}

	.aw-video video {
		display: block;
		width: 100%;
		aspect-ratio: 16 / 9;
		border-radius: 0.6rem;
		background: #000000;
	}

	.aw-video-caption {
		margin-top: 0.7rem;
		font-size: 0.8rem;
		color: rgb(100 116 139);
	}

	/* Dark theme */
	:global(.dark) .aw-label,
	:global(.dark) .aw-meta {
		color: rgb(148 163 184);
	}

	:global(.dark) .aw-head-line {
		background: linear-gradient(90deg, rgb(251 191 36 / 0.5), rgb(255 255 255 / 0.1));
	}

	:global(.dark) .aw-award {
		color: rgb(252 211 77);
	}

	:global(.dark) .aw-title {
		color: #ffffff;
	}

	:global(.dark) .aw-copy {
		color: rgb(148 163 184);
	}

	:global(.dark) .aw-tag {
		border-color: rgb(58 58 58);
		color: rgb(203 213 225);
	}

	:global(.dark) .aw-link {
		color: rgb(148 163 184);
	}

	:global(.dark) .aw-link.is-strong {
		color: #ffffff;
	}

	:global(.dark) .aw-link:hover,
	:global(.dark) .aw-link:focus-visible {
		color: #7dd3fc;
	}

	@media (min-width: 640px) {
		.aw {
			margin-bottom: 6rem;
		}

		.aw-head {
			margin-bottom: 3.5rem;
		}
	}

	@media (min-width: 768px) {
		.aw {
			margin-bottom: 7rem;
		}

		.aw-list {
			gap: 6.5rem;
		}

		.aw-item {
			grid-template-columns: minmax(0, 1.02fr) minmax(0, 0.98fr);
			gap: 3.2rem;
		}

		.aw-item.is-flip {
			grid-template-columns: minmax(0, 0.98fr) minmax(0, 1.02fr);
		}

		.aw-item.is-flip .aw-info {
			order: 1;
		}

		.aw-item.is-flip .aw-stage {
			order: 2;
		}

			.aw-stage {
			padding: 1.2rem 1.1rem 0.5rem;
		}

		.aw-medal {
			right: 1.1rem;
			width: 6.4rem;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.aw-tilt,
		.aw-link {
			transition: none;
		}
	}
</style>
