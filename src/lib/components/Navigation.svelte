<script lang="ts">
	let isMenuOpen = $state(false);

	function toggleMenu() {
		isMenuOpen = !isMenuOpen;
	}

	function closeMenu() {
		isMenuOpen = false;
	}
</script>

<nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-md shadow-sm">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="flex h-16 items-center justify-between">
			<!-- Logo/Studio Name -->
			<a href="/" class="font-display text-2xl font-bold text-[var(--color-charcoal)]">
				Studio Salon
			</a>

			<!-- Desktop Navigation -->
			<div class="hidden items-center space-x-8 md:flex">
				<a href="/" class="text-sm font-medium text-[var(--color-charcoal)] hover:text-[var(--color-blush-dark)] transition-colors">
					Home
				</a>
				<a href="/about" class="text-sm font-medium text-[var(--color-charcoal)] hover:text-[var(--color-blush-dark)] transition-colors">
					About
				</a>
				<a href="/services" class="text-sm font-medium text-[var(--color-charcoal)] hover:text-[var(--color-blush-dark)] transition-colors">
					Services
				</a>
				<a href="/gallery" class="text-sm font-medium text-[var(--color-charcoal)] hover:text-[var(--color-blush-dark)] transition-colors">
					Gallery
				</a>
				<a href="/contact" class="text-sm font-medium text-[var(--color-charcoal)] hover:text-[var(--color-blush-dark)] transition-colors">
					Contact
				</a>
				<a 
					href="/book" 
					class="rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-6 py-2 text-sm font-semibold text-white shadow-md hover:shadow-lg transition-all hover:scale-105"
				>
					Book Now
				</a>
			</div>

			<!-- Mobile menu button -->
			<button
				onclick={toggleMenu}
				class="md:hidden rounded-md p-2 text-[var(--color-charcoal)] hover:bg-gray-100 focus:outline-none"
				aria-label="Toggle menu"
			>
				{#if isMenuOpen}
					<svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
					</svg>
				{:else}
					<svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
					</svg>
				{/if}
			</button>
		</div>
	</div>

	<!-- Mobile menu overlay -->
	{#if isMenuOpen}
		<div class="fixed inset-0 top-16 bg-white md:hidden z-40">
			<div class="space-y-1 px-4 pb-3 pt-2">
				<a 
					href="/" 
					onclick={closeMenu}
					class="block rounded-lg px-3 py-2 text-base font-medium text-[var(--color-charcoal)] hover:bg-gray-100"
				>
					Home
				</a>
				<a 
					href="/about" 
					onclick={closeMenu}
					class="block rounded-lg px-3 py-2 text-base font-medium text-[var(--color-charcoal)] hover:bg-gray-100"
				>
					About
				</a>
				<a 
					href="/services" 
					onclick={closeMenu}
					class="block rounded-lg px-3 py-2 text-base font-medium text-[var(--color-charcoal)] hover:bg-gray-100"
				>
					Services
				</a>
				<a 
					href="/gallery" 
					onclick={closeMenu}
					class="block rounded-lg px-3 py-2 text-base font-medium text-[var(--color-charcoal)] hover:bg-gray-100"
				>
					Gallery
				</a>
				<a 
					href="/contact" 
					onclick={closeMenu}
					class="block rounded-lg px-3 py-2 text-base font-medium text-[var(--color-charcoal)] hover:bg-gray-100"
				>
					Contact
				</a>
				<a 
					href="/book" 
					onclick={closeMenu}
					class="block mt-4 rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-6 py-3 text-center text-base font-semibold text-white shadow-md"
				>
					Book Now
				</a>
			</div>
		</div>
	{/if}
</nav>
