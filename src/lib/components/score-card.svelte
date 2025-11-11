<script>
	import Column from './score-column.svelte';
	import HexIcon from './icons/hexagon-solid-full.svelte';
	import CubeIcon from './icons/cube-solid-full.svelte';

	import Toolbar from './toolbar.svelte';

	let players = 4;
</script>

<div>
	<Toolbar {players} />
	<div class="flex">
		<div class="flex flex-col gap-5">
			<div class="h-14 shrink-0"></div>
			<div class="size-5 text-blue-400"><svelte:component this={HexIcon} /></div>
			<div class="size-5 text-amber-300"><svelte:component this={HexIcon} /></div>
			<div class="size-5 text-orange-600"><svelte:component this={HexIcon} /></div>
			<div class="size-5 text-purple-600"><svelte:component this={HexIcon} /></div>
			<div class="size-5 text-green-500"><svelte:component this={HexIcon} /></div>
			<div class="size-5 text-slate-500"><svelte:component this={CubeIcon} /></div>
		</div>
		{#each { length: players }}
			<svelte:component this={Column} />
		{/each}
	</div>
</div>
