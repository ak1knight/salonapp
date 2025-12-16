<svelte:head>
	<title>About - Studio Salon</title>
	<meta name="description" content="Meet our expert stylist and learn about our passion for creating beautiful, wearable hairstyles." />
</svelte:head>

<!-- Hero Section -->
<section class="bg-gradient-to-br from-[var(--color-lavender-light)] to-[var(--color-blush-light)] py-20">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold text-[var(--color-charcoal)] sm:text-6xl">
			About Studio Salon
		</h1>
		<p class="mt-6 text-lg text-gray-700">
			Where creativity meets expertise
		</p>
	</div>
</section>

<!-- Stylist Bio -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
			<div class="aspect-[3/4] rounded-3xl bg-gradient-to-br from-[var(--color-blush-light)] to-[var(--color-sage-light)] flex items-center justify-center shadow-2xl">
				<span class="text-9xl">👤</span>
			</div>
			<div>
				<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
					Meet Sarah Johnson
				</h2>
				<p class="text-lg text-gray-600 mb-4">
					Hi! I'm Sarah, the founder and lead stylist at Studio Salon. With over 10 years of experience in the industry, I've had the privilege of helping hundreds of clients discover their perfect look.
				</p>
				<p class="text-lg text-gray-600 mb-4">
					My journey began at the prestigious Paul Mitchell Academy, where I fell in love with the artistry and transformation that hairstyling offers. Since then, I've continued to refine my craft through advanced training in color techniques, cutting methods, and the latest trends.
				</p>
				<p class="text-lg text-gray-600 mb-6">
					What I love most about my work is the personal connection I build with each client. Your hair is an extension of your personality, and I'm here to help you express it beautifully.
				</p>
				
				<div class="space-y-3">
					<div class="flex items-start gap-3">
						<span class="text-2xl">🎓</span>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Education</p>
							<p class="text-gray-600">Paul Mitchell Advanced Academy</p>
						</div>
					</div>
					<div class="flex items-start gap-3">
						<span class="text-2xl">✨</span>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Specialties</p>
							<p class="text-gray-600">Balayage, Precision Cuts, Color Correction</p>
						</div>
					</div>
					<div class="flex items-start gap-3">
						<span class="text-2xl">🏆</span>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Experience</p>
							<p class="text-gray-600">10+ Years Professional Styling</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- Studio Story -->
<section class="py-20 bg-gray-50">
	<div class="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-12">
			<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] sm:text-5xl mb-6">
				Our Story
			</h2>
			<p class="text-lg text-gray-600 max-w-3xl mx-auto">
				Studio Salon was born from a dream to create a welcoming, creative space where clients could feel truly heard and leave feeling confident and beautiful.
			</p>
		</div>
		
		<div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3 mb-12">
			<div class="rounded-2xl bg-white p-6 shadow-lg">
				<div class="text-4xl mb-4">💝</div>
				<h3 class="font-display text-xl font-semibold text-[var(--color-charcoal)] mb-3">Client-Focused</h3>
				<p class="text-gray-600">Every service is tailored to your unique needs, lifestyle, and personal style.</p>
			</div>
			
			<div class="rounded-2xl bg-white p-6 shadow-lg">
				<div class="text-4xl mb-4">🌿</div>
				<h3 class="font-display text-xl font-semibold text-[var(--color-charcoal)] mb-3">Sustainable</h3>
				<p class="text-gray-600">We use eco-friendly, cruelty-free products that are good for you and the planet.</p>
			</div>
			
			<div class="rounded-2xl bg-white p-6 shadow-lg">
				<div class="text-4xl mb-4">🎨</div>
				<h3 class="font-display text-xl font-semibold text-[var(--color-charcoal)] mb-3">Creative</h3>
				<p class="text-gray-600">From classic elegance to bold statements, we bring your vision to life.</p>
			</div>
		</div>
		
		<div class="text-center">
			<p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
				Whether you're looking for a subtle refresh or a complete transformation, Studio Salon is your destination for modern, personalized hair care.
			</p>
			<a 
				href="/book" 
				class="inline-block rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
			>
				Book Your Visit
			</a>
		</div>
	</div>
</section>

<!-- The Studio -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-12">
			<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] sm:text-5xl mb-6">
				The Studio
			</h2>
			<p class="text-lg text-gray-600 max-w-2xl mx-auto">
				A modern, welcoming space designed for your comfort and relaxation
			</p>
		</div>
		
		<div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
			{#each Array(6) as _, i}
				<div class="aspect-[4/3] rounded-2xl bg-gradient-to-br from-[var(--color-sage-light)] to-[var(--color-blush-light)] flex items-center justify-center shadow-lg">
					<span class="text-6xl opacity-50">🏠</span>
				</div>
			{/each}
		</div>
	</div>
</section>
