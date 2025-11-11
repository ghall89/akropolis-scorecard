<script>
	import HexIcon from './icons/hexagon-solid-full.svelte';
	import StarIcon from './icons/star-solid-full.svelte';

	const score = {
		name: '',
		blue: { districts: 0, plazas: 0 },
		yellow: { districts: 0, plazas: 0 },
		orange: { districts: 0, plazas: 0 },
		purple: { districts: 0, plazas: 0 },
		green: { districts: 0, plazas: 0 },
		stones: 0
	};

	const total = () => {
		const { blue, yellow, orange, purple, green, stones } = score;
		const blueTotal = blue.districts * blue.plazas;
		const yellowTotal = yellow.districts * yellow.plazas;
		const orangeTotal = orange.districts * orange.plazas;
		const purpleTotal = purple.districts * purple.plazas;
		const greenTotal = green.districts * green.plazas;

		return blueTotal + yellowTotal + orangeTotal + purpleTotal + greenTotal + stones;
	};
</script>

<div class="flex flex-col gap-2 px-2 not-last:border-r">
	<input class="text-field" type="text" bind:value={score.name} />
	<div class="flex justify-around">
		<div class="size-5"><svelte:component this={HexIcon} /></div>
		<div class="size-5"><svelte:component this={StarIcon} /></div>
	</div>
	<div class="flex gap-2">
		<input class="text-field" type="number" bind:value={score.blue.districts} />
		<input class="text-field" type="number" bind:value={score.blue.plazas} />
	</div>
	<div class="flex gap-2">
		<input class="text-field" type="number" bind:value={score.yellow.districts} />
		<input class="text-field" type="number" bind:value={score.yellow.plazas} />
	</div>
	<div class="flex gap-2">
		<input class="text-field" type="number" bind:value={score.orange.districts} />
		<input class="text-field" type="number" bind:value={score.orange.plazas} />
	</div>
	<div class="flex gap-2">
		<input class="text-field" type="number" bind:value={score.purple.districts} />
		<input class="text-field" type="number" bind:value={score.purple.plazas} />
	</div>
	<div class="flex gap-2">
		<input class="text-field" type="number" bind:value={score.green.districts} />
		<input class="text-field" type="number" bind:value={score.green.plazas} />
	</div>
	<div>
		<input class="text-field" type="number" bind:value={score.stones} />
	</div>
	<div class="text-center">
		<span>{total()}</span>
	</div>
</div>
