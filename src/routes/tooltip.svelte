<script lang="ts">
	import { flyAndScale } from '$lib/utils';
	import WandSparkles from '@lucide/svelte/icons/wand-sparkles';
	import { Tooltip } from 'bits-ui';
</script>

<div
	class="relative flex w-full max-w-3xl items-center justify-center rounded-lg border-2 border-muted bg-zinc-50 p-8 shadow-sm dark:bg-neutral-900/50"
>
	<div
		class="absolute -top-0.5 -left-0.5 rounded-tl-md rounded-br-md bg-foreground px-2 py-1 font-mono text-xs font-medium tracking-tighter text-background select-none"
	>
		Tooltip
	</div>
	<Tooltip.Provider>
		<Tooltip.Root delayDuration={200}>
			<Tooltip.Trigger
				class="inline-flex size-10 items-center justify-center rounded-full
		border border-border-input bg-background-alt shadow-btn ring-dark ring-offset-background hover:bg-muted focus-visible:ring-2 focus-visible:ring-dark focus-visible:ring-offset-2 focus-visible:ring-offset-background focus-visible:outline-hidden"
			>
				<WandSparkles class="size-5" />
			</Tooltip.Trigger>
			<Tooltip.Content sideOffset={8} forceMount>
				{#snippet child({ wrapperProps, props, open })}
					{#if open}
						<div {...wrapperProps}>
							<div {...props} transition:flyAndScale={{ duration: 300 }}>
								<div
									class="z-0 flex items-center justify-center rounded-input border border-dark-10 bg-background p-3 text-sm font-medium shadow-popover outline-hidden"
								>
									Make some magic!
								</div>
							</div>
						</div>
					{/if}
				{/snippet}
			</Tooltip.Content>
		</Tooltip.Root>
	</Tooltip.Provider>
</div>
