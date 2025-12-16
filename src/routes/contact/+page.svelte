<script lang="ts">
	let formState = $state({
		name: '',
		email: '',
		phone: '',
		service: '',
		message: ''
	});
	
	let isSubmitting = $state(false);
	let submitStatus = $state<'idle' | 'success' | 'error'>('idle');
	
	async function handleSubmit(e: Event) {
		e.preventDefault();
		isSubmitting = true;
		
		// Simulate form submission - in production, integrate with EmailJS or Formspree
		await new Promise(resolve => setTimeout(resolve, 1500));
		
		// For now, just log the form data
		console.log('Form submitted:', formState);
		
		submitStatus = 'success';
		isSubmitting = false;
		
		// Reset form
		formState = {
			name: '',
			email: '',
			phone: '',
			service: '',
			message: ''
		};
		
		// Reset status after 5 seconds
		setTimeout(() => {
			submitStatus = 'idle';
		}, 5000);
	}
</script>

<svelte:head>
	<title>Contact - Studio Salon</title>
	<meta name="description" content="Get in touch with Studio Salon. Book an appointment, ask questions, or visit us at our location." />
</svelte:head>

<!-- Hero Section -->
<section class="bg-gradient-to-br from-[var(--color-lavender-light)] to-[var(--color-blush-light)] py-20">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold text-[var(--color-charcoal)] sm:text-6xl">
			Get in Touch
		</h1>
		<p class="mt-6 text-lg text-gray-700">
			We'd love to hear from you
		</p>
	</div>
</section>

