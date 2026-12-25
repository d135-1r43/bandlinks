<script lang="ts">
	import '../app.css';
	import type { LayoutData } from '#lib/types.ts';
	import { getAssetUrl } from '#lib/utils.ts';

	interface Props {
		data: LayoutData;
		children?: import('svelte').Snippet;
	}

	let { data, children }: Props = $props();

	const faviconUrl = $derived(getAssetUrl(data.aggregator.favicon));
	const themeColor = $derived(data.aggregator.theme_color);
</script>

<svelte:head>
	<link rel="icon" href={faviconUrl} />
	<title>{data.aggregator.title}</title>
	<meta name="theme-color" content={themeColor} />
	<style>
		:root {
			--theme-color: {themeColor};
		}
	</style>
</svelte:head>

{@render children?.()}
