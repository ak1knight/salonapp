

<svelte:head>
	<title>Book Appointment - Studio Salon</title>
	<meta name="description" content="Book your hair appointment at Studio Salon. Easy online booking for all services." />
</svelte:head>

<!-- Hero Section -->
<section class="bg-gradient-to-br from-[var(--color-blush-light)] via-[var(--color-lavender-light)] to-[var(--color-sage-light)] py-20">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold text-[var(--color-charcoal)] sm:text-6xl">
			Book Your Appointment
		</h1>
		<p class="mt-6 text-lg text-gray-700">
			Select a time that works for you
		</p>
	</div>
</section>

<!-- Booking Content -->
<section class="py-20 bg-white">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<!-- What to Expect -->
		<div class="mb-12 rounded-2xl bg-gray-50 p-8">
			<h2 class="font-display text-2xl font-bold text-[var(--color-charcoal)] mb-6">
				What to Expect
			</h2>
			<ul class="space-y-3 text-gray-600">
				<li class="flex items-start gap-3">
					<span class="text-xl">✓</span>
					<span>Complimentary consultation to discuss your hair goals</span>
				</li>
				<li class="flex items-start gap-3">
					<span class="text-xl">✓</span>
					<span>Professional service using premium products</span>
				</li>
				<li class="flex items-start gap-3">
					<span class="text-xl">✓</span>
					<span>Personalized styling recommendations</span>
				</li>
				<li class="flex items-start gap-3">
					<span class="text-xl">✓</span>
					<span>Relaxing, welcoming studio environment</span>
				</li>
			</ul>
		</div>
		
		
		<!-- Cal.com Booking Widget -->
		<div class="rounded-3xl bg-white p-4 shadow-2xl border-2 border-gray-100">
			<iframe 
				src="https://cal.com/alex-knight-dwybzq"
				class="w-full rounded-2xl"
				style="min-height:700px;border:0"
				title="Book an appointment"
			></iframe>
		</div>
		
		
		<!-- Cancellation Policy -->
		<div class="mt-12 rounded-2xl border-2 border-gray-200 p-8">
			<h3 class="font-display text-xl font-bold text-[var(--color-charcoal)] mb-4">
				Cancellation Policy
			</h3>
			<p class="text-gray-600 mb-4">
				We understand that schedules change. Please provide at least 24 hours notice if you need to cancel or reschedule your appointment.
			</p>
			<p class="text-gray-600">
				Late cancellations or no-shows may be subject to a cancellation fee. Thank you for your understanding!
			</p>
		</div>
	</div>
</section>
