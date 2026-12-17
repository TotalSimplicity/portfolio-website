<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { Project } from '#lib/projects.ts';

	let {
		project,
		hue,
		tilt = -2,
		stage
	}: { project: Project; hue: string; tilt?: number; stage?: Snippet } = $props();
</script>

<a
	href="/projects/{project.slug}"
	class="group flex h-full lift flex-col overflow-hidden rounded-3xl card hue-{hue}"
>
	<div class="relative h-56 overflow-hidden bg-(--hue) sm:h-64">
		{#if stage}
			{@render stage()}
		{:else if project.cover}
			<div
				class="absolute inset-x-6 top-10 h-[115%] overflow-hidden rounded-2xl shadow-[0_16px_36px_rgb(0_0_0/0.35)] transition-transform duration-500 ease-(--ease-expo) group-hover:!translate-y-[-6px] group-hover:!rotate-0 sm:inset-x-9 sm:top-11"
				style:rotate="{tilt}deg"
				style:view-transition-name="cover-{project.slug}"
			>
				<enhanced:img
					src={project.cover}
					alt=""
					sizes="(min-width: 768px) 460px, 90vw"
					class="size-full object-cover object-top-left"
				/>
			</div>
		{/if}
		{#if project.badge}
			<span
				class="absolute top-4 right-4.5 rotate-3 rounded-full bg-card px-3.5 py-1 text-sm font-bold text-fg shadow-[0_6px_16px_rgb(0_0_0/0.2)]"
				>{project.badge}</span
			>
		{/if}
	</div>
	<div class="flex flex-1 flex-col px-6 pt-5 pb-6 sm:px-7">
		<div class="flex items-baseline justify-between gap-3">
			<h3
				class="text-2xl leading-tight font-bold text-balance transition-colors group-hover:text-accent"
			>
				{project.title}
			</h3>
			<time datetime={project.date} class="shrink-0 font-mono text-[0.8rem] text-muted"
				>{project.date.slice(0, 4)}</time
			>
		</div>
		{#if project.role}<p class="mt-1 text-sm font-semibold">{project.role}</p>{/if}
		<p class="mt-2 text-pretty text-muted">{project.summary}</p>
		<ul class="mt-auto flex flex-wrap gap-2 pt-5">
			{#each project.tags as tag (tag)}
				<li class="pill-hue rounded-full px-3 py-0.5 text-[0.8rem] font-semibold capitalize">
					{tag}
				</li>
			{/each}
		</ul>
	</div>
</a>
