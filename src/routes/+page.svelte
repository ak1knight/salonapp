<svelte:head>
	<title>Studio Salon - Modern Hair Styling</title>
	<meta name="description" content="Your destination for chic, trendy hair styling. Book your appointment today for cuts, color, and styling." />
</svelte:head>

<!-- Hero Section -->
<section class="relative min-h-[90vh] flex items-center justify-center bg-gradient-to-br from-[var(--color-blush-light)] via-[var(--color-lavender-light)] to-[var(--color-sage-light)]">
	<div class="absolute inset-0 bg-[url('/hero-pattern.svg')] opacity-10"></div>
	<div class="relative z-10 mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold leading-tight text-[var(--color-charcoal)] sm:text-6xl lg:text-7xl">
			Your Hair,<br />
			<span class="bg-gradient-to-r from-[var(--color-blush-dark)] to-[var(--color-lavender-dark)] bg-clip-text text-transparent">
				Reimagined
			</span>
		</h1>
		<p class="mt-6 text-lg text-[var(--color-charcoal)] sm:text-xl">
			Modern styling. Personalized care. Trendsetting looks.
		</p>
		<div class="mt-10 flex flex-col gap-4 sm:flex-row sm:justify-center">
			<a 
				href="/book" 
				class="rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
			>
				Book Your Appointment
			</a>
			<a 
				href="/services" 
				class="rounded-full border-2 border-[var(--color-charcoal)] bg-white px-8 py-4 text-lg font-semibold text-[var(--color-charcoal)] hover:bg-[var(--color-charcoal)] hover:text-white transition-all"
			>
				View Services
			</a>
		</div>
	</div>
	<!-- Scroll indicator -->
	<div class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce">
		<svg class="h-8 w-8 text-[var(--color-charcoal)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
			<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
		</svg>
	</div>
</section>

<!-- Services Overview -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-16">
			<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] sm:text-5xl">
				Our Services
			</h2>
			<p class="mt-4 text-lg text-gray-600">
				From classic cuts to bold transformations
			</p>
		</div>
		
		<div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
			<!-- Haircuts -->
			<div class="group rounded-3xl bg-gradient-to-br from-[var(--color-blush-light)] to-white p-8 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2">
				<div class="text-4xl mb-4">✂️</div>
				<h3 class="font-display text-2xl font-semibold text-[var(--color-charcoal)] mb-3">Haircuts</h3>
				<p class="text-gray-600 mb-4">Precision cuts tailored to your unique style and face shape.</p>
				<a href="/services#haircuts" class="text-[var(--color-blush-dark)] font-semibold hover:underline">
					Learn more →
				</a>
			</div>

			<!-- Color Services -->
			<div class="group rounded-3xl bg-gradient-to-br from-[var(--color-lavender-light)] to-white p-8 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2">
				<div class="text-4xl mb-4">🎨</div>
				<h3 class="font-display text-2xl font-semibold text-[var(--color-charcoal)] mb-3">Color</h3>
				<p class="text-gray-600 mb-4">Balayage, highlights, and full color with premium products.</p>
				<a href="/services#color" class="text-[var(--color-lavender-dark)] font-semibold hover:underline">
					Learn more →
				</a>
			</div>

			<!-- Styling -->
			<div class="group rounded-3xl bg-gradient-to-br from-[var(--color-sage-light)] to-white p-8 shadow-lg hover:shadow-xl transition-all hover:-translate-y-2">
				<div class="text-4xl mb-4">✨</div>
				<h3 class="font-display text-2xl font-semibold text-[var(--color-charcoal)] mb-3">Styling</h3>
				<p class="text-gray-600 mb-4">Blowouts and special occasion styling for any event.</p>
				<a href="/services#styling" class="text-[var(--color-sage-dark)] font-semibold hover:underline">
					Learn more →
				</a>
			</div>
		</div>
	</div>
</section>

<!-- Social Proof / Gallery Preview -->
<section class="py-20 bg-gradient-to-br from-[var(--color-charcoal)] to-gray-800 text-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-16">
			<h2 class="font-display text-4xl font-bold sm:text-5xl">
				Recent Transformations
			</h2>
			<p class="mt-4 text-lg text-gray-300">
				See what we've been creating
			</p>
		</div>
		
		<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
			{#each Array(6) as _, i}
				<div class="aspect-square rounded-2xl bg-gradient-to-br from-[var(--color-blush)]/20 to-[var(--color-lavender)]/20 flex items-center justify-center">
					<span class="text-6xl opacity-50">📸</span>
				</div>
			{/each}
		</div>
		
		<div class="text-center mt-12">
			<a 
				href="/gallery" 
				class="inline-block rounded-full border-2 border-white bg-transparent px-8 py-3 text-lg font-semibold text-white hover:bg-white hover:text-[var(--color-charcoal)] transition-all"
			>
				View Full Gallery
			</a>
		</div>
	</div>
</section>

<!-- About Preview -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
			<div class="aspect-[4/5] rounded-3xl bg-gradient-to-br from-[var(--color-blush-light)] to-[var(--color-sage-light)] flex items-center justify-center">
				<span class="text-8xl">👤</span>
			</div>
			<div>
				<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] sm:text-5xl mb-6">
					Meet Your Stylist
				</h2>
				<p class="text-lg text-gray-600 mb-4">
					With over 10 years of experience and a passion for creating stunning, wearable styles, our expert stylist brings creativity and precision to every appointment.
				</p>
				<p class="text-lg text-gray-600 mb-8">
					Specializing in modern techniques and staying ahead of trends, we're committed to helping you look and feel your absolute best.
				</p>
				<a 
					href="/about" 
					class="inline-block rounded-full bg-[var(--color-charcoal)] px-8 py-3 text-lg font-semibold text-white hover:bg-[var(--color-blush-dark)] transition-all"
				>
					Learn More About Us
				</a>
			</div>
		</div>
	</div>
</section>

<!-- Contact CTA -->
<section class="py-20 bg-gradient-to-br from-[var(--color-blush-light)] via-[var(--color-lavender-light)] to-[var(--color-sage-light)]">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] sm:text-5xl mb-6">
			Ready to Transform Your Look?
		</h2>
		<p class="text-lg text-gray-700 mb-8">
			Book your appointment today or reach out with any questions.
		</p>
		<div class="flex flex-col gap-4 sm:flex-row sm:justify-center">
			<a 
				href="/book" 
				class="rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
			>
				Book Now
			</a>
			<a 
				href="/contact" 
				class="rounded-full border-2 border-[var(--color-charcoal)] bg-white px-8 py-4 text-lg font-semibold text-[var(--color-charcoal)] hover:bg-[var(--color-charcoal)] hover:text-white transition-all"
			>
				Contact Us
			</a>
		</div>
		
		<!-- Location info -->
		<div class="mt-12 text-[var(--color-charcoal)]">
			<p class="font-semibold">📍 123 Main Street</p>
			<p class="mt-2">📞 (555) 123-4567</p>
			<div class="mt-4 flex justify-center gap-6">
				<a href="https://instagram.com" target="_blank" rel="noopener" class="hover:text-[var(--color-blush-dark)] transition-colors">
					Instagram
				</a>
				<a href="https://facebook.com" target="_blank" rel="noopener" class="hover:text-[var(--color-blush-dark)] transition-colors">
					Facebook
				</a>
			</div>
		</div>
	</div>
</section>
