<script>
	// A screenshot shown inside a laptop frame.
	// The frame's screen is transparent; the screenshot sits behind it, cropped from the top to fill the screen.
	import laptopFrame from '$lib/assets/mockups/laptop-frame.webp';

	/** screenshot to show on the laptop screen */
	export let src;
	/** describes the screenshot for screen readers */
	export let alt = '';
	/** which part of the screenshot stays visible when it's cropped to the 16:10 screen (CSS object-position) */
	export let position = 'top center';
</script>

<figure class="laptop">
	<img class="laptop__screen" {src} {alt} style:object-position={position} />
	<img class="laptop__frame" src={laptopFrame} alt="" aria-hidden="true" />
</figure>

<style>
	.laptop {
		position: relative;
		width: 100%;
		max-width: 900px;
		margin: 0 auto;
		/* frame image is 2000 x 1328 */
		aspect-ratio: 2000 / 1328;
	}

	.laptop__frame {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		pointer-events: none;
	}

	/* transparent screen area of the frame, measured from the image (246,193 to 1752,1134),
	   grown by a hair so the screenshot tucks under the bezel edge */
	.laptop__screen {
		position: absolute;
		left: 12.2%;
		top: 14.4%;
		width: 75.55%;
		height: 71.2%;
		object-fit: cover;
		background-color: #ffffff;
	}
</style>
