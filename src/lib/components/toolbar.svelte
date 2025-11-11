<script>
	let { players = $bindable() } = $props();
</script>

<div class="mb-4 flex justify-between p-2">
	<h1 class="text-2xl font-bold">Akropolis Scorepad</h1>
	<div>
		<label for="player-count-select">Players: </label>
		<select
			id="player-count-select"
			bind:value={players}
			class="rounded border border-slate-300 bg-slate-100 p-1 active:bg-slate-300"
		>
			<option value={2}>2</option>
			<option value={3}>3</option>
			<option value={4}>4</option>
		</select>
	</div>
</div>
