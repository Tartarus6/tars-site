<script lang="ts">
	import BingoComponent from '$lib/BingoComponent.svelte';

	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();
</script>

<div class="grid place-items-center">
	<BingoComponent items={data.items} boardSize={5} filled={false}></BingoComponent>
</div>
