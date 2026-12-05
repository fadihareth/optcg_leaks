<script lang="ts">
	import { CardDetails, GridCard, GridHeader, Header, Overlay } from '$lib/components';
	import type { Card } from '$lib/models/Card.svelte';
	import { CardSet } from '$lib/models/CardSet';
	import { loadData } from '$lib/stores/data';
	import { countRarities, getCardId } from '$lib/util';

	let { setId }: { setId: string } = $props();

	const setIdLower = $derived(setId.toLowerCase());

	// Card data and fetch
	let setData = $state<CardSet | null>(null);
	let cards = $state<Record<string, Card>>({});
	let spCards = $state<Card[]>([]);
    let unknownIdCards = $state<Card[]>([]);
	let loading = $state(true);
	let error = $state<string | null>(null);

	let toggles = $state({
		hideUnrevealedCards: false,
		showAltArts: false
	});

    const allCards = $derived<Card[]>(
		Object.values(cards).sort((a, b) => a.id.localeCompare(b.id))
            .concat(unknownIdCards)
            .concat(toggles.showAltArts ? spCards : [])
            .flatMap(card => {
                if (toggles.showAltArts) {
                    return card.images.map(image => ({
                        ...card,
                        curr_rarity: image
                    }));
                } else {
                    return { ...card, curr_rarity: card.images[0] };
                }
            })
	);

	$effect(() => {
		const id = setIdLower;
		loading = true;
		error = null;
		loadData(id)
			.then((result) => {
				if (setIdLower === id) {
					setData = result.data;
					cards = result.cards;
					spCards = result.spCards;
                    unknownIdCards = result.unknownIdCards;
				}
			})
			.catch((err) => {
				if (setIdLower === id) {
					error = err instanceof Error ? err.message : 'Failed to fetch data';
					console.error('Error loading data:', err);
					setData = null;
					cards = {};
                    spCards = [];
                    unknownIdCards = [];
				}
			})
			.finally(() => {
				if (setIdLower === id) {
					loading = false;
				}
			});
	});

	// Card details data
	let selectedCard = $state<Card | null>(null);
	function selectCard(card: Card | null = null) {
		selectedCard = card;
		const scrollbarWidth = window.innerWidth - document.documentElement.clientWidth;
		if (selectedCard !== null) {
			document.body.style.overflow = 'hidden';
			document.body.style.paddingRight = `${scrollbarWidth}px`;
		} else {
			document.body.style.overflow = 'unset';
			document.body.style.paddingRight = '0';
		}
	}
	function changeCard(direction: 1 | -1) {
		if (!selectedCard || !setData) return;

		const maxCount = allCards.length - 1;
        let currentIndex = 0;
        if (toggles.showAltArts) {
            currentIndex = allCards.findIndex((card) => card.curr_rarity.id === selectedCard?.curr_rarity.id);
        } else {
            currentIndex = allCards.findIndex((card) => card.id === selectedCard?.id);
        }

		if (currentIndex >= 0) {
			if (direction === 1) {
				currentIndex = currentIndex === maxCount ? 0 : currentIndex + 1;
			} else {
				currentIndex = currentIndex === 0 ? maxCount : currentIndex - 1;
			}
			selectedCard = allCards[currentIndex];
		}
	}

	const pageTitle = $derived(`${setId.toUpperCase()} Cardlist`);
</script>

<svelte:head>
	<title>{pageTitle} - OPTCG Leaks</title>
	<meta
		name="description"
		content="Full {pageTitle} with English translations of revealed and leaked cards for the One Piece Card Game."
	/>
</svelte:head>

<main>
    <div class="flex items-start xl:px-20 max-xl:px-6 w-full gap-2 sticky top-0 bg-black z-100">
        <p class="px-5 py-1 yellow-effect text-black [clip-path:polygon(0_0,100%_0,85%_100%,0_100%)]"><b>Note</b></p>
        <p class="bg-black w-full py-1">
            This site will no longer be updated and will go down in January. You may use
                <a href="https://www.cardkaizoku.com/spoilers" target="_blank" class="underline">cardkaizoku</a> or
                <a href="https://oplaytcg.com/en/spoilers" target="_blank" class="underline">oplaytcg</a> as a replacement.
        </p>
    </div>
	<Header />
	{#if loading}
		<div class="flex w-full justify-around p-10">
			<div class="spinner h-5 w-5"></div>
		</div>
	{:else if error}
		<div class="p-layout text-red-500">{error}</div>
	{:else if setData}
		<GridHeader
			data={setData}
			count={countRarities(Object.values(cards).concat(unknownIdCards))}
			bind:hideUnrevealedCards={toggles.hideUnrevealedCards}
			bind:showAltArts={toggles.showAltArts}
		/>
		<div
			class="p-layout grid gap-3 pt-0"
			style="grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));"
		>
			{#each { length: setData.cardCount }, id}
				<GridCard
					id={getCardId(id + 1, setIdLower)}
					card={cards[getCardId(id + 1, setIdLower)]}
					set={setIdLower}
					{selectCard}
					hideUnrevealedCards={toggles.hideUnrevealedCards}
					showAltArts={toggles.showAltArts}
				/>
			{/each}
            {#each unknownIdCards as card}
                <GridCard
					id={card.id}
					card={card}
					set={setIdLower}
					{selectCard}
					hideUnrevealedCards={toggles.hideUnrevealedCards}
					showAltArts={toggles.showAltArts}
				/>
            {/each}
			{#if toggles.showAltArts}
				{#each spCards as card}
					<GridCard
						id={card.id}
						{card}
						set={setIdLower}
						{selectCard}
						hideUnrevealedCards={toggles.hideUnrevealedCards}
						showAltArts={toggles.showAltArts}
					/>
				{/each}
			{/if}
		</div>
	{/if}
</main>

<Overlay open={selectedCard !== null} onClose={selectCard}>
	<CardDetails card={selectedCard!} set={setIdLower} toggleShowOverlay={selectCard} {changeCard} />
</Overlay>
