<script lang="ts">
	import type { Project } from '#lib/projects.ts';

	let { project, level = 'h3' }: { project: Project; level?: 'h2' | 'h3' } = $props();
</script>

<a
	href="/projects/{project.slug}"
	class="group grid lift grid-cols-[3rem_1fr] gap-x-4 rounded-3xl p-5 card sm:grid-cols-[4.5rem_1fr_11rem] sm:gap-x-8 sm:p-7"
>
	<time datetime={project.date} class="pt-1.5 font-mono text-[0.8rem] text-muted"
		>{project.date.slice(0, 4)}</time
	>
	<div class="min-w-0">
		<svelte:element
			this={level}
			class="text-xl font-bold tracking-[-0.01em] text-balance transition-colors group-hover:text-accent sm:text-2xl"
		>
			{project.title}<span
				aria-hidden="true"
				class="ml-2 inline-block -translate-x-1 opacity-0 transition duration-300 ease-(--ease-expo) group-hover:translate-x-0 group-hover:opacity-100"
				>→</span
			>
		</svelte:element>
		<p class="mt-2 max-w-[60ch] text-muted">{project.summary}</p>
		<p class="mt-3 flex flex-wrap items-center gap-2 text-sm">
			{#if project.role}<span class="mr-1 font-semibold">{project.role}</span>{/if}
			{#each project.tags as tag (tag)}
				<span
					class="rounded-full bg-bg px-2.5 py-0.5 text-[0.8rem] font-semibold text-muted capitalize"
					>{tag}</span
				>
			{/each}
		</p>
	</div>
	{#if project.cover}
		<div
			class="col-start-2 mt-4 aspect-[16/10] w-44 overflow-hidden rounded-xl bg-line sm:col-start-3 sm:row-start-1 sm:mt-1 sm:w-full"
			style:view-transition-name="cover-{project.slug}"
		>
			<enhanced:img
				src={project.cover}
				alt=""
				sizes="(min-width: 640px) 176px, 176px"
				class="size-full object-cover transition-transform duration-500 ease-(--ease-expo) group-hover:scale-[1.04]"
			/>
		</div>
	{/if}
</a>
