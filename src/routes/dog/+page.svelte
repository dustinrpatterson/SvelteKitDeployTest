<script lang="ts">
	import { onMount } from 'svelte';

	// Reactive state variables
	let dogImageUrl: string | null = null;
	let loading: boolean = true;
	let error: string | null = null;
	let imageLoadError: boolean = false;

	// API data fetching functionality
	async function fetchDogImage() {
		try {
			loading = true;
			error = null;
			imageLoadError = false;

			const response = await fetch('https://random.dog/woof.json');

			if (!response.ok) {
				throw new Error(`HTTP error! status: ${response.status}`);
			}

			const data = await response.json();

			if (!data.url) {
				throw new Error('Invalid response format: missing url field');
			}

			dogImageUrl = data.url;
		} catch (err) {
			error = (err as Error).message || 'Failed to fetch dog image';
			dogImageUrl = null;
		} finally {
			loading = false;
		}
	}

	// Handle image loading errors
	function handleImageError() {
		imageLoadError = true;
		error = 'Failed to load image. The image may be corrupted or unavailable.';
	}

	// Retry function that resets all error states
	function retryFetch() {
		imageLoadError = false;
		fetchDogImage();
	}

	// Component lifecycle - call fetchDogImage when component mounts
	onMount(() => {
		fetchDogImage();
	});
</script>

<svelte:head>
	<title>Dog Page</title>
</svelte:head>