<!-- Contact Content -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16">
			<!-- Contact Form -->
			<div>
				<h2 class="font-display text-3xl font-bold text-[var(--color-charcoal)] mb-6">
					Send us a Message
				</h2>
				<p class="text-gray-600 mb-8">
					Have a question? Want to book an appointment? Fill out the form below and we'll get back to you as soon as possible.
				</p>
				
				<form onsubmit={handleSubmit} class="space-y-6">
					<div>
						<label for="name" class="block text-sm font-medium text-[var(--color-charcoal)] mb-2">
							Name <span class="text-red-500">*</span>
						</label>
						<input
							type="text"
							id="name"
							required
							bind:value={formState.name}
							class="w-full rounded-xl border-gray-300 px-4 py-3 focus:border-[var(--color-blush-dark)] focus:ring-[var(--color-blush-dark)] transition-colors"
							placeholder="Your name"
						/>
					</div>
					
					<div>
						<label for="email" class="block text-sm font-medium text-[var(--color-charcoal)] mb-2">
							Email <span class="text-red-500">*</span>
						</label>
						<input
							type="email"
							id="email"
							required
							bind:value={formState.email}
							class="w-full rounded-xl border-gray-300 px-4 py-3 focus:border-[var(--color-blush-dark)] focus:ring-[var(--color-blush-dark)] transition-colors"
							placeholder="your@email.com"
						/>
					</div>
					
					<div>
						<label for="phone" class="block text-sm font-medium text-[var(--color-charcoal)] mb-2">
							Phone
						</label>
						<input
							type="tel"
							id="phone"
							bind:value={formState.phone}
							class="w-full rounded-xl border-gray-300 px-4 py-3 focus:border-[var(--color-blush-dark)] focus:ring-[var(--color-blush-dark)] transition-colors"
							placeholder="(555) 123-4567"
						/>
					</div>
					
					<div>
						<label for="service" class="block text-sm font-medium text-[var(--color-charcoal)] mb-2">
							Service Interested In
						</label>
						<select
							id="service"
							bind:value={formState.service}
							class="w-full rounded-xl border-gray-300 px-4 py-3 focus:border-[var(--color-blush-dark)] focus:ring-[var(--color-blush-dark)] transition-colors"
						>
							<option value="">Select a service</option>
							<option value="haircut">Haircut</option>
							<option value="color">Color Service</option>
							<option value="highlights">Highlights/Balayage</option>
							<option value="styling">Styling</option>
							<option value="treatment">Treatment</option>
							<option value="consultation">Consultation</option>
							<option value="other">Other</option>
						</select>
					</div>
					
					<div>
						<label for="message" class="block text-sm font-medium text-[var(--color-charcoal)] mb-2">
							Message <span class="text-red-500">*</span>
						</label>
						<textarea
							id="message"
							required
							bind:value={formState.message}
							rows="5"
							class="w-full rounded-xl border-gray-300 px-4 py-3 focus:border-[var(--color-blush-dark)] focus:ring-[var(--color-blush-dark)] transition-colors resize-none"
							placeholder="Tell us about your hair goals..."
						></textarea>
					</div>
					
					{#if submitStatus === 'success'}
						<div class="rounded-xl bg-green-50 border border-green-200 p-4">
							<p class="text-green-800 font-medium">✓ Message sent successfully! We'll be in touch soon.</p>
						</div>
					{/if}
					
					{#if submitStatus === 'error'}
						<div class="rounded-xl bg-red-50 border border-red-200 p-4">
							<p class="text-red-800 font-medium">✗ Something went wrong. Please try again.</p>
						</div>
					{/if}
					
					<button
						type="submit"
						disabled={isSubmitting}
						class="w-full rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:scale-100"
					>
						{isSubmitting ? 'Sending...' : 'Send Message'}
					</button>
				</form>
			</div>
			
			<!-- Contact Information -->
			<div>
				<h2 class="font-display text-3xl font-bold text-[var(--color-charcoal)] mb-6">
					Visit Us
				</h2>
				
				<!-- Contact Details -->
				<div class="space-y-6 mb-8">
					<div class="flex items-start gap-4">
						<div class="rounded-full bg-[var(--color-blush-light)] p-3">
							<svg class="h-6 w-6 text-[var(--color-charcoal)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
							</svg>
						</div>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)] mb-1">Address</p>
							<p class="text-gray-600">123 Main Street<br />Suite 200<br />Your City, ST 12345</p>
						</div>
					</div>
					
					<div class="flex items-start gap-4">
						<div class="rounded-full bg-[var(--color-lavender-light)] p-3">
							<svg class="h-6 w-6 text-[var(--color-charcoal)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
							</svg>
						</div>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)] mb-1">Phone</p>
							<a href="tel:+15551234567" class="text-gray-600 hover:text-[var(--color-blush-dark)] transition-colors">(555) 123-4567</a>
						</div>
					</div>
					
					<div class="flex items-start gap-4">
						<div class="rounded-full bg-[var(--color-sage-light)] p-3">
							<svg class="h-6 w-6 text-[var(--color-charcoal)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
							</svg>
						</div>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)] mb-1">Email</p>
							<a href="mailto:hello@studiosalone.com" class="text-gray-600 hover:text-[var(--color-blush-dark)] transition-colors">hello@studiosalone.com</a>
						</div>
					</div>
					
					<div class="flex items-start gap-4">
						<div class="rounded-full bg-[var(--color-blush-light)] p-3">
							<svg class="h-6 w-6 text-[var(--color-charcoal)]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
							</svg>
						</div>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)] mb-1">Hours</p>
							<p class="text-gray-600">
								Tuesday - Saturday: 9:00 AM - 7:00 PM<br />
								Sunday - Monday: Closed
							</p>
						</div>
					</div>
				</div>
				
				<!-- Social Links -->
				<div class="mb-8">
					<p class="font-semibold text-[var(--color-charcoal)] mb-4">Follow Us</p>
					<div class="flex gap-4">
						<a 
							href="https://instagram.com" 
							target="_blank" 
							rel="noopener"
							class="rounded-full bg-[var(--color-charcoal)] p-3 text-white hover:bg-[var(--color-blush-dark)] transition-all hover:scale-110"
							aria-label="Instagram"
						>
							<svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
								<path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
							</svg>
						</a>
						<a 
							href="https://facebook.com" 
							target="_blank" 
							rel="noopener"
							class="rounded-full bg-[var(--color-charcoal)] p-3 text-white hover:bg-[var(--color-blush-dark)] transition-all hover:scale-110"
							aria-label="Facebook"
						>
							<svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
								<path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/>
							</svg>
						</a>
					</div>
				</div>
				
				<!-- Map Placeholder -->
				<div class="rounded-2xl bg-gradient-to-br from-[var(--color-sage-light)] to-[var(--color-blush-light)] aspect-[4/3] flex items-center justify-center shadow-lg">
					<div class="text-center">
						<p class="text-6xl mb-4">📍</p>
						<p class="text-gray-600 font-medium">Map integration coming soon</p>
						<a 
							href="https://maps.google.com" 
							target="_blank" 
							rel="noopener"
							class="mt-3 inline-block text-[var(--color-blush-dark)] hover:underline font-semibold"
						>
							Open in Google Maps →
						</a>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- CTA Section -->
<section class="py-20 bg-[var(--color-charcoal)] text-white">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h2 class="font-display text-4xl font-bold mb-6">
			Ready to Book?
		</h2>
		<p class="text-lg text-gray-300 mb-8">
			Skip the contact form and book your appointment directly
		</p>
		<a 
			href="/book" 
			class="inline-block rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
		>
			Book Now
		</a>
	</div>
</section>
