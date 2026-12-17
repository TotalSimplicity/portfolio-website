<script lang="ts">
	import type { Picture } from '@sveltejs/enhanced-img';

	let { image }: { image: Picture } = $props();

	const W = 1040;
	const H = 552;
	const IMG = { x: 240, w: 560 };

	const parts = [
		{
			name: 'Intake',
			note: 'Pulls game pieces off the floor',
			side: 'left',
			y: 232,
			dot: [391, 293]
		},
		{
			name: 'Cameras',
			note: 'Find AprilTags and track game pieces',
			side: 'right',
			y: 96,
			dot: [495, 149]
		},
		{
			name: 'Spindexer',
			note: 'Three slots, sorted by color',
			side: 'right',
			y: 262,
			dot: [569, 279]
		},
		{
			name: 'Mecanum drive',
			note: 'Drives in any direction',
			side: 'left',
			y: 424,
			dot: [503, 458]
		}
	];

	const leader = (p: (typeof parts)[number]) => {
		const y = p.y + 12;
		const [x0, x1] = p.side === 'left' ? [210, 232] : [830, 808];
		return `${x0},${y} ${x1},${y} ${p.dot[0]},${p.dot[1]}`;
	};
</script>

<figure>
	<div class="relative lg:aspect-[1040/552]">
		<div
			class="relative mx-auto aspect-[560/552] max-w-[560px] overflow-hidden rounded-[28px] lg:absolute lg:top-0 lg:left-[23.077%] lg:h-full lg:w-[53.846%] lg:max-w-none"
		>
			<enhanced:img
				src={image}
				alt="Team 7034's competition robot, with its cameras, spindexer, intake and mecanum drive marked"
				sizes="(min-width: 1024px) 560px, 100vw"
				loading="lazy"
				class="size-full object-cover"
			/>
			{#each parts as p, i (p.name)}
				<span
					class="absolute grid size-[26px] -translate-1/2 place-items-center rounded-full border-3 border-white bg-accent font-mono text-[0.7rem] font-bold text-white shadow-md"
					style:left="{((p.dot[0] - IMG.x) / IMG.w) * 100}%"
					style:top="{(p.dot[1] / H) * 100}%"
					aria-hidden="true"><span class="lg:hidden">{i + 1}</span></span
				>
			{/each}
		</div>

		<svg
			viewBox="0 0 {W} {H}"
			class="pointer-events-none absolute inset-0 size-full max-lg:hidden"
			aria-hidden="true"
		>
			{#each parts as p (p.name)}
				<polyline
					points={leader(p)}
					fill="none"
					stroke="var(--color-accent)"
					stroke-width="2"
					stroke-linejoin="round"
					stroke-linecap="round"
					vector-effect="non-scaling-stroke"
				/>
			{/each}
		</svg>

		<ol class="mt-6 grid gap-x-6 gap-y-4 sm:grid-cols-2 lg:contents">
			{#each parts as p, i (p.name)}
				<li
					class={[
						'flex gap-3 lg:absolute lg:block lg:w-[19.23%]',
						p.side === 'left' && 'lg:text-right'
					]}
					style:--x="{p.side === 'left' ? 0 : (840 / W) * 100}%"
					style:--y="{(p.y / H) * 100}%"
				>
					<span
						class="grid size-6 shrink-0 place-items-center rounded-full bg-accent font-mono text-[0.7rem] font-bold text-white lg:hidden"
						aria-hidden="true">{i + 1}</span
					>
					<span>
						<span class="block text-lg leading-snug font-bold">{p.name}</span>
						<span class="block text-sm leading-snug text-muted">{p.note}</span>
					</span>
				</li>
			{/each}
		</ol>
	</div>
	<figcaption class="mt-4 text-center text-[0.95rem] text-muted">
		<a
			href="/projects/competition-robot"
			class="underline decoration-1 underline-offset-3 hover:text-accent">FTC Team 7034</a
		>. I co-captain the team and lead programming.
	</figcaption>
</figure>

<style>
	@media (min-width: 64rem) {
		li {
			left: var(--x);
			top: var(--y);
		}
	}
</style>
