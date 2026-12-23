<script lang="ts">
	import { onMount } from 'svelte';
	import dataCampLogo from '$lib/images/datacamplogo.svg';
	import dictLogo from '$lib/images/dict-logo.png';
	import oracleLogo from '$lib/images/oracle-logo.png';
	import microsoftLogo from '$lib/images/microsoft.webp';
	import mongoDbLogo from '$lib/images/MongoDB.svg';
	import googleLogo from '$lib/images/google-g.png';
	import philippinesFlag from '$lib/images/philippines-flag.svg';
	import { Github } from 'lucide-svelte';

	type Badge = {
		id: string;
		label: string;
		shortLabel: string;
		href?: string;
		action?: 'dict';
		x: number;
		y: number;
		tilt: number;
		landX: number;
		landBottom: number;
		landTilt: number;
		wave: number;
		breakX: number;
		breakY: number;
		breakTilt: number;
	};

	const badges: Badge[] = [
		{
			id: 'github',
			label: 'Top 116 Most Followed GitHub in',
			shortLabel: 'Top 116 on GitHub',
			href: 'https://github.com/gayanvoice/top-github-users/blob/main/markdown/followers/philippines.md',
			x: 32,
			y: 14,
			tilt: -12,
			landX: 28,
			landBottom: 34,
			landTilt: -12,
			wave: 1,
			breakX: -220,
			breakY: -150,
			breakTilt: -28
		},
		{
			id: 'google',
			label: '83 Google Cloud Badges',
			shortLabel: '83 Cloud badges',
			href: 'https://www.skills.google/public_profiles/d78b6fd0-7c12-4c4d-9646-24856704ea97',
			x: 78,
			y: 13,
			tilt: 10,
			landX: 74,
			landBottom: 62,
			landTilt: 11,
			wave: 2,
			breakX: 230,
			breakY: -160,
			breakTilt: 24
		},
		{
			id: 'react',
			label: 'Certified Junior React Developer',
			shortLabel: 'React certified',
			href: 'https://certificates.dev/c/a182214f-2817-44f1-aca5-116ab2b162c1',
			x: 50,
			y: 16,
			tilt: 8,
			landX: 46,
			landBottom: 36,
			landTilt: 8,
			wave: 1,
			breakX: -250,
			breakY: -20,
			breakTilt: 18
		},
		{
			id: 'dict',
			label: 'DICT Cybersecurity Level 2',
			shortLabel: 'DICT Level 2',
			action: 'dict',
			x: 84,
			y: 24,
			tilt: -9,
			landX: 58,
			landBottom: 64,
			landTilt: -9,
			wave: 2,
			breakX: 40,
			breakY: -210,
			breakTilt: -16
		},
		{
			id: 'datacamp',
			label: 'AI Engineer for Developers Associate',
			shortLabel: 'AI Engineer',
			href: 'https://www.datacamp.com/certificate/AIEDA0016778679335',
			x: 64,
			y: 15,
			tilt: 6,
			landX: 34,
			landBottom: 5,
			landTilt: 7,
			wave: 1,
			breakX: -30,
			breakY: -230,
			breakTilt: 12
		},
		{
			id: 'microsoft',
			label: 'Microsoft Certified: SQL AI Developer Associate',
			shortLabel: 'SQL AI Dev',
			href: 'https://learn.microsoft.com/en-us/users/MarkJosephPotot-1842/credentials/9B5FE01DF453E90E?ref=https%3a%2f%2fwww.linkedin.com%2f',
			x: 27,
			y: 29,
			tilt: -7,
			landX: 16,
			landBottom: 4,
			landTilt: -8,
			wave: 0,
			breakX: -240,
			breakY: 140,
			breakTilt: -22
		},
		{
			id: 'mongodb',
			label: 'Certified MongoDB Associate Developer',
			shortLabel: 'MongoDB Dev',
			href: 'https://learn.mongodb.com/c/YxmrFHCyTAKljJjnNP2kRg',
			x: 94,
			y: 24,
			tilt: 11,
			landX: 52,
			landBottom: 3,
			landTilt: -4,
			wave: 0,
			breakX: 250,
			breakY: 40,
			breakTilt: 26
		},
		{
			id: 'oracle-agentic',
			label: 'Agentic AI Certified Associate',
			shortLabel: 'Agentic AI',
			href: 'https://catalog-education.oracle.com/ords/certview/sharebadge?id=4C1B1866C6AAD8300EAA6949385ECEB2B19B0821AF31C7E356EA9D3113678ABB',
			x: 26,
			y: 71,
			tilt: -8,
			landX: 70,
			landBottom: 34,
			landTilt: -7,
			wave: 2,
			breakX: -80,
			breakY: 220,
			breakTilt: -14
		},
		{
			id: 'oracle-oci',
			label: 'Oracle Cloud Infrastructure Certified Architect Associate',
			shortLabel: 'Oracle Cloud',
			href: 'https://catalog-education.oracle.com/ords/certview/sharebadge?id=131EC2275FD9FCDCFEDF96C462CB51E8141FB7D57FA14DCBD51DBB380C8E63DC',
			x: 95.7,
			y: 48,
			tilt: 7,
			landX: 84,
			landBottom: 6,
			landTilt: 6,
			wave: 0,
			breakX: 180,
			breakY: 190,
			breakTilt: 20
		}
	];

	let track = $state<HTMLElement | null>(null);
	let progress = $state(0);
	let viewH = $state(900);
	let viewW = $state(1440);
	let pillHalf = $state(18);
	let reducedMotion = $state(false);
	let desktop = $state(false);
	let sceneActive = $state(false);

	onMount(() => {
		const motion = window.matchMedia('(prefers-reduced-motion: reduce)');
		const wide = window.matchMedia('(min-width: 1024px)');
		let frame = 0;
		let targetProgress = 0;

		const measurePill = () => {
			const pill = track?.querySelector('.scatter-pill');
			if (pill instanceof HTMLElement && pill.offsetHeight > 0) {
				pillHalf = pill.offsetHeight / 2;
			}
		};

		const readTarget = () => {
			reducedMotion = motion.matches;
			desktop = wide.matches;
			viewH = window.innerHeight;
			viewW = window.innerWidth;
			measurePill();
			if (!track || !desktop) {
				targetProgress = 0;
				progress = 0;
				sceneActive = false;
				return;
			}
			if (motion.matches) {
				targetProgress = 1;
				progress = 1;
				sceneActive = false;
				return;
			}
			const end = track.offsetTop + track.offsetHeight - window.innerHeight;
			sceneActive = window.scrollY < end + 8;
			targetProgress = Math.min(1, Math.max(0, window.scrollY / Math.max(1, end)));
		};

		const tick = () => {
			const delta = targetProgress - progress;
			if (Math.abs(delta) < 0.0008) {
				progress = targetProgress;
				frame = 0;
				return;
			}
			progress += delta * 0.22;
			frame = requestAnimationFrame(tick);
		};

		const schedule = () => {
			readTarget();
			if (!frame) frame = requestAnimationFrame(tick);
		};

		readTarget();
		progress = targetProgress;
		requestAnimationFrame(measurePill);
		window.addEventListener('scroll', schedule, { passive: true });
		window.addEventListener('resize', schedule);
		motion.addEventListener('change', schedule);
		wide.addEventListener('change', schedule);
		return () => {
			cancelAnimationFrame(frame);
			window.removeEventListener('scroll', schedule);
			window.removeEventListener('resize', schedule);
			motion.removeEventListener('change', schedule);
			wide.removeEventListener('change', schedule);
		};
	});

	const clamp = (value: number) => Math.min(1, Math.max(0, value));
	const ease = (value: number) => 1 - Math.pow(1 - clamp(value), 3);
	const mix = (from: number, to: number, amount: number) => from + (to - from) * amount;

	const fallStart = 0.035;
	const waveGap = 0.09;
	const fallSpan = 0.12;
	const holdUntil = 0.4;
	const breakUntil = 0.56;

	function fallEase(value: number) {
		const t = clamp(value);
		if (t < 0.78) {
			const drop = t / 0.78;
			return drop * drop;
		}
		const settle = (t - 0.78) / 0.22;
		return 1 + Math.sin(settle * Math.PI) * 0.055 * (1 - settle);
	}

	function landedY(badge: Badge) {
		return viewH - badge.landBottom - pillHalf;
	}

	function pillMotion(badge: Badge, index: number) {
		const start = fallStart + badge.wave * waveGap + (index % 3) * 0.012;
		const raw = (progress - start) / fallSpan;
		const fall = raw <= 0 ? 0 : fallEase(raw);
		const startX = (badge.x / 100) * viewW;
		const endX = (badge.landX / 100) * viewW;
		const startY = (badge.y / 100) * viewH;
		const endY = landedY(badge);
		const spin = index % 2 === 0 ? -26 : 26;

		if (progress < holdUntil) {
			const amount = Math.min(1, Math.max(0, fall));
			const drifting = raw > 0 && raw < 1;
			const impact = raw > 0.78 && raw < 1 ? Math.sin(((raw - 0.78) / 0.22) * Math.PI) : 0;
			return {
				x: mix(startX, endX, ease(amount)),
				y: mix(startY, endY, fall),
				tilt: mix(badge.tilt, badge.landTilt, amount) + (drifting ? Math.sin(amount * Math.PI) * spin : 0),
				sx: 1 + impact * 0.1,
				sy: drifting ? 1.04 - impact * 0.16 : 1,
				opacity: 1,
				z: 10 + badge.wave * 4 + index,
				rx: mix(10, 0, amount),
				shiftX: 0,
				shiftY: 0
			};
		}

		const amount = ease((progress - holdUntil) / (breakUntil - holdUntil));
		return {
			x: endX,
			y: endY,
			tilt: mix(badge.landTilt, badge.breakTilt, amount),
			sx: mix(1, 0.78, amount),
			sy: mix(1, 0.78, amount),
			opacity: 1 - amount,
			z: mix(10 + badge.wave * 4 + index, 48, amount),
			rx: mix(0, 28, amount),
			shiftX: badge.breakX * amount,
			shiftY: badge.breakY * amount
		};
	}

	const pillsVisible = $derived(progress < breakUntil);

	function openDict() {
		window.dispatchEvent(new CustomEvent('open-dict-modal'));
	}
