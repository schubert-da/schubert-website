<script>
	import ParallaxScene from '$lib/components/ParallaxScene/ParallaxScene.svelte';
	import { navbarHeight } from '$lib/utils/stores';
	import { onMount } from 'svelte';
	import { gsap } from 'gsap';

	let captionHeight = 0;
	let cardElement = 0;
	let hoverTimeline = gsap.timeline({ paused: true });

	function animateHighlightText(element) {
		gsap.from(element, {
			opacity: 0,
			y: 20,
			duration: 0.5,
			delay: 0.5,
			ease: 'spring.in'
		});
	}

	onMount(() => {
		const imageContentElement = cardElement.querySelector('.image-content');
		const sceneContainer = cardElement.querySelector('.image-container .scene-container');

		hoverTimeline.clear();
		hoverTimeline.fromTo(
			imageContentElement,
			{ width: '50%', scale: 1 },
			{ width: '100%', duration: 0.5, delay: 0, ease: 'power2.out' }
		);

		hoverTimeline.fromTo(
			sceneContainer,
			{ scale: 1 },
			{ scale: 1.05, duration: 0.5, ease: 'power2.out' },
			'<'
		);
	});

	function handleImageHover() {
		hoverTimeline.restart();
	}

	let toggleChart;
</script>

<section
	class="flex items-center justify-center bg-[var(--palette-yellow-muted)] md:h-[calc(100vh_-_var(--navbar-height)_-_0.5rem)]"
	style="--navbar-height: {$navbarHeight}px"
>
	<div
		bind:this={cardElement}
		class="flex h-full max-h-full w-full max-w-[max(75vw,1200px)] flex-col-reverse items-center gap-6 rounded-[20px] border border-[#929292] bg-[var(--color-background)] px-[var(--section-padding)] py-8 shadow-[-4px_5px_4px_rgba(0,0,0,0.25)] md:flex-row md:justify-between md:gap-4 md:py-0 md:pl-12 md:pr-8"
	>
		<div class="z-[1] w-full md:w-[45%]">
			<h2 class="mb-4 text-size-3 md:mb-8">
				Hi there, I&#x2019;m <div
					class="inline-block rounded-[7px] bg-[var(--palette-yellow-muted)] px-[0.65rem] text-[calc(var(--text-size-3)-2px)] text-white"
				>
					<span class="block" use:animateHighlightText>Schubert!</span>
				</div>
			</h2>

			<div class="flex flex-col items-start justify-center gap-2 md:gap-4">
				<p class="max-w-[40ch] text-size-0 md:max-w-[30ch]">
					I build charts and weird interactives on the web while I struggle to fill out a sketchbook
					on the side.
				</p>
				<p class="max-w-[40ch] text-size-0 md:max-w-[30ch]">
					If it's creative and I've worked on it, you will likely find it in the realms of this site
				</p>
			</div>
		</div>

		<div
			class="image-content z-[1] flex h-full w-full flex-col items-start justify-center overflow-hidden p-0 md:w-[50%] md:py-6"
		>
			<div class="image-container max-h-full w-full">
				<div
					class="relative mb-[0.6rem] flex h-full max-h-[calc(100%_-_var(--caption-height)_-_0.6rem)] items-center justify-center overflow-hidden rounded-[10px] border-2 border-[#666] after:pointer-events-none after:absolute after:left-0 after:top-0 after:z-[1] after:h-full after:w-full after:shadow-[inset_-3px_4px_4px_rgba(0,0,0,0.4)] after:content-['']"
					style="--caption-height: {captionHeight}px"
					on:mouseenter={handleImageHover}
					on:mouseleave={() => {
						hoverTimeline.reverse();
					}}
					role="img"
				>
					<ParallaxScene bind:toggleChartState={toggleChart}></ParallaxScene>
				</div>

				<div class="flex items-baseline justify-end gap-1" bind:clientHeight={captionHeight}>
					<input
						class="peer sr-only"
						type="checkbox"
						name="chart type"
						id="chart-type"
						on:change={toggleChart}
						checked
					/>
					<label
						for="chart-type"
						class="relative flex h-8 w-20 cursor-pointer items-center justify-center rounded-[30px] border-2 border-[#666] bg-[#abb3af] p-[3px] after:absolute after:left-[3px] after:top-1/2 after:h-6 after:w-6 after:-translate-y-1/2 after:rounded-full after:border-2 after:border-[#666] after:bg-[var(--color-background)] after:transition-[left] after:delay-[100ms] after:duration-[250ms] after:ease-in after:content-[''] peer-checked:bg-[var(--palette-yellow-muted)] peer-checked:after:left-[calc(100%_-_24px_-_3px)]"
					>
						<span
							class="absolute left-[0.6rem] text-size--1 font-semibold text-[#5d4617] opacity-0 transition-opacity delay-200 duration-100 ease-in-out peer-checked:opacity-100"
							>ART</span
						>
						<span
							class="absolute right-[0.6rem] text-size--1 font-semibold text-[#59635f] opacity-100 transition-opacity delay-200 duration-100 ease-in-out peer-checked:opacity-0"
							>VIZ</span
						>
					</label>
				</div>
			</div>
		</div>
	</div>
</section>
