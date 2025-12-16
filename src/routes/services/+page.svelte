<svelte:head>
	<title>Services - Studio Salon</title>
	<meta name="description" content="Explore our full range of hair services including cuts, color, styling, and treatments. Premium quality at competitive prices." />
	
	<!-- Cal.com embed script -->
	<script type="text/javascript">
		(function (C, A, L) { let p = function (a, ar) { a.q.push(ar); }; let d = C.document; C.Cal = C.Cal || function () { let cal = C.Cal; let ar = arguments; if (!cal.loaded) { cal.ns = {}; cal.q = cal.q || []; d.head.appendChild(d.createElement("script")).src = A; cal.loaded = true; } if (ar[0] === L) { const api = function () { p(api, arguments); }; const namespace = ar[1]; api.q = api.q || []; if(typeof namespace === "string"){cal.ns[namespace] = cal.ns[namespace] || api;p(cal.ns[namespace], ar);p(cal, ["initNamespace", namespace]);} else p(cal, ar); return;} p(cal, ar); }; })(window, "https://app.cal.com/embed/embed.js", "init");
		Cal("init", "women-s-haircut", {origin:"https://app.cal.com"});
		Cal.ns["women-s-haircut"]("ui", {"hideEventTypeDetails":false,"layout":"month_view"});
	</script>
</svelte:head>

<!-- Hero Section -->
<section class="bg-gradient-to-br from-[var(--color-blush-light)] to-[var(--color-lavender-light)] py-20">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6 lg:px-8">
		<h1 class="font-display text-5xl font-bold text-[var(--color-charcoal)] sm:text-6xl">
			Our Services
		</h1>
		<p class="mt-6 text-lg text-gray-700">
			From everyday elegance to special occasion glamour
		</p>
	</div>
</section>

<!-- Haircuts -->
<section id="haircuts" class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
			<div class="order-2 lg:order-1">
				<div class="inline-block rounded-full bg-[var(--color-blush-light)] px-4 py-2 text-sm font-semibold text-[var(--color-charcoal)] mb-4">
					✂️ Haircuts
				</div>
				<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
					Precision Cuts
				</h2>
				<p class="text-lg text-gray-600 mb-6">
					Every cut is customized to complement your face shape, hair texture, and lifestyle. We take the time to understand your needs and deliver a style that's both beautiful and easy to maintain.
				</p>
				
				<div class="space-y-4 mb-8">
					<button 
						type="button"
						data-cal-link="alex-knight-dwybzq/women-s-haircut"
						data-cal-namespace="women-s-haircut"
						data-cal-config={{"layout":"month_view"}}
						class="w-full text-left flex justify-between items-center border-b border-gray-200 pb-3 cursor-pointer hover:bg-gray-50 transition-colors px-2"
					>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Women's Cut</p>
							<p class="text-sm text-gray-500">Includes wash, cut, and style · 60 min</p>
						</div>
						<div class="flex items-center gap-3">
							<p class="font-semibold text-[var(--color-charcoal)]">$75+</p>
							<span class="text-sm text-blush-dark font-semibold">Book →</span>
						</div>
					</button>
					<button 
						type="button"
						data-cal-link="alex-knight-dwybzq/men-s-haircut"
						data-cal-namespace="men-s-haircut"
						data-cal-config={{"layout":"month_view"}}
						class="w-full text-left flex justify-between items-center border-b border-gray-200 pb-3 cursor-pointer hover:bg-gray-50 transition-colors px-2"
					>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Men's Cut</p>
							<p class="text-sm text-gray-500">Includes wash, cut, and style · 45 min</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$45+</p>
					</button>
					<button 
						type="button"
						data-cal-link="alex-knight-dwybzq/bang-trim"
						data-cal-namespace="bang-trim"
						data-cal-config={{"layout":"month_view"}}
						class="w-full text-left flex justify-between items-center border-b border-gray-200 pb-3 cursor-pointer hover:bg-gray-50 transition-colors px-2"
					>
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Bang Trim</p>
							<p class="text-sm text-gray-500">Quick refresh · 15 min</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$15</p>
					</button>
				</div>
				
				<a 
					href="/book" 
					class="inline-block rounded-full bg-[var(--color-charcoal)] px-8 py-3 text-lg font-semibold text-white hover:bg-[var(--color-blush-dark)] transition-all"
				>
					Book a Haircut
				</a>
			</div>
			<div class="order-1 lg:order-2 aspect-square rounded-3xl bg-gradient-to-br from-[var(--color-blush-light)] to-[var(--color-sage-light)] flex items-center justify-center shadow-2xl">
				<span class="text-9xl">✂️</span>
			</div>
		</div>
	</div>
</section>

<!-- Color Services -->
<section id="color" class="py-20 bg-gray-50">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
			<div class="aspect-square rounded-3xl bg-gradient-to-br from-[var(--color-lavender-light)] to-[var(--color-blush-light)] flex items-center justify-center shadow-2xl">
				<span class="text-9xl">🎨</span>
			</div>
			<div>
				<div class="inline-block rounded-full bg-[var(--color-lavender-light)] px-4 py-2 text-sm font-semibold text-[var(--color-charcoal)] mb-4">
					🎨 Color Services
				</div>
				<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
					Beautiful Color
				</h2>
				<p class="text-lg text-gray-600 mb-6">
					Using premium, professional color products, we create dimensional, natural-looking color that enhances your natural beauty. From subtle highlights to bold transformations.
				</p>
				
				<div class="space-y-4 mb-8">
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Balayage/Highlights</p>
							<p class="text-sm text-gray-500">Hand-painted dimension · 2-3 hours</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$150+</p>
					</div>
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Full Color</p>
							<p class="text-sm text-gray-500">All-over color · 2 hours</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$120+</p>
					</div>
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Root Touch-Up</p>
							<p class="text-sm text-gray-500">Maintain your color · 1 hour</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$80+</p>
					</div>
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Color Correction</p>
							<p class="text-sm text-gray-500">Fix previous color · Consultation required</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$200+</p>
					</div>
				</div>
				
				<a 
					href="/book" 
					class="inline-block rounded-full bg-[var(--color-charcoal)] px-8 py-3 text-lg font-semibold text-white hover:bg-[var(--color-lavender-dark)] transition-all"
				>
					Book Color Service
				</a>
			</div>
		</div>
	</div>