</script>

{#snippet badgeIcon(id: string)}
	{#if id === 'github'}
		<Github class="h-3.5 w-3.5" />
	{:else if id === 'google'}
		<img src={googleLogo} alt="" class="h-4 w-4 object-contain" />
	{:else if id === 'react'}
		<span class="text-blue-500">&lt;/&gt;</span>
	{:else if id === 'dict'}
		<img src={dictLogo} alt="" class="h-3.5 w-auto" />
	{:else if id === 'datacamp'}
		<img src={dataCampLogo} alt="" class="h-3.5 w-3.5" />
	{:else if id === 'oracle-agentic' || id === 'oracle-oci'}
		<img src={oracleLogo} alt="" class="h-3.5 w-auto" />
	{:else if id === 'microsoft'}
		<img src={microsoftLogo} alt="" class="h-3.5 w-auto" />
	{:else}
		<img src={mongoDbLogo} alt="" class="h-3.5 w-auto" />
	{/if}
{/snippet}

<section
	bind:this={track}
	class="scroll-badges hidden lg:block"
	class:is-reduced={reducedMotion}
	aria-label="Credential badges"
>
	{#if reducedMotion}
		<div class="static-scatter">
			{#each badges as badge (badge.id)}
				{#if badge.action === 'dict'}
					<button type="button" class="scatter-pill static-pill" aria-label={badge.label} onclick={openDict}>
						{@render badgeIcon(badge.id)}
						<span>{badge.shortLabel}</span>
					</button>
				{:else}
					<a
						href={badge.href}
						target="_blank"
						rel="noopener noreferrer"
						class="scatter-pill static-pill"
						aria-label={badge.label}
					>
						{@render badgeIcon(badge.id)}
						<span>{badge.shortLabel}</span>
					</a>
				{/if}
			{/each}
		</div>
	{:else}
		<div class="scroll-badges-sticky" class:is-active={sceneActive}>
			<div class="pill-stage" class:is-hidden={!pillsVisible}>
				{#each badges as badge, index (badge.id)}
					{@const motion = pillMotion(badge, index)}
					{#if badge.action === 'dict'}
						<button
							type="button"
							class="scatter-pill"
							aria-label={badge.label}
							onclick={openDict}
							style={`--x: ${motion.x}px; --y: ${motion.y}px; --tilt: ${motion.tilt}deg; --rx: ${motion.rx}deg; --z: ${motion.z}px; --sx: ${motion.sx}; --sy: ${motion.sy}; --shift-x: ${motion.shiftX}px; --shift-y: ${motion.shiftY}px; opacity: ${motion.opacity}; z-index: ${20 + badge.wave * 4 + index};`}
						>
							{@render badgeIcon(badge.id)}
							<span>{badge.shortLabel}</span>
						</button>
					{:else}
						<a
							href={badge.href}
							target="_blank"
							rel="noopener noreferrer"
							class="scatter-pill"
							aria-label={badge.label}
							style={`--x: ${motion.x}px; --y: ${motion.y}px; --tilt: ${motion.tilt}deg; --rx: ${motion.rx}deg; --z: ${motion.z}px; --sx: ${motion.sx}; --sy: ${motion.sy}; --shift-x: ${motion.shiftX}px; --shift-y: ${motion.shiftY}px; opacity: ${motion.opacity}; z-index: ${20 + badge.wave * 4 + index};`}
						>
							{@render badgeIcon(badge.id)}
							<span>{badge.shortLabel}</span>
							{#if badge.id === 'github'}
								<img src={philippinesFlag} alt="" class="h-3 w-[18px] rounded-[1px] object-cover" />
							{/if}
						</a>
					{/if}
				{/each}
			</div>
		</div>
	{/if}
</section>

<style>
	.scroll-badges {
		position: relative;
		height: 190vh;
	}

	.scroll-badges-sticky {
		position: fixed;
		inset: 0;
		z-index: 15;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-start;
		overflow: hidden;
		padding: 5.5rem 1.5rem 2.2rem;
		text-align: center;
		pointer-events: none;
		opacity: 0;
	}

	.scroll-badges-sticky.is-active {
		opacity: 1;
	}

	.scroll-badges-sticky .scatter-pill,
	.scroll-badges-sticky .showcase-card,
	.scroll-badges-sticky .showcase-link {
		pointer-events: auto;
	}

	.scroll-kicker {
		position: relative;
		z-index: 3;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.68rem;
		font-weight: 600;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: rgb(100 116 139);
	}

	.scroll-caption {
		position: relative;
		z-index: 3;
		margin-top: 0.55rem;
		font-size: 0.92rem;
		color: rgb(71 85 105);
	}

	.pill-stage {
		position: absolute;
		inset: 0;
		perspective: 980px;
		transform-style: preserve-3d;
	}

	.pill-stage.is-hidden {
		pointer-events: none;
	}

	.scatter-pill {
		position: absolute;
		left: 0;
		top: 0;
		display: inline-flex;
		width: max-content;
		align-items: center;
		gap: 0.38rem;
		border: 1px solid rgb(255 255 255 / 0.55);
		border-radius: 999px;
		background:
			linear-gradient(180deg, rgb(255 255 255 / 0.95), rgb(241 245 249 / 0.92) 46%, rgb(203 213 225 / 0.95));
		padding: 0.52rem 0.86rem;
		color: rgb(30 41 59);
		font-size: 0.74rem;
		font-weight: 700;
		white-space: nowrap;
		box-shadow:
			inset 0 1px 0 rgb(255 255 255 / 0.9),
			inset 0 -2px 0 rgb(148 163 184 / 0.45),
			0 2px 0 rgb(100 116 139 / 0.55),
			0 4px 0 rgb(71 85 105 / 0.35),
			0 10px 16px rgb(15 23 42 / 0.22);
		transform: translate3d(calc(var(--x, 0px) - 50% + var(--shift-x, 0px)), calc(var(--y, 0px) - 50% + var(--shift-y, 0px)), var(--z, 0px))
			rotateX(var(--rx, 0deg)) rotateZ(var(--tilt)) scale(var(--sx, 1), var(--sy, 1));
		transform-style: preserve-3d;
		will-change: transform, opacity;
		cursor: pointer;
	}

	.scatter-pill:focus-visible {
		outline: 2px solid rgb(14 165 233);
		outline-offset: 3px;
	}

	.showcase-card {
		position: relative;
		z-index: 4;
		width: min(100%, 34rem);
		border: 1px solid rgb(226 232 240);
		border-radius: 1.5rem;
		background: rgb(255 255 255 / 0.96);
		padding: 2rem 1.5rem 1.6rem;
		box-shadow: 0 18px 40px rgb(15 23 42 / 0.08);
	}

	.showcase-count {
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 0.72rem;
		letter-spacing: 0.14em;
		color: rgb(100 116 139);
	}

	.showcase-icon {
		display: flex;
		justify-content: center;
		margin-top: 1.1rem;
		transform: scale(1.6);
	}

	.showcase-card h2 {
		margin-top: 1.2rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: clamp(1.4rem, 3vw, 2rem);
		font-weight: 700;
		letter-spacing: -0.05em;
		line-height: 1.15;
		color: rgb(15 23 42);
	}

	.showcase-link {
		display: inline-flex;
		margin-top: 1.3rem;
		border-radius: 0.6rem;
		background: rgb(15 23 42);
		padding: 0.7rem 1rem;
		color: white;
		font-size: 0.75rem;
		font-weight: 700;
		letter-spacing: 0.06em;
		text-transform: uppercase;
	}

	.showcase-list {
		padding: 4rem 0 2rem;
	}

	.scroll-title {
		margin-top: 0.8rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-size: 2.2rem;
		font-weight: 700;
		letter-spacing: -0.05em;
		color: rgb(15 23 42);
	}

	.showcase-list ul {
		display: grid;
		gap: 0.75rem;
		margin-top: 1.5rem;
	}

	.showcase-list a,
	.showcase-list button {
		display: flex;
		width: 100%;
		align-items: center;
		gap: 0.7rem;
		border: 1px solid rgb(226 232 240);
		border-radius: 1rem;
		padding: 0.9rem 1rem;
		text-align: left;
		color: rgb(30 41 59);
		font-weight: 650;
	}

	:global(.dark) .scroll-caption,
	:global(.dark) .scroll-kicker,
	:global(.dark) .showcase-count {
		color: rgb(148 163 184);
	}

	:global(.dark) .scatter-pill {
		border-color: rgb(255 255 255 / 0.18);
		background: linear-gradient(180deg, #3f3f46, #27272a 48%, #18181b);
		color: rgb(241 245 249);
		box-shadow:
			inset 0 1px 0 rgb(255 255 255 / 0.22),
			inset 0 -2px 0 rgb(0 0 0 / 0.45),
			0 2px 0 #09090b,
			0 4px 0 #000,
			0 12px 18px rgb(0 0 0 / 0.45);
	}

	:global(.dark) .showcase-card,
	:global(.dark) .showcase-list a,
	:global(.dark) .showcase-list button {
		border-color: rgb(255 255 255 / 0.12);
		background: #171717;
		color: white;
	}

	:global(.dark) .showcase-card h2,
	:global(.dark) .scroll-title {
		color: white;
	}

	:global(.dark) .showcase-link {
		background: white;
		color: rgb(15 23 42);
	}

	.static-scatter {
		display: flex;
		flex-wrap: wrap;
		gap: 0.75rem;
		padding: 2rem 0 1rem;
	}

	.static-pill {
		position: relative;
		left: auto;
		top: auto;
		transform: none;
		will-change: auto;
	}

	.scroll-badges.is-reduced {
		height: auto;
	}
</style>
