<script lang="ts">
	import FieldTrace from '#lib/FieldTrace.svelte';
	import Meta from '#lib/Meta.svelte';
	import ProjectCard from '#lib/ProjectCard.svelte';
	import RobotDiagram from '#lib/RobotDiagram.svelte';
	import { projects } from '#lib/projects.ts';
	import { site } from '#lib/site.ts';
	import type { Attachment } from 'svelte/attachments';

	const featured = projects.filter((p) => p.featured);
	const more = projects.filter((p) => !p.featured);
	const robot = projects.find((p) => p.slug === 'competition-robot')?.cover;
	const hues = ['violet', 'teal', 'navy', 'orange'];

	const fadeContours: Attachment<HTMLElement> = (section) => {
		const root = document.documentElement;
		const set = () =>
			root.style.setProperty(
				'--contours-end',
				`${section.getBoundingClientRect().top + scrollY - 24}px`
			);
		root.style.setProperty('--contours-fade', '280px');
		const ro = new ResizeObserver(set);
		ro.observe(document.body);
		set();
		return () => {
			ro.disconnect();
			root.style.removeProperty('--contours-end');
			root.style.removeProperty('--contours-fade');
		};
	};

	const follow: Attachment<SVGSVGElement> = (bot) => {
		const rail = bot.parentElement!;
		let raf = 0;
		const place = () => {
			raf = 0;
			const b = bot.getBoundingClientRect();
			const y = (b.top + b.bottom) / 2 - rail.getBoundingClientRect().top;
			const m = (((y % 96) + 96) % 96) / 48;
			const t = m % 1;
			const dir = m < 1 ? 1 : -1;
			const x = dir * 21 * t * (1 - t);
			const tilt = -Math.atan((dir * 21 * (1 - 2 * t)) / 48);
			bot.style.transform = `translateX(${x}px) rotate(${tilt}rad)`;
		};
		const queue = () => (raf ||= requestAnimationFrame(place));
		addEventListener('scroll', queue, { passive: true });
		addEventListener('resize', queue);
		place();
		return () => {
			cancelAnimationFrame(raf);
			removeEventListener('scroll', queue);
			removeEventListener('resize', queue);
		};
	};

	const icons: Record<string, string> = {
		Email:
			'M2 6a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6Zm2.4 0 7.6 6 7.6-6H4.4ZM20 8.1l-8 6.3-8-6.3V18h16V8.1Z',
		GitHub:
			'M12 .3a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2c-3.3.7-4-1.6-4-1.6-.6-1.4-1.4-1.8-1.4-1.8-1-.7.1-.7.1-.7 1.2.1 1.8 1.2 1.8 1.2 1 1.8 2.8 1.3 3.5 1 0-.8.4-1.3.7-1.6-2.7-.3-5.5-1.3-5.5-5.9 0-1.3.5-2.4 1.2-3.2 0-.4-.5-1.6.2-3.2 0 0 1-.3 3.3 1.2a11.5 11.5 0 0 1 6 0C17.3 4.7 18.3 5 18.3 5c.7 1.6.2 2.8.1 3.2.8.8 1.2 1.9 1.2 3.2 0 4.6-2.8 5.6-5.5 5.9.5.4.9 1 .9 2.2v3.3c0 .3.1.7.8.6A12 12 0 0 0 12 .3',
		LinkedIn:
			'M20.4 20.5h-3.6v-5.6c0-1.3 0-3-1.8-3s-2.1 1.4-2.1 2.9v5.7H9.3V9h3.4v1.6c.5-.9 1.6-1.8 3.4-1.8 3.6 0 4.3 2.4 4.3 5.5v6.2ZM5.3 7.4a2.1 2.1 0 1 1 0-4.2 2.1 2.1 0 0 1 0 4.2Zm1.8 13.1H3.6V9h3.5v11.5ZM22.2 0H1.8C.8 0 0 .8 0 1.7v20.6c0 .9.8 1.7 1.8 1.7h20.4c1 0 1.8-.8 1.8-1.7V1.7C24 .8 23.2 0 22.2 0Z',
		Resume:
			'M6 2h8l6 6v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2Zm7 1.5V9h5.5L13 3.5ZM8 13v1.5h8V13H8Zm0 3.5V18h8v-1.5H8Z'
	};

	const pills = [
		{ href: `mailto:${site.email}`, label: 'Email' },
		...site.links,
		{ href: '/resume', label: 'Resume' }
	];

	const stats = [
		{ value: '1000+', label: 'users on Robolyst', color: 'text-violet' },
		{ value: '19', label: 'countries with Robolyst teams', color: 'text-teal' },
		{ value: '$14,000+', label: 'raised for youth robotics', color: 'text-accent' },
		{ value: '5x', label: 'Inspire Award', color: 'text-navy' }
	];
