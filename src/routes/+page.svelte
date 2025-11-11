<script>
	import ScoreCard from '../lib/components/score-card.svelte';
	import Toolbar from '../lib/components/toolbar.svelte';

	let playerCount = $state(4);
</script>

<main class="p-1">
	<Toolbar bind:players={playerCount} />
	<ScoreCard players={playerCount} />
</main>