</section>

<!-- Styling -->
<section id="styling" class="py-20 bg-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="grid gap-12 lg:grid-cols-2 lg:gap-16 items-center">
			<div class="order-2 lg:order-1">
				<div class="inline-block rounded-full bg-[var(--color-sage-light)] px-4 py-2 text-sm font-semibold text-[var(--color-charcoal)] mb-4">
					✨ Styling
				</div>
				<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
					Special Styling
				</h2>
				<p class="text-lg text-gray-600 mb-6">
					Whether you need a polished blowout for a meeting or an elegant updo for your wedding day, we create styles that last and make you feel amazing.
				</p>
				
				<div class="space-y-4 mb-8">
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Blowout</p>
							<p class="text-sm text-gray-500">Smooth and shiny · 45 min</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$55</p>
					</div>
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Special Occasion Style</p>
							<p class="text-sm text-gray-500">Updo or formal style · 1.5 hours</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$95+</p>
					</div>
					<div class="flex justify-between items-center border-b border-gray-200 pb-3">
						<div>
							<p class="font-semibold text-[var(--color-charcoal)]">Bridal Styling</p>
							<p class="text-sm text-gray-500">Trial + day-of · Consultation required</p>
						</div>
						<p class="font-semibold text-[var(--color-charcoal)]">$250+</p>
					</div>
				</div>
				
				<a 
					href="/book" 
					class="inline-block rounded-full bg-[var(--color-charcoal)] px-8 py-3 text-lg font-semibold text-white hover:bg-[var(--color-sage-dark)] transition-all"
				>
					Book Styling
				</a>
			</div>
			<div class="order-1 lg:order-2 aspect-square rounded-3xl bg-gradient-to-br from-[var(--color-sage-light)] to-[var(--color-lavender-light)] flex items-center justify-center shadow-2xl">
				<span class="text-9xl">✨</span>
			</div>
		</div>
	</div>
</section>

<!-- Treatments -->
<section id="treatments" class="py-20 bg-gray-50">
	<div class="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8">
		<div class="text-center mb-12">
			<div class="inline-block rounded-full bg-[var(--color-blush-light)] px-4 py-2 text-sm font-semibold text-[var(--color-charcoal)] mb-4">
				💆 Treatments
			</div>
			<h2 class="font-display text-4xl font-bold text-[var(--color-charcoal)] mb-6">
				Hair Treatments
			</h2>
			<p class="text-lg text-gray-600 max-w-2xl mx-auto mb-8">
				Restore and nourish your hair with our professional treatment services.
			</p>
		</div>
		
		<div class="space-y-4 max-w-3xl mx-auto mb-12">
			<div class="flex justify-between items-center bg-white rounded-2xl p-6 shadow-lg">
				<div>
					<p class="font-semibold text-[var(--color-charcoal)]">Deep Conditioning Treatment</p>
					<p class="text-sm text-gray-500">Intense hydration and repair · 30 min</p>
				</div>
				<p class="font-semibold text-[var(--color-charcoal)]">$45</p>
			</div>
			<div class="flex justify-between items-center bg-white rounded-2xl p-6 shadow-lg">
				<div>
					<p class="font-semibold text-[var(--color-charcoal)]">Keratin Treatment</p>
					<p class="text-sm text-gray-500">Smoothing and frizz control · 3 hours</p>
				</div>
				<p class="font-semibold text-[var(--color-charcoal)]">$300+</p>
			</div>
			<div class="flex justify-between items-center bg-white rounded-2xl p-6 shadow-lg">
				<div>
					<p class="font-semibold text-[var(--color-charcoal)]">Olaplex Treatment</p>
					<p class="text-sm text-gray-500">Bond repair and strengthening · 30 min</p>
				</div>
				<p class="font-semibold text-[var(--color-charcoal)]">$50</p>
			</div>
		</div>
		
		<div class="text-center">
			<a 
				href="/book" 
				class="inline-block rounded-full bg-gradient-to-r from-[var(--color-blush)] to-[var(--color-lavender)] px-8 py-4 text-lg font-semibold text-white shadow-xl hover:shadow-2xl transition-all hover:scale-105"
			>
				Book Your Service
			</a>
		</div>
	</div>
</section>

<!-- Policies -->
<section class="py-16 bg-white">
	<div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
		<h2 class="font-display text-3xl font-bold text-[var(--color-charcoal)] text-center mb-8">
			Booking Policies
		</h2>
		<div class="prose prose-lg max-w-none text-gray-600">
			<ul class="space-y-3">
				<li><strong>Consultation:</strong> A complimentary consultation is included with every color service to ensure we achieve your desired look.</li>
				<li><strong>Cancellation:</strong> Please provide 24 hours notice for cancellations. Late cancellations may incur a fee.</li>
				<li><strong>Deposit:</strong> A deposit may be required for color correction and bridal services.</li>
				<li><strong>First-time clients:</strong> Welcome! Please arrive 10 minutes early to complete a brief consultation form.</li>
			</ul>
		</div>
	</div>
</section>
