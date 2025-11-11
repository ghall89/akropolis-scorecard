<script>
	import ScoreCard from '../lib/components/score-card.svelte';
	import Toolbar from '../lib/components/toolbar.svelte';

	let players = 4;
</script>

<main class="p-1">
	<Toolbar bind:players />
	<ScoreCard {players} />
</main>
