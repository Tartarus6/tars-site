<script lang="ts">
	import type { ClassValue } from 'svelte/elements';

	import ButtonComponent from './ButtonComponent.svelte';

	import { onMount } from 'svelte';
	import confetti from 'canvas-confetti';

	interface Props {
		items: string[];
		boardSize: number;
		filled: boolean;
		class?: ClassValue;
	}

	const props: Props = $props();

	let centerIndex = $state(0);
	let boardTerms: string[] = $state([]);
	let selected: boolean[] = $state([]);
	let bingoCount = $state(0);
	let previousBingoCount = $state(0);

	// Select the center button by default

	let tarblue500: string;
	let tarred500: string;

	// Reactive effect to update the board when items, boardSize, or filled changes
	$effect(() => {
		// Use items, boardSize, and filled to trigger this effect
		props.items;
		props.boardSize;
		props.filled;

		// Recalculate center index
		const newCenterIndex = Math.floor((props.boardSize * props.boardSize) / 2);
		centerIndex = newCenterIndex;

		// Shuffle the items array
		// const shuffledItems = [...props.items].sort(() => Math.random() - 0.5);
		const shuffledItems = [...props.items];
		for (let i = shuffledItems.length - 1; i > 0; i--) {
		    const j = Math.floor(Math.random() * (i + 1));
		    [shuffledItems[i], shuffledItems[j]] = [shuffledItems[j], shuffledItems[i]];
		}

		// Take the first boardSquares - 1 items for the board (excluding the center)
		const newBoardTerms = shuffledItems.slice(0, props.boardSize * props.boardSize - 1);

		// Add a placeholder for the center
		newBoardTerms.splice(newCenterIndex, 0, 'FREE');
		boardTerms = newBoardTerms;

		// Reinitialize selected array with new size and initial values
		const newSelected = Array(props.boardSize * props.boardSize).fill(props.filled);
		newSelected[newCenterIndex] = true; // Always select the center (free space)
		selected = newSelected;
	});

	// Separate effect to reset bingo counts when board changes
	$effect(() => {
		// Depend on centerIndex to know when the board configuration changed
		centerIndex;
		bingoCount = getBingoCount();
		previousBingoCount = bingoCount;
	});

	onMount(() => {
		tarblue500 = getComputedStyle(document.documentElement).getPropertyValue('--color-tarblue-500');
		tarred500 = getComputedStyle(document.documentElement).getPropertyValue('--color-tarred-500');
	});

	function toggleSelected(index: number) {
		if (index !== centerIndex) {
			selected[index] = !selected[index];
			checkBingo(); // Check for bingo after each selection change
		}
	}

	function getBingoCount(): number {
		let count = 0;

		// Check rows
		for (let i = 0; i < props.boardSize; i++) {
			let rowBingo = true;
			for (let j = 0; j < props.boardSize; j++) {
				if (!selected[i * props.boardSize + j]) {
					rowBingo = false;
					break;
				}
			}
			if (rowBingo) {
				count++;
			}
		}

		// Check columns
		for (let i = 0; i < props.boardSize; i++) {
			let colBingo = true;
			for (let j = 0; j < props.boardSize; j++) {
				if (!selected[j * props.boardSize + i]) {
					colBingo = false;
					break;
				}
			}
			if (colBingo) {
				count++;
			}
		}

		// Check diagonals
		let diag1Bingo = true;
		for (let i = 0; i < props.boardSize; i++) {
			if (!selected[i * props.boardSize + i]) {
				diag1Bingo = false;
				break;
			}
		}
		if (diag1Bingo) {
			count++;
		}

		let diag2Bingo = true;
		for (let i = 0; i < props.boardSize; i++) {
			if (!selected[i * props.boardSize + (props.boardSize - 1 - i)]) {
				diag2Bingo = false;
				break;
			}
		}
		if (diag2Bingo) {
			count++;
		}

		return count;
	}

	async function checkBingo() {
		let count = getBingoCount();

		if (!props.filled) {
			if (count > previousBingoCount) {
				await launchConfetti();
			}
		} else {
			let unfilledCount = 0;
			for (let i = 0; i < props.boardSize * props.boardSize; i++) {
				if (!selected[i]) {
					unfilledCount++;
				}
			}

			if (count == 0 && unfilledCount == props.boardSize) {
				await launchConfetti();
			}
		}
		previousBingoCount = count;
		bingoCount = count;
		return count;
	}

	function launchConfetti() {
		return new Promise((resolve) => {
			const confettiCount = 100;

			const defaults = {
				colors: [tarblue500, tarred500]
			};

			function fire(particleRatio: number, opts: any) {
				confetti({
					...defaults,
					...opts,
					particleCount: Math.floor(confettiCount * particleRatio),
					shapes: ['circle']
				});
			}

			fire(0.2, {
				spread: 90,
				angle: 45,
				startVelocity: 55,
				origin: { x: 0, y: 1 }
			});
			fire(0.3, {
				spread: 90,
				angle: 45,
				startVelocity: 35,
				origin: { x: 0, y: 1 }
			});
			fire(0.2, {
				spread: 90,
				angle: 135,
				startVelocity: 55,
				origin: { x: 1, y: 1 }
			});
			fire(0.3, {
				spread: 90,
				angle: 135,
				startVelocity: 35,
				origin: { x: 1, y: 1 }
			});

			resolve(null);
		});
	}
</script>

<span class="text-tarred-100 mb-8 text-6xl">Bingos: {bingoCount}</span>

<div
	class="grid max-w-[40em] w-full {props.class}"
	style="grid-template-columns: repeat({props.boardSize}, 1fr);"
>
	{#each Array(props.boardSize * props.boardSize) as _, index}
		<button onmousedown={() => toggleSelected(index)} class="aspect-square">
			<ButtonComponent
				button={true}
				fitContainerHeight={true}
				class={index === centerIndex
					? 'center selected'
					: selected[index]
						? 'bingo selected'
						: 'bingo'}
			>
				<div class="grid w-full grid-cols-[1fr]">
					<div class="place-self-center justify-self-center max-[35em]:text-[0.6125em]">
						{boardTerms[index]}
					</div>
				</div>
			</ButtonComponent>
		</button>
	{/each}
</div>
