<script lang="ts">
	import { fly, fade } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';

	// ─ Tech Logos Mapping ──────────────────────────────────
	const techLogos: Record<string, string> = {
		Sveltekit: 'https://cdn.simpleicons.org/svelte/FF3E00',
		ReactNative: 'https://cdn.simpleicons.org/react/61DAFB',
		TypeScript: 'https://cdn.simpleicons.org/typescript/3178C6',
		'Tailwind CSS': 'https://cdn.simpleicons.org/tailwindcss/06B6D4',
		'Node.js': 'https://cdn.simpleicons.org/nodedotjs/339933',
		'Hono.js': 'https://cdn.simpleicons.org/hono/E36002',
		PostgreSQL: 'https://cdn.simpleicons.org/postgresql/336791',
		SQLite: 'https://cdn.simpleicons.org/sqlite/003B57',
		Python: 'https://cdn.simpleicons.org/python/3776AB',
		FastAPI: 'https://cdn.simpleicons.org/fastapi/009688',
		Svelte: 'https://cdn.simpleicons.org/svelte/FF3E00',
		Docker: 'https://cdn.simpleicons.org/docker/2496ED',
		Bun: 'https://cdn.simpleicons.org/bun/FBF0DF',
		Rust: 'https://cdn.simpleicons.org/rust/DE5C43',
		Drizzle: 'https://cdn.simpleicons.org/drizzle/22C55E',
		Nginx: 'https://cdn.simpleicons.org/nginx/009639',
		Cloudflare: 'https://cdn.simpleicons.org/cloudflare/F38020',
		React: 'https://cdn.simpleicons.org/react/61DAFB'
	};

	// ── Data ────────────────────────────────────────────────
	const name = 'Ravi Raj';
	const role = 'Software Engineer';
	const email = 'hello@raviraj.xyz';

	const skills = [
		{ name: 'TypeScript', url: 'https://cdn.simpleicons.org/typescript/3178C6' },
		{ name: 'Python', url: 'https://cdn.simpleicons.org/python/3776AB' },
		{ name: 'Rust', url: 'https://cdn.simpleicons.org/rust/DE5C43' },
		{ name: 'Node.js', url: 'https://cdn.simpleicons.org/nodedotjs/339933' },
		{ name: 'Bun', url: 'https://cdn.simpleicons.org/bun/FBF0DF' },
		{ name: 'ReactNative', url: 'https://cdn.simpleicons.org/react/61DAFB' },
		{ name: 'SvelteKit', url: 'https://cdn.simpleicons.org/svelte/FF3E00' },
		{ name: 'Tailwind CSS', url: 'https://cdn.simpleicons.org/tailwindcss/06B6D4' },
		{ name: 'Hono.js', url: 'https://cdn.simpleicons.org/hono/E36002' },
		{ name: 'FastAPI', url: 'https://cdn.simpleicons.org/fastapi/009688' },
		{ name: 'Drizzle', url: 'https://cdn.simpleicons.org/drizzle/22C55E' },
		{ name: 'PostgreSQL', url: 'https://cdn.simpleicons.org/postgresql/336791' },
		{ name: 'Docker', url: 'https://cdn.simpleicons.org/docker/2496ED' },
		{ name: 'Nginx', url: 'https://cdn.simpleicons.org/nginx/009639' },
		{ name: 'Cloudflare', url: 'https://cdn.simpleicons.org/cloudflare/F38020' },
		{ name: 'SQLite', url: 'https://cdn.simpleicons.org/sqlite/003B57' }
	];

	const journey = [
		{
			type: 'work',
			title: 'Founder & Developer',
			company: 'MakesItsUp Studio',
			location: 'Remote, Part-time',
			period: 'Jan 2026 — Present',
			datetime: '2026-01',
			description:
				'Founded and scaled a web & app development studio, leading end-to-end delivery of production websites and applications for clients across multiple industries.',
			highlights: [
				'Worked with 5+ clients end to end, from discovery and design to launch and ongoing iteration',
				'Drove up to 2x increase in conversions and volume by optimizing performance, UI/UX, and SEO'
			],
			tech: [
				'TypeScript',
				'ReactNative',
				'Sveltekit',
				'Tailwind CSS',
				'Node.js',
				'Hono.js',
				'Drizzle',
				'PostgreSQL',
				'SQLite'
			]
		},
		{
			type: 'work',
			title: 'Full Stack Developer',
			company: 'Freelance',
			location: 'Remote',
			period: 'Sep 2025 — Oct 2025',
			datetime: '2025-09',
			description:
				'Built production SaaS applications end-to-end, from database schema design to deployed UI.',
			highlights: [
				'Delivered Two projects for startups and small businesses',
				'Specialized in TypeScript and modern web frameworks'
			],
			tech: [
				'TypeScript',
				'React',
				'Tailwind CSS',
				'Bun',
				'Hono.js',
				'Drizzle',
				'PostgreSQL',
				'Docker',
				'Nginx'
			]
		}
	];

	// ── Helpers ─────────────────────────────────────────────
	const stagger = (index: number, base = 0, step = 80): number => base + index * step;