<main>
	<h1>Random Dog Images</h1>

	<div class="content">
		{#if loading}
			<div class="loading-container">
				<div class="spinner"></div>
				<p class="loading-text">Loading your random dog image...</p>
			</div>
		{:else if error}
			<div class="error-container">
				<p class="error">Error: {error}</p>
				<button on:click={retryFetch} class="retry-button">Try Again</button>
			</div>
		{:else if dogImageUrl && !imageLoadError}
			<div class="image-container">
				<img src={dogImageUrl} alt="Random dog" on:error={handleImageError} />
			</div>
		{:else if imageLoadError}
			<div class="fallback-container">
				<div class="fallback-icon">🐕</div>
				<p class="fallback-message">Oops! This dog image couldn't be loaded.</p>
				<p class="fallback-subtext">Don't worry, there are plenty more good dogs to see!</p>
				<button on:click={retryFetch} class="retry-button">Get Another Dog</button>
			</div>
		{:else}
			<div class="no-image-container">
				<p>No image available</p>
				<button on:click={retryFetch} class="retry-button">Try Again</button>
			</div>
		{/if}
	</div>
</main>

<style>
	/* Use CSS custom properties from the app theme */
	main {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
		max-width: var(--column-width, 42rem);
		margin: 0 auto;
		padding: 2rem 1rem;
		text-align: center;
		min-height: 60vh;
	}

	h1 {
		font-size: 2rem;
		color: var(--color-text);
		margin-bottom: 2rem;
		font-weight: 400;
		text-align: center;
	}

	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.5rem;
		width: 100%;
		max-width: 100%;
		justify-content: center;
	}

	/* Loading state styles */
	.loading-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.5rem;
		padding: 2rem;
	}

	.spinner {
		width: 48px;
		height: 48px;
		border: 4px solid rgba(255, 255, 255, 0.3);
		border-top: 4px solid var(--color-theme-1, #ff3e00);
		border-radius: 50%;
		animation: spin 1s linear infinite;
	}

	@keyframes spin {
		0% {
			transform: rotate(0deg);
		}
		100% {
			transform: rotate(360deg);
		}
	}

	.loading-text {
		font-size: 1.1rem;
		color: var(--color-text);
		margin: 0;
		opacity: 0.8;
	}

	/* Image container styles */
	.image-container {
		display: flex;
		justify-content: center;
		align-items: center;
		width: 100%;
		max-width: 100%;
	}

	img {
		max-width: 100%;
		max-height: 70vh;
		height: auto;
		border-radius: 8px;
		box-shadow:
			2px 2px 6px rgba(255, 255, 255, 0.25),
			0 4px 12px rgba(0, 0, 0, 0.15);
		transition: all 0.3s ease-in-out;
		background-color: rgba(255, 255, 255, 0.45);
	}

	img:hover {
		transform: scale(1.02);
		box-shadow:
			2px 2px 8px rgba(255, 255, 255, 0.3),
			0 6px 16px rgba(0, 0, 0, 0.2);
	}

	/* Error state styles */
	.error-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.5rem;
		padding: 2rem;
		background-color: rgba(255, 255, 255, 0.45);
		border-radius: 8px;
		box-shadow: 2px 2px 6px rgba(255, 255, 255, 0.25);
	}

	.error {
		color: var(--color-theme-1, #ff3e00);
		font-weight: 600;
		margin: 0;
		font-size: 1.1rem;
	}

	/* No image state styles */
	.no-image-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.5rem;
		padding: 2rem;
		background-color: rgba(255, 255, 255, 0.45);
		border-radius: 8px;
		box-shadow: 2px 2px 6px rgba(255, 255, 255, 0.25);
	}

	/* Fallback state styles for image load errors */
	.fallback-container {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.5rem;
		padding: 2.5rem;
		background-color: rgba(255, 255, 255, 0.6);
		border-radius: 12px;
		border: 2px dashed var(--color-theme-2, #4075a6);
		max-width: 28rem;
		box-shadow: 2px 2px 6px rgba(255, 255, 255, 0.25);
	}

	.fallback-icon {
		font-size: 4rem;
		margin-bottom: 0.5rem;
		opacity: 0.8;
	}

	.fallback-message {
		font-size: 1.3rem;
		font-weight: 600;
		color: var(--color-text);
		margin: 0;
		text-align: center;
		line-height: 1.4;
	}

	.fallback-subtext {
		font-size: 1rem;
		color: var(--color-text);
		margin: 0;
		text-align: center;
		opacity: 0.8;
		line-height: 1.5;
	}

	/* Button styles matching app theme */
	.retry-button {
		background-color: var(--color-theme-1, #ff3e00);
		color: white;
		border: none;
		padding: 0.75rem 1.5rem;
		border-radius: 6px;
		cursor: pointer;
		font-size: 1rem;
		font-weight: 600;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		transition: all 0.2s ease;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
	}

	.retry-button:hover {
		background-color: var(--color-theme-2, #4075a6);
		transform: translateY(-1px);
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
	}

	.retry-button:active {
		transform: translateY(0);
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
	}

	.retry-button:focus {
		outline: 2px solid var(--color-theme-1, #ff3e00);
		outline-offset: 2px;
	}

	p {
		font-size: 1.1rem;
		color: var(--color-text);
		line-height: 1.5;
		margin: 0;
	}

	/* Enhanced responsive design */
	@media (max-width: 720px) {
		main {
			padding: 1rem 0.5rem;
			min-height: 50vh;
		}

		h1 {
			font-size: 1.8rem;
			margin-bottom: 1.5rem;
		}

		.content {
			gap: 1rem;
		}

		img {
			max-height: 60vh;
			border-radius: 6px;
		}

		.fallback-container {
			padding: 2rem 1.5rem;
			max-width: 90%;
		}

		.fallback-message {
			font-size: 1.1rem;
		}

		.loading-container,
		.error-container,
		.no-image-container {
			padding: 1.5rem;
		}
	}

	@media (max-width: 480px) {
		main {
			padding: 0.5rem;
		}

		h1 {
			font-size: 1.6rem;
			margin-bottom: 1rem;
		}

		img {
			max-height: 50vh;
			border-radius: 4px;
		}

		.fallback-container {
			padding: 1.5rem 1rem;
			border-radius: 8px;
		}

		.fallback-icon {
			font-size: 3rem;
		}

		.retry-button {
			padding: 0.6rem 1.2rem;
			font-size: 0.9rem;
		}
	}

	/* High contrast mode support */
	@media (prefers-contrast: high) {
		.spinner {
			border-top-color: var(--color-text);
		}

		img {
			border: 2px solid var(--color-text);
		}

		.fallback-container {
			border-color: var(--color-text);
			background-color: rgba(255, 255, 255, 0.9);
		}
	}

	/* Reduced motion support */
	@media (prefers-reduced-motion: reduce) {
		.spinner {
			animation: none;
			border: 4px solid var(--color-theme-1, #ff3e00);
		}

		img {
			transition: none;
		}

		img:hover {
			transform: none;
		}

		.retry-button {
			transition: none;
		}

		.retry-button:hover {
			transform: none;
		}
	}
</style>
