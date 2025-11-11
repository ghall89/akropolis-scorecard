<script>
	import Column from './score-column.svelte';
	import HexIcon from './icons/hexagon-solid-full.svelte';
	import CubeIcon from './icons/cube-solid-full.svelte';

	const { players } = $props();
</script>

<div class="flex">
	<div class="flex flex-col gap-5">
		<div class="h-14 shrink-0"></div>
		<div class="size-5 text-blue-400"><HexIcon /></div>
		<div class="size-5 text-amber-300"><HexIcon /></div>
		<div class="size-5 text-orange-600"><HexIcon /></div>
		<div class="size-5 text-purple-600"><HexIcon /></div>
		<div class="size-5 text-green-500"><HexIcon /></div>
		<div class="size-5 text-slate-500"><CubeIcon /></div>
	</div>
	{#each { length: players }, index}
		<Column player={index + 1} />
	{/each}
</div>