</script>

<svelte:head>
	<title>{name} — {role}</title>
	<meta
		name="description"
		content="Ravi Raj is Self-taught developer working with TypeScript, Python and Rust. Building SaaS products and indie startups. Running a web & app development studio, delivering end-to-end solutions for clients across industries.`"
	/>
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://agency.raviraj.xyz/founder" />
	<meta property="og:title" content="{name} — {role}" />
	<meta
		property="og:description"
		content="Self-taught developer building SaaS products and indie startups."
	/>
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<main class="min-h-screen bg-background text-foreground antialiased">
	<div class="mx-auto max-w-2xl px-4 py-12 md:py-16">
		<!-- ─ HEADER ──────────────────────────────────────── -->
		<header
			in:fly={{ y: 16, duration: 600, easing: cubicOut }}
			out:fade={{ duration: 300 }}
			class="mb-8 flex flex-wrap items-start gap-4"
		>
			<img
				in:fade={{ duration: 500, delay: 100 }}
				src="/ravi.jpg"
				alt="Profile picture of {name}"
				class="h-14 w-14 shrink-0 rounded-xl border border-border object-cover sm:h-16 sm:w-16"
			/>

			<div class="min-w-0 flex-1">
				<h1 class="text-2xl font-bold tracking-tight text-foreground sm:text-3xl">{name}</h1>
				<p class="mt-1 text-sm text-muted-foreground sm:text-base">{role}</p>
			</div>

			<div
				in:fly={{ x: 16, duration: 500, delay: 200, easing: cubicOut }}
				out:fade={{ duration: 300 }}
				class="w-full sm:w-auto"
			>
				<a
					href="https://twitter.com/messages/compose?recipient_id=eravitw"
					target="_blank"
					rel="noopener noreferrer"
					class="group relative inline-flex items-center gap-1.5 text-sm font-semibold text-foreground/70 transition-colors hover:text-foreground"
				>
					<span>Work/Collab? DM me</span>
					<span
						class="absolute bottom-0 left-1/2 h-0.5 w-0 -translate-x-1/2 bg-primary/60 transition-all duration-500 ease-out group-hover:w-full"
						aria-hidden="true"
					></span>
				</a>
			</div>
		</header>

		<div
			in:fly={{ y: 12, duration: 500, delay: 150, easing: cubicOut }}
			out:fade={{ duration: 300 }}
			class="flex flex-wrap gap-x-8 gap-y-3"
		>
			<div>
				<p class="mb-1 text-[10px] font-semibold tracking-wider text-muted-foreground/60 uppercase">
					Location
				</p>
				<div class="flex items-center gap-1.5 text-sm text-foreground">
					<svg
						class="h-4 w-4 text-muted-foreground"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0 1 18 0z" /><circle
							cx="12"
							cy="10"
							r="3"
						/></svg
					>
					remote
				</div>
			</div>

			<div>
				<p class="mb-1 text-[10px] font-semibold tracking-wider text-muted-foreground/60 uppercase">
					Email
				</p>
				<div class="flex items-center gap-1.5 text-sm text-foreground">
					<svg
						class="h-4 w-4 text-muted-foreground"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						><path
							d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"
						/><polyline points="22,6 12,13 2,6" /></svg
					>
					{email}
				</div>
			</div>
		</div>

		<!-- ── BIO ─────────────────────────────────────────── -->
		<section
			in:fly={{ y: 16, duration: 600, delay: 200, easing: cubicOut }}
			out:fade={{ duration: 300 }}
			aria-label="About"
			class="my-12 space-y-3 text-sm leading-relaxed text-muted-foreground"
		>
			<p>
				I'm a <strong class="font-medium text-foreground/90">self-taught developer</strong> and most
				of what I've learned comes from
				<strong class="font-medium text-foreground/90"
					>hands-on projects, technical blogs, and learning from people around me</strong
				>.
			</p>
			<p>
				I mainly work with <code
					class="rounded bg-muted px-1 underline decoration-gray-400/50 underline-offset-4"
					>TypeScript, Python or Rust</code
				> on a daily basis, and I'm comfortable owning the entire stack.
			</p>
			<p>
				Beyond tech, I like to explore things that bring me peace and spark my curiosity — <strong
					class="font-medium text-foreground/90"
					>cooking, chess, cricket, traveling, and painting</strong
				>.
			</p>
		</section>

		<div in:fade={{ duration: 600, delay: 300 }} class="mb-12 h-px bg-border"></div>

		<!-- ── EXPERIENCE ──────────────────────────────────── -->
		<section
			in:fly={{ y: 16, duration: 600, delay: 350, easing: cubicOut }}
			out:fade={{ duration: 300 }}
			class="mb-12"
		>
			<p class="mb-6 text-[10px] font-semibold tracking-wider text-muted-foreground/60 uppercase">
				Experience
			</p>

			<div class="space-y-0">
				{#each journey as item, i (item.title)}
					<div
						in:fly={{ y: 12, duration: 500, delay: stagger(i, 400, 100), easing: cubicOut }}
						out:fade={{ duration: 300 }}
						class="relative pb-8 last:pb-0"
					>
						{#if i < journey.length - 1}
							<div
								in:fade={{ duration: 400, delay: stagger(i, 450, 100) }}
								class="absolute top-0 bottom-0 left-0 ml-1.5 w-px bg-border"
							></div>
						{/if}

						<div class="relative flex gap-4">
							<div class="mt-2 shrink-0">
								<div
									in:fade={{ duration: 300, delay: stagger(i, 450, 100) }}
									class="h-2.5 w-2.5 rounded-full {item.type === 'work'
										? 'bg-primary ring-4 ring-background'
										: 'bg-muted-foreground ring-4 ring-background'}"
								></div>
							</div>

							<div class="min-w-0 flex-1">
								<div
									class="mb-1 flex flex-col gap-1 sm:flex-row sm:items-baseline sm:justify-between"
								>
									<h3 class="text-base font-semibold text-foreground">{item.title}</h3>
									<time
										datetime={item.datetime}
										class="shrink-0 font-mono text-sm text-muted-foreground"
									>
										{item.period}
									</time>
								</div>

								<div class="mb-3 flex flex-wrap items-center gap-2">
									<span class="text-sm text-foreground">{item.company}</span>
									<span class="text-muted-foreground">·</span>
									<span class="text-sm text-muted-foreground">{item.location}</span>
								</div>

								<p class="mb-3 text-sm leading-relaxed text-muted-foreground">
									{item.description}
								</p>

								{#if item.highlights && item.highlights.length > 0}
									<ul class="mb-3 space-y-1.5">
										{#each item.highlights as highlight (highlight)}
											<li class="flex items-start gap-2 text-sm text-muted-foreground">
												<span class="mt-1.5 h-1 w-1 shrink-0 rounded-full bg-muted-foreground"
												></span>
												<span>{highlight}</span>
											</li>
										{/each}
									</ul>
								{/if}

								<!-- Tech Logos instead of text -->
								{#if item.tech && item.tech.length > 0}
									<div class="mt-3 flex flex-wrap items-center gap-2">
										{#each item.tech as tech (tech)}
											{#if techLogos[tech]}
												<div class="group relative">
													<img
														src={techLogos[tech]}
														alt={tech}
														class="h-5 w-5 rounded transition-transform hover:scale-110"
														loading="lazy"
													/>
													<span
														class="pointer-events-none absolute -top-8 left-1/2 z-10 -translate-x-1/2 rounded-md bg-foreground px-2 py-1 text-[10px] font-medium whitespace-nowrap text-background opacity-0 transition-opacity group-hover:opacity-100"
													>
														{tech}
													</span>
												</div>
											{:else}
												<span
													class="inline-flex items-center rounded-md bg-muted px-2 py-1 text-xs font-medium text-muted-foreground ring-1 ring-border ring-inset"
												>
													{tech}
												</span>
											{/if}
										{/each}
									</div>
								{/if}
							</div>
						</div>
					</div>
				{/each}
			</div>
		</section>

		<div in:fade={{ duration: 600, delay: 1100 }} class="mb-12 h-px bg-border"></div>

		<section
			id="contact"
			in:fly={{ y: 16, duration: 600, delay: 650, easing: cubicOut }}
			out:fade={{ duration: 300 }}
			class="mb-12"
		>
			<p class="mb-4 text-[10px] font-semibold tracking-wider text-muted-foreground/60 uppercase">
				Let's Work Together & My Tech Stack
			</p>

			<div class="my-8 flex flex-wrap gap-2">
				{#each skills as skill, i (skill.name)}
					<div in:fade={{ duration: 400, delay: stagger(i, 700, 30) }} class="group relative">
						<img
							src={skill.url}
							alt={skill.name}
							class="h-8 w-8 rounded-lg border border-border bg-card p-1.5 transition-all hover:scale-110 hover:border-foreground/20"
							loading="lazy"
						/>
						<span
							class="pointer-events-none absolute -top-8 left-1/2 z-10 -translate-x-1/2 rounded-md bg-foreground px-2 py-1 text-[10px] font-medium whitespace-nowrap text-background opacity-0 transition-opacity group-hover:opacity-100"
						>
							{skill.name}
						</span>
					</div>
				{/each}
			</div>

			<div class="grid gap-6 md:grid-cols-2">
				<!-- Left Card: Get in Touch -->
				<div
					in:fly={{ y: 12, duration: 500, delay: 1200, easing: cubicOut }}
					out:fade={{ duration: 300 }}
					class="rounded-xl border border-border bg-card p-6"
				>
					<h3
						class="mb-2 text-xl leading-tight font-bold tracking-tight text-foreground sm:text-2xl"
					>
						Get in Touch
					</h3>
					<p class="mb-6 text-sm text-muted-foreground">
						Choose your preferred method to connect and let's discuss your project.
					</p>

					<div class="space-y-4 divide-y divide-border">
						<a
							href="https://cal.com/"
							target="_blank"
							rel="noopener noreferrer"
							class="group flex items-start justify-between gap-4 py-3"
						>
							<div class="flex items-start gap-3">
								<svg
									class="mt-0.5 h-5 w-5 text-muted-foreground"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									><rect width="18" height="18" x="3" y="4" rx="2" ry="2" /><line
										x1="16"
										x2="16"
										y1="2"
										y2="6"
									/><line x1="8" x2="8" y1="2" y2="6" /><line x1="3" x2="21" y1="10" y2="10" /></svg
								>
								<div>
									<p
										class="text-sm font-medium text-foreground transition-colors group-hover:text-primary"
									>
										Schedule a free call
									</p>
									<p class="text-xs text-muted-foreground">30-minute strategy session</p>
								</div>
							</div>
							<svg
								class="h-4 w-4 text-muted-foreground transition-colors group-hover:text-foreground"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"><path d="M7 7h10v10" /><path d="M7 17 17 7" /></svg
							>
						</a>

						<a href="mailto:{email}" class="group flex items-start justify-between gap-4 py-3">
							<div class="flex items-start gap-3">
								<svg
									class="mt-0.5 h-5 w-5 text-muted-foreground"
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
									><path
										d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"
									/><polyline points="22,6 12,13 2,6" /></svg
								>
								<div>
									<p
										class="text-sm font-medium text-foreground transition-colors group-hover:text-primary"
									>
										{email}
									</p>
									<p class="text-xs text-muted-foreground">Quick inquiries & questions</p>
								</div>
							</div>
							<svg
								class="h-4 w-4 text-muted-foreground transition-colors group-hover:text-foreground"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"><path d="M7 7h10v10" /><path d="M7 17 17 7" /></svg
							>
						</a>

						<a
							href="https://x.com/eravitw"
							target="_blank"
							rel="noopener noreferrer"
							class="group flex items-start justify-between gap-4 py-3"
						>
							<div class="flex items-start gap-3">
								<svg
									class="mt-0.5 h-5 w-5 text-muted-foreground"
									viewBox="0 0 24 24"
									fill="currentColor"
									><path
										d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"
									/></svg
								>
								<div>
									<p
										class="text-sm font-medium text-foreground transition-colors group-hover:text-primary"
									>
										Connect on X
									</p>
									<p class="text-xs text-muted-foreground">Follow for updates & insights</p>
								</div>
							</div>
							<svg
								class="h-4 w-4 text-muted-foreground transition-colors group-hover:text-foreground"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"><path d="M7 7h10v10" /><path d="M7 17 17 7" /></svg
							>
						</a>
					</div>

					<div class="mt-6 space-y-2">
						<div class="flex items-center gap-2 text-xs text-muted-foreground">
							<svg
								class="h-3.5 w-3.5"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
								><circle cx="12" cy="12" r="10" /><polyline points="12 6 12 12 16 14" /></svg
							>
							Replies within 24 hours
						</div>
						<div class="flex items-center gap-2 text-xs text-muted-foreground">
							<svg
								class="h-3.5 w-3.5"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								stroke-linecap="round"
								stroke-linejoin="round"
								><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14" /><polyline
									points="22 4 12 14.01 9 11.01"
								/></svg
							>
							Open to remote, freelance & full-time
						</div>
					</div>
				</div>

				<!-- Right Card: Book Free Consultation -->
				<div
					in:fly={{ y: 12, duration: 500, delay: 1250, easing: cubicOut }}
					out:fade={{ duration: 300 }}
					class="rounded-xl border border-border bg-card p-6"
				>
					<h3
						class="mb-3 text-xl leading-tight font-bold tracking-tight text-foreground sm:text-2xl"
					>
						LET'S BUILD
					</h3>
					<p class="mb-6 text-sm text-muted-foreground">
						Ready to bring your app idea to life? Book a free consultation.
					</p>

					<a
						href="https://cal.com/calravi/30min"
						target="_blank"
						rel="noopener noreferrer"
						class="mb-8 inline-flex w-full items-center justify-center rounded-lg bg-primary px-6 py-3 text-sm font-bold text-primary-foreground transition-all hover:bg-primary/90 hover:shadow-lg hover:shadow-primary/20"
					>
						BOOK FREE CONSULTATION
					</a>

					<div class="space-y-4">
						<div class="flex items-start gap-4">
							<div
								class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg border border-border bg-background font-bold text-foreground shadow-sm"
							>
								01
							</div>
							<div class="flex-1 border-l border-dashed border-border pt-1.5 pl-4">
								<p class="text-sm text-foreground">Share your app idea with me</p>
							</div>
						</div>

						<div class="flex items-start gap-4">
							<div
								class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg border border-border bg-background font-bold text-foreground shadow-sm"
							>
								02
							</div>
							<div class="flex-1 border-l border-dashed border-border pt-1.5 pl-4">
								<p class="text-sm text-foreground">Get a free project assessment</p>
							</div>
						</div>

						<div class="flex items-start gap-4">
							<div
								class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg border border-border bg-background font-bold text-foreground shadow-sm"
							>
								03
							</div>
							<div class="flex-1 border-l border-dashed border-border pt-1.5 pl-4">
								<p class="text-sm text-foreground">Receive a tailored development plan</p>
							</div>
						</div>
					</div>
				</div>
			</div>
		</section>
	</div>
</main>
