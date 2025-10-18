<script lang="ts">
	import { flyAndScale } from '$lib/utils';
	import Image from '@lucide/svelte/icons/image';
	import Unlink2 from '@lucide/svelte/icons/unlink-2';
	import { Popover, Separator, Toggle } from 'bits-ui';

	let width = $state(1024);
	let height = $state(768);
</script>

<div
	class="relative flex w-full max-w-3xl items-center justify-center rounded-lg border-2 border-muted bg-zinc-50 p-8 shadow-sm dark:bg-neutral-900/50"
>
	<div
		class="absolute -top-0.5 -left-0.5 rounded-tl-md rounded-br-md bg-foreground px-2 py-1 font-mono text-xs font-medium tracking-tighter text-background select-none"
	>
		Popover
	</div>
	<Popover.Root>
		<Popover.Trigger
			class="inline-flex h-10
	items-center justify-center rounded-input bg-dark px-[21px] text-[15px] font-medium whitespace-nowrap text-background shadow-mini transition-all select-none hover:cursor-pointer hover:bg-dark/95 active:scale-[0.98]"
		>
			Resize
		</Popover.Trigger>
		<Popover.Portal>
			<Popover.Content
				forceMount
				class="data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0 data-[state=closed]:zoom-out-95 data-[state=open]:zoom-in-95 data-[side=bottom]:slide-in-from-top-2 data-[side=left]:slide-in-from-right-2 data-[side=right]:slide-in-from-left-2 data-[side=top]:slide-in-from-bottom-2 z-30 w-full max-w-[328px] origin-(--bits-popover-content-transform-origin) rounded-[12px] border border-dark-10 bg-background p-4 shadow-popover"
				sideOffset={8}
			>
				{#snippet child({ wrapperProps, props, open })}
					{#if open}
						<div {...wrapperProps}>
							<div {...props} transition:flyAndScale>
								<div class="flex items-center">
									<div class="mr-3 flex size-12 items-center justify-center rounded-full bg-muted">
										<Image class="size-6" />
									</div>
									<div class="flex flex-col">
										<h4 class="text-[17px] leading-5 font-semibold tracking-[-0.01em]">
											Resize image
										</h4>
										<p class="text-sm font-medium text-muted-foreground">
											Resize your photos easily
										</p>
									</div>
								</div>
								<Separator.Root class="-mx-4 mt-[17px] mb-6 block h-px bg-dark-10" />
								<div class="flex items-center pb-2">
									<div class="mr-2 flex items-center">
										<div class="relative mr-2">
											<span class="sr-only">Width</span>
											<span
												aria-hidden="true"
												class="absolute top-4 left-5 text-xxs text-muted-foreground">W</span
											>
											<input
												type="number"
												class="h-input w-[119px] rounded-10px border border-border-input bg-background pr-2 pl-10 text-base text-foreground sm:text-sm"
												bind:value={width}
											/>
										</div>
										<div class="relative">
											<span class="sr-only">Height</span>
											<span
												aria-hidden="true"
												class="absolute top-4 left-5 text-xxs text-muted-foreground">H</span
											>
											<input
												type="number"
												class="h-input w-[119px] rounded-10px border border-border-input bg-background pr-2 pl-10 text-base text-foreground sm:text-sm"
												bind:value={height}
											/>
										</div>
									</div>
									<Toggle.Root
										aria-label="toggle constrain portions"
										class="inline-flex size-10 items-center justify-center rounded-[9px] bg-background transition-all hover:bg-muted active:scale-[0.98] data-[state=on]:bg-muted"
									>
										<Unlink2 class="size-6" />
									</Toggle.Root>
								</div>
							</div>
						</div>
					{/if}
				{/snippet}
			</Popover.Content>
		</Popover.Portal>
	</Popover.Root>
</div>
