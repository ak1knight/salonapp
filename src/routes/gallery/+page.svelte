<script lang="ts">
	let selectedFilter = $state('all');
	
	const filters = ['all', 'haircuts', 'color', 'styling'];
	
	// Placeholder gallery items - in production, these would come from a CMS or database
	const galleryItems = Array(12).fill(null).map((_, i) => ({
		id: i + 1,
		category: filters[Math.floor(Math.random() * (filters.length - 1)) + 1],
		alt: `Hair transformation ${i + 1}`
	}));
	
	$effect(() => {
		// Filter logic would go here in production
		console.log('Filter changed to:', selectedFilter);
	});
</script>

<svelte:head>
	<title>Gallery - Studio Salon</title>
	<meta name="description" content="Browse our portfolio of beautiful hair transformations. See our work on cuts, color, and styling." />
</svelte:head>

<!-- Hero Section -->
<section class="bg-gradient-to-br from-[var(--color-sage-light)] to-[var(--color-lavender-light)] py-20">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold text-[var(--color-charcoal)] sm:text-6xl">
			Our Work
		</h1>
		<p class="mt-6 text-lg text-gray-700">
			Every style tells a story
		</p>
	</div>
</section>

<!-- Filter Tabs -->
<section class="sticky top-16 z-40 bg-white/90 backdrop-blur-md border-b border-gray-200 py-6">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="flex flex-wrap justify-center gap-4">
			<button
				onclick={() => selectedFilter = 'all'}
				class="rounded-full px-6 py-2 text-sm font-semibold transition-all {selectedFilter === 'all' 
					? 'bg-[var(--color-charcoal)] text-white shadow-lg' 
					: 'bg-gray-100 text-[var(--color-charcoal)] hover:bg-gray-200'}"
			>
				All
			</button>
			<button
				onclick={() => selectedFilter = 'haircuts'}
				class="rounded-full px-6 py-2 text-sm font-semibold transition-all {selectedFilter === 'haircuts' 
					? 'bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] text-white shadow-lg' 
					: 'bg-gray-100 text-[var(--color-charcoal)] hover:bg-gray-200'}"
			>
				Haircuts
			</button>
			<button
				onclick={() => selectedFilter = 'color'}
				class="rounded-full px-6 py-2 text-sm font-semibold transition-all {selectedFilter === 'color' 
					? 'bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] text-white shadow-lg' 
					: 'bg-gray-100 text-[var(--color-charcoal)] hover:bg-gray-200'}"
			>
				Color
			</button>
			<button
				onclick={() => selectedFilter = 'styling'}
				class="rounded-full px-6 py-2 text-sm font-semibold transition-all {selectedFilter === 'styling' 
					? 'bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] text-white shadow-lg' 
					: 'bg-gray-100 text-[var(--color-charcoal)] hover:bg-gray-200'}"
			>
				Styling
			</button>
		</div>
	</div>
</section>

<!-- Gallery Grid -->
<section class="py-12 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
			{#each galleryItems as item}
				{#if selectedFilter === 'all' || item.category === selectedFilter}
					<div class="group relative aspect-[3/4] overflow-hidden rounded-2xl bg-gradient-to-br from-[var(--color-blush-light)] to-[var(--color-lavender-light)] shadow-lg hover:shadow-2xl transition-all hover:-translate-y-1 cursor-pointer">
						<!-- Placeholder - in production, use <img> with actual photos -->
						<div class="flex h-full items-center justify-center">
							<span class="text-7xl opacity-50">
								{#if item.category === 'haircuts'}✂️
								{:else if item.category === 'color'}🎨
								{:else if item.category === 'styling'}✨
								{:else}📸{/if}
							</span>
						</div>
						
						<!-- Hover overlay -->
						<div class="absolute inset-0 bg-gradient-to-t from-[var(--color-charcoal)]/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
							<div class="text-white">
								<p class="font-semibold text-lg capitalize">{item.category}</p>
								<p class="text-sm">View transformation</p>
							</div>
						</div>
					</div>
				{/if}
			{/each}
		</div>
		
		<!-- Empty state -->
		{#if galleryItems.filter(item => selectedFilter === 'all' || item.category === selectedFilter).length === 0}
			<div class="text-center py-20">
				<p class="text-xl text-gray-500">No images in this category yet.</p>
			</div>
		{/if}
	</div>
</section>

<!-- Instagram CTA -->
<section class="py-20 bg-gradient-to-br from-[var(--color-blush-light)] via-[var(--color-lavender-light)] to-[var(--color-sage-light)]">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
			See More on Instagram
		</h2>
		<p class="text-lg text-gray-700 mb-8">
			Follow us for daily inspiration, styling tips, and behind-the-scenes content
		</p>
		<div class="flex flex-col gap-4 sm:flex-row sm:justify-center">
			<a 
				href="https://instagram.com" 
				target="_blank"
				rel="noopener"
				class="inline-flex items-center justify-center gap-2 rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
			>
				<svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
					<path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
				</svg>
				Follow @studiosalon
			</a>
			<a 
				href="/book" 
				class="rounded-full border-2 border-[var(--color-charcoal)] bg-white px-8 py-4 text-lg font-semibold text-[var(--color-charcoal)] hover:bg-[var(--color-charcoal)] hover:text-white transition-all"
			>
				Book Your Transformation
			</a>
		</div>
	</div>
</section>
