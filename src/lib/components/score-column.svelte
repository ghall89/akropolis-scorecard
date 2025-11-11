<script>
	import HexIcon from './icons/hexagon-solid-full.svelte';
	import StarIcon from './icons/star-solid-full.svelte';

	const { player } = $props();

	const score = $state({
		name: '',
		blue: { districts: 0, plazas: 0 },
		yellow: { districts: 0, plazas: 0 },
		orange: { districts: 0, plazas: 0 },
		purple: { districts: 0, plazas: 0 },
		green: { districts: 0, plazas: 0 },
		stones: 0
	});

	const total = $derived.by(() => {
		const { blue, yellow, orange, purple, green, stones } = score;
		const blueTotal = blue.districts * blue.plazas;
		const yellowTotal = yellow.districts * yellow.plazas;
		const orangeTotal = orange.districts * orange.plazas;
		const purpleTotal = purple.districts * purple.plazas;
		const greenTotal = green.districts * green.plazas;

		return blueTotal + yellowTotal + orangeTotal + purpleTotal + greenTotal + stones;
	});

	const colors = Object.keys(score).filter((k) => !['name', 'stones'].includes(k));
</script>

<div class="flex flex-col gap-2 px-2 not-last:border-r">
	<input
		class="text-field"
		type="text"
		bind:value={score.name}
		placeholder={`Player ${player}`}
		aria-label={`Player ${player} name`}
	/>
	<div class="flex justify-around">
		<div class="size-5" role="columnheader" aria-label="Plazas">
			<StarIcon />
		</div>
		<div class="size-5" role="columnheader" aria-label="Districts">
			<HexIcon />
		</div>
	</div>
	{#each colors as color (color)}
		<div class="flex gap-2">
			<input
				class="text-field"
				type="number"
				bind:value={score[color].plazas}
				aria-label={`Player ${player} ${color} plazas`}
				min="0"
			/>
			<input
				class="text-field"
				type="number"
				bind:value={score[color].districts}
				aria-label={`Player ${player} ${color} districts`}
				min="0"
			/>
		</div>
	{/each}

	<div>
		<input
			class="text-field"
			type="number"
			bind:value={score.stones}
			aria-label={`Player ${player} stone total`}
			min="0"
		/>
	</div>
	<div class="text-center">
		<span>{total}</span>
	</div>
</div>