</script>

<Meta />

{#snippet stop(n: number)}
	<span
		class="absolute top-1 -left-[72px] hidden size-8 place-items-center rounded-full border-2 border-accent bg-bg font-mono text-[0.8rem] text-accent transition-colors duration-300 group-hover/sec:bg-accent group-hover/sec:text-white min-[1200px]:grid"
		aria-hidden="true">{n}</span
	>
{/snippet}

{#snippet pipeline()}
	<div class="absolute inset-x-6 top-10 flex flex-col gap-3.5 sm:inset-x-9 sm:top-11">
		{#each [['Real tick data', '-2deg', 'self-start'], ['Optimizer and neural nets', '1.5deg', 'self-center'], ['Test on held-out data', '-1deg', 'self-end border-2 border-dashed border-accent']] as [text, r, cls] (text)}
			<div
				class="w-[min(16rem,90%)] rounded-2xl bg-card px-4.5 py-3 font-semibold text-fg shadow-[0_10px_24px_rgb(0_0_0/0.25)] transition-transform duration-500 ease-(--ease-expo) group-hover:rotate-0 {cls}"
				style:rotate={r}
			>
				{text}
			</div>
		{/each}
	</div>
{/snippet}

{#snippet raised()}
	<div class="absolute bottom-7 left-6 text-white sm:left-9">
		<p class="text-[clamp(3.5rem,8vw,5.25rem)] font-display">$14,000+</p>
		<p class="mt-2 text-lg">5 teams funded, 1,500+ students reached</p>
	</div>
{/snippet}

<header class="text-center">
	<h1
		class="flex flex-wrap justify-center gap-x-[0.25em] text-[clamp(3rem,9vw,5.25rem)] font-display"
	>
		<span class="rise"><span>Leonardo</span></span>
		<span class="rise"><span>Kulon</span></span>
	</h1>
	<p
		class="mx-auto mt-5 max-w-[40rem] text-[clamp(1.2rem,2.4vw,1.375rem)] leading-snug text-balance"
	>
		I build trading research tools, fund robotics teams, and write the software 160+ of them run on.
	</p>
	<p class="mt-3.5 font-mono text-sm text-muted">{site.tagline}</p>
	<ul class="mt-6 flex flex-wrap justify-center gap-3">
		{#each pills as pill (pill.href)}
			<li>
				<a
					href={pill.href}
					aria-label={pill.label === 'Resume' ? undefined : pill.label}
					class="flex h-10 lift items-center gap-2 rounded-full font-semibold card hover:text-fg {pill.label ===
					'Resume'
						? 'px-5'
						: 'w-10 justify-center'}"
					rel={pill.href.startsWith('http') ? 'me noopener' : undefined}
				>
					<svg viewBox="0 0 24 24" class="size-[1.1rem]" fill="currentColor" aria-hidden="true"
						><path d={icons[pill.label]} /></svg
					>
					{#if pill.label === 'Resume'}Resume{/if}
				</a>
			</li>
		{/each}
	</ul>
	<p class="mx-auto mt-12 max-w-[60ch] text-lg leading-relaxed text-pretty sm:mt-16">
		I'm applying to study finance with a minor in computer science. I built a
		<a
			href="/projects/sio2"
			class="underline decoration-accent decoration-2 underline-offset-2 hover:text-accent"
			>backtesting platform</a
		>
		for intraday silver futures, founded a nonprofit that has raised over $14,000 for robotics teams,
		and am the sole developer of
		<a
			href="/projects/robolyst"
			class="underline decoration-accent decoration-2 underline-offset-2 hover:text-accent"
			>Robolyst</a
		>, which runs purchasing, budgets, and fiscal sponsorship for 160+ teams in 19 countries.
	</p>
</header>

<div class="relative mt-20 sm:mt-24">
	<div
		class="rail absolute top-0 bottom-0 -left-[68px] hidden w-6 min-[1200px]:block"
		aria-hidden="true"
	>
		<svg
			{@attach follow}
			viewBox="0 0 34 34"
			class="sticky top-[45vh] -mt-11 -ml-[5px] size-[34px]"
		>
			<rect x="2" y="5" width="7" height="10" rx="3" fill="var(--color-accent)" />
			<rect x="2" y="19" width="7" height="10" rx="3" fill="var(--color-accent)" />
			<rect x="25" y="5" width="7" height="10" rx="3" fill="var(--color-accent)" />
			<rect x="25" y="19" width="7" height="10" rx="3" fill="var(--color-accent)" />
			<rect x="6" y="4" width="22" height="26" rx="7" fill="var(--color-navy)" />
			<path d="M17 23 L12 13 L22 13 Z" fill="var(--color-bg)" />
		</svg>
	</div>

	<section class="group/sec relative">
		{@render stop(1)}
		<h2 class="mb-6 text-[2rem] leading-10 font-bold">The robots I program</h2>
		{#if robot}<RobotDiagram image={robot} />{/if}
		<div class="mt-12"><FieldTrace /></div>
		<dl
			class="mt-10 grid grid-cols-2 gap-px overflow-hidden rounded-3xl border border-line bg-line shadow-(--shadow-card) md:grid-cols-4"
		>
			{#each stats as stat (stat.label)}
				<div class="flex flex-col-reverse bg-card px-6 py-5">
					<dt class="text-sm text-muted">{stat.label}</dt>
					<dd class="text-[clamp(1.75rem,3.4vw,2.375rem)] leading-tight font-bold {stat.color}">
						{stat.value}
					</dd>
				</div>
			{/each}
		</dl>
	</section>

	{#if featured.length}
		<section {@attach fadeContours} class="group/sec relative mt-20">
			{@render stop(2)}
			<div class="mb-6 flex flex-wrap items-baseline justify-between gap-x-4 gap-y-1">
				<h2 class="text-[2rem] leading-10 font-bold">Selected work</h2>
				<a href="/projects" class="shrink-0 text-muted hover:text-accent"
					>All {projects.length} projects →</a
				>
			</div>
			<ul class="grid gap-7 md:grid-cols-2">
				{#each featured as project, i (project.slug)}
					<li>
						<ProjectCard
							{project}
							hue={hues[i % hues.length]}
							tilt={i % 2 ? 2 : -2}
							stage={project.slug === 'sio2'
								? pipeline
								: project.slug === 'robotics-catalyst-foundation'
									? raised
									: undefined}
						/>
					</li>
				{/each}
			</ul>
		</section>
	{/if}

	{#if more.length}
		<section class="group/sec relative mt-20">
			{@render stop(3)}
			<h2 class="mb-6 text-[2rem] leading-10 font-bold">More projects</h2>
			<ul class="grid gap-4.5 sm:grid-cols-2 lg:grid-cols-3">
				{#each more as project (project.slug)}
					<li>
						<a
							href="/projects/{project.slug}"
							class="group block h-full lift rounded-[18px] px-5 py-4.5 card"
						>
							<span class="flex items-baseline justify-between gap-3">
								<span class="font-bold transition-colors group-hover:text-accent"
									>{project.title}</span
								>
								<time datetime={project.date} class="shrink-0 font-mono text-xs text-muted"
									>{project.date.slice(0, 4)}</time
								>
							</span>
							<span class="mt-1 block text-sm leading-normal text-pretty text-muted"
								>{project.summary}</span
							>
						</a>
					</li>
				{/each}
			</ul>
		</section>
	{/if}
</div>

<style>
	.rail {
		background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='96'%3E%3Cpath d='M12 0C19 16 19 32 12 48C5 64 5 80 12 96' fill='none' stroke='%23C2410C' stroke-width='3' stroke-linecap='round' stroke-dasharray='1 10' opacity='0.6'/%3E%3C/svg%3E")
			repeat-y;
	}
</style>
