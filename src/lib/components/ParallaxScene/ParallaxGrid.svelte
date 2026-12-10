<script>
	import gsap from 'gsap';

	import StudyWorkImage from '$lib/assets/images/life-viz/grid/grid-study-work.png';
	import ArtLearningImage from '$lib/assets/images/life-viz/grid/grid-art-learning.png';
	import DatavizLearningImage from '$lib/assets/images/life-viz/grid/grid-dataviz.png';
	import DatavizDevelopmentImage from '$lib/assets/images/life-viz/grid/grid-dataviz-development.png';
	import StudyWorkImageViz from '$lib/assets/images/life-viz/study-work-viz.png';
	import ArtLearningImageViz from '$lib/assets/images/life-viz/art-learning-viz.png';
	import DatavizLearningImageViz from '$lib/assets/images/life-viz/dataviz-viz.png';
	import DatavizDevelopmentImageViz from '$lib/assets/images/life-viz/dataviz-development-viz.png';
	import CareerBackground from '$lib/assets/images/life-viz/career-layer-bg.png';

	import { scrollerParams } from '$lib/utils/stores';

	export let layerConfig = [
		{
			src: StudyWorkImage,
			chartSrc: StudyWorkImageViz,
			order: 1,
			position: { rowStart: 1, rowEnd: 6, colStart: 1, colEnd: 16 },
			speed: 0.25
		},
		{
			src: ArtLearningImage,
			chartSrc: ArtLearningImageViz,
			order: 2,
			position: { rowStart: 0, rowEnd: 1, colStart: 10, colEnd: 30 },
			speed: 0.3
		},
		{
			src: DatavizLearningImage,
			chartSrc: DatavizLearningImageViz,
			order: 3,
			position: { rowStart: 1, rowEnd: 2, colStart: 0, colEnd: 20 },
			speed: 0.35
		},
		{
			src: DatavizDevelopmentImage,
			chartSrc: DatavizDevelopmentImageViz,
			order: 4,
			position: { rowStart: 1, rowEnd: 2, colStart: 10, colEnd: 30 },
			speed: 0.3
		}
	];
	export const cardIndex = 0;
	export const toggleChartState = () => {
		if (currentState === 'art') {
			timeline.reverse();
			currentState = 'viz';
		} else {
			timeline.restart();
			currentState = 'art';
		}
	};

	let timeline;
	let currentState = 'art';

	function calculateYTranslate(scrollerParams, speed) {
		let OFFSET = 0.3;

		if (scrollerParams.index !== cardIndex) {
			return (OFFSET - 1) * speed * -100;
		}

		return (OFFSET - scrollerParams.offset) * speed * -100;
	}

	function openingAnimation(sceneContainerElement) {
		timeline = gsap.timeline();

		const layers = Array.from(sceneContainerElement.querySelectorAll('.layer'));
		// for each layer create a timeline and add it to the main timeline
		layers.reverse().forEach((layer, index) => {
			const layerTimeline = gsap.timeline();

			let childChartImage = layer.querySelector('.chart-image');
			let childArtImage = layer.querySelector('.art-image');

			layerTimeline.to(childChartImage, {
				opacity: 0,
				scale: 0.96,
				duration: 0.3,
				ease: 'power2.inOut'
			});

			layerTimeline.to(
				childArtImage,
				{
					opacity: 1,
					duration: 0.35,
					ease: 'power2.inOut'
				},
				'-=0.25'
			);

			layerTimeline.from(
				childArtImage,
				{
					scale: 0.96,
					duration: 0.5,
					ease: 'bounce.out'
				},
				'-=0.25'
			);

			let startTime = 0.6 + (index * 0.5 * (20 - index)) / 20;
			timeline.add(layerTimeline, startTime);
		});

		return () => {
			timeline.kill();
		};
	}
</script>

<div
	class="scene-container relative grid aspect-458/233 h-full w-full gap-0 overflow-hidden bg-palette-yellow-muted"
	use:openingAnimation
>
	{#each layerConfig as { src, chartSrc, order, position, speed }, i}
		<div
			class="layer relative z-(--order) flex h-full w-full min-h-0 min-w-0 items-center justify-center"
			style:grid-row="{position.rowStart + 1} / {position.rowEnd + 1}"
			style:grid-column="{position.colStart + 1} / {position.colEnd + 1}"
			style="
				--order: {order};
				--yTranslate: {calculateYTranslate($scrollerParams, speed)}%;
			"
		>
			<img
				class="art-image h-full w-full max-w-full max-h-full object-contain opacity-0"
				{src}
				alt="Layer {i + 1}"
			/>
			<!-- <img
				class="chart-image absolute top-0 left-0 z-1 h-full w-full object-contain"
				src={chartSrc}
				alt="Layer {i + 1}"
			/> -->
		</div>
	{/each}

	<!-- <div class="test bg-white" style:grid-row="2 / 10" style:grid-column="2 / 29">
		<p>SOME CONTENT</p>
	</div> -->
</div>

<style>
	.scene-container {
		display: grid;
		grid-template-columns: repeat(32, minmax(0, 1fr));
		grid-template-rows: repeat(10, minmax(0, 1fr));
	}

	.layer {
		transform: translateY(var(--yTranslate));
	}
</style>
