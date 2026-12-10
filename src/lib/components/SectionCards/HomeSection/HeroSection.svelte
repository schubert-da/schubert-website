<script>
	import ParallaxScene from '$lib/components/ParallaxScene/ParallaxScene.svelte';
	import { navbarHeight } from '$lib/utils/stores';
	import { onMount } from 'svelte';
	import { gsap } from 'gsap';
	import ParallaxGrid from '$lib/components/ParallaxScene/ParallaxGrid.svelte';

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
	class="hero-section flex flex-row items-center justify-center bg-palette-yellow-muted"
	style="--navbar-height: {$navbarHeight}px"
>
	<div
		bind:this={cardElement}
		class="hero-card flex h-full max-h-full w-full flex-col-reverse items-center gap-6 rounded-[20px] border border-[#929292] bg-background px-(--section-padding) py-8 md:flex-row md:justify-between md:gap-4 md:py-0 md:pl-12 md:pr-8"
	>
		<div class="z-1 w-full md:w-[45%] flex flex-col items-start justify-start gap-4 md:gap-6">
			<h2 class="title mb-4 text-size-3 md:mb-8">
				Hi there, I&#x2019;m
				<div
					class="title-highlight inline-block rounded-[7px] bg-palette-yellow-muted px-[0.65rem] text-white"
				>
					<span class="animated-text block" use:animateHighlightText>Schubert!</span>
				</div>
			</h2>

			<div class="flex flex-col items-start justify-center gap-2 md:gap-4">
				<p class="max-w-[30ch] text-size-0">
					I build charts and weird interactives on the web while I struggle to fill out a sketchbook
					on the side.
				</p>
				<p class="max-w-[30ch] text-size-0">
					If it's creative and I've worked on it, you will likely find it in the realms of this site
				</p>
			</div>
		</div>

		<div
			class="image-content z-1 flex h-full w-full flex-col items-start justify-center overflow-hidden p-0 md:w-[50%] md:py-6"
		>
			<div class="image-container max-h-full w-full">
				<div
					class="image-frame relative mb-[0.6rem] flex h-full items-center justify-center overflow-hidden rounded-[10px] border-2 border-[#666]"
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
						class="chart-toggle relative flex h-8 w-20 cursor-pointer items-center justify-center rounded-[30px] border-2 border-[#666] bg-[#abb3af] p-0.75 peer-checked:bg-palette-yellow-muted"
					>
						<span
							class="chart-toggle-label chart-toggle-label--art absolute left-[0.6rem] text-size--1 font-semibold text-[#5d4617] opacity-0 transition-opacity delay-200 duration-100 ease-in-out"
							>ART</span
						>
						<span
							class="chart-toggle-label chart-toggle-label--viz absolute right-[0.6rem] text-size--1 font-semibold text-[#59635f] opacity-100 transition-opacity delay-200 duration-100 ease-in-out"
							>VIZ</span
						>
					</label>
				</div>
			</div>
		</div>
	</div>
</section>

<style>
	.hero-card {
		max-width: min(1400px, 90vw);
		box-shadow: -4px 5px 4px rgba(0, 0, 0, 0.25);
	}

	.title-highlight {
		font-size: calc(var(--text-size-3) - 2px);
	}

	.image-frame {
		max-height: calc(100% - var(--caption-height) - 0.6rem);
	}

	.image-frame::after {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		z-index: 1;
		width: 100%;
		height: 100%;
		pointer-events: none;
		box-shadow: inset -3px 4px 4px rgba(0, 0, 0, 0.4);
	}

	.chart-toggle::after {
		content: '';
		position: absolute;
		top: 50%;
		left: 3px;
		width: 1.5rem;
		height: 1.5rem;
		background-color: var(--color-background);
		border: 2px solid #666;
		border-radius: 9999px;
		transform: translateY(-50%);
		transition: left 250ms ease-in 100ms;
	}

	.peer:checked + .chart-toggle::after {
		left: calc(100% - 24px - 3px);
	}

	.peer:checked + .chart-toggle .chart-toggle-label--art {
		opacity: 1;
	}

	.peer:checked + .chart-toggle .chart-toggle-label--viz {
		opacity: 0;
	}

	@media (min-width: 768px) {
		.hero-section {
			height: calc(100vh - var(--navbar-height) - 0.5rem);
		}
	}
</style>
