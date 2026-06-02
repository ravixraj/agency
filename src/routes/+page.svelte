<script lang="ts">
	import {
		IconMapPins,
		IconMail,
		IconCalendarClock,
		IconMessageCircle,
		IconWorld,
		IconDeviceMobile,
		IconRocket,
		IconServer,
		IconRobot,
		IconUsers
	} from '@tabler/icons-svelte';
	import { Button } from '$lib/components/ui/button';
	import * as NavigationMenu from '$lib/components/ui/navigation-menu';
	import * as Sheet from '$lib/components/ui/sheet';
	import Theme from '$lib/components/Theme.svelte';
	import * as Card from '$lib/components/ui/card';

	const navLinks = [
		{ label: 'Works', href: '#works' },
		{ label: 'Services', href: '#services' },
		{ label: 'Founder', href: '/founder' }
	];

	const services = [
		{
			icons: [IconWorld, IconDeviceMobile],
			title: 'WEB & MOBILE',
			description: 'Custom websites and iOS/Android apps built for performance and speed'
		},
		{
			icons: [IconRocket],
			title: 'SAAS & MVPS',
			description: 'Launch your product fast. From idea to live product in weeks, not months'
		},
		{
			icons: [IconServer, IconRobot],
			title: 'BACKEND & AI',
			description: 'Scalable server architecture with AI agents to automate your business'
		}
	];

	let mobileOpen = $state(false);

	function close() {
		mobileOpen = false;
	}
</script>

<svelte:head>
	<!-- Primary Meta Tags -->
	<title>MakeItsUp | Web & Mobile Apps Development Agency | Fast MVP Launch</title>
	<meta name="title" content="MakeItsUp | Web & Mobile Apps Development Agency" />
	<meta
		name="description"
		content="We build apps and websites fast. From idea to launch in days, not months. MVP development, SaaS, AI agents & mobile apps. Book your free strategy call."
	/>
	<meta
		name="keywords"
		content="web development, mobile app development, MVP, SaaS, AI agents, startup development, React Native, SvelteKit, Nodejs, Express, SQLite, PostgreSQL"
	/>
	<meta name="author" content="MakeItsUp" />
	<meta name="robots" content="index, follow" />
	<meta name="language" content="English" />

	<!-- Canonical URL -->
	<link rel="canonical" href="https://makeitsup.com" />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://makeitsup.com/" />
	<meta property="og:title" content="MakeItsUp | Web & Mobile Apps Development Agency" />
	<meta
		property="og:description"
		content="We build apps and websites fast. From idea to launch in days, not months."
	/>
	<meta property="og:image" content="/og-image.png" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:locale" content="en_US" />
	<meta property="og:site_name" content="MakeItsUp" />

	<!-- Twitter -->
	<meta property="twitter:card" content="summary_large_image" />
	<meta property="twitter:url" content="https://makeitsup.com/" />
	<meta property="twitter:title" content="MakeItsUp | Web & Mobile Apps Development Agency" />
	<meta
		property="twitter:description"
		content="We build apps and websites fast. From idea to launch in days, not months."
	/>
	<meta property="twitter:image" content="https://makeitsup.com/twitter-image.png" />
	<meta name="twitter:creator" content="@eravitw" />

	<!-- Theme Color -->
	<meta name="theme-color" content="#3b82f6" />
	<meta name="msapplication-TileColor" content="#3b82f6" />
</svelte:head>

<header class="sticky top-0 z-50 w-full border-b border-border bg-background">
	<nav
		aria-label="Main navigation"
		class="mx-auto flex h-16 max-w-6xl items-center justify-between px-4 sm:px-6 lg:px-8"
	>
		<a href="/" onclick={close} class="flex shrink-0 items-center gap-2.5 select-none">
			<span
				class="flex size-8 items-center justify-center rounded-lg bg-primary text-primary-foreground"
			>
				<svg
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="3"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="h-4 w-4"
				>
					<path d="M5 20L8 12L12 15L16 6L19 20" />
				</svg>
			</span>
			<span class="text-lg font-bold tracking-tight text-foreground">makeitsup</span>
		</a>

		<div class="hidden md:flex">
			<NavigationMenu.Root>
				<NavigationMenu.List class="flex items-center gap-0">
					{#each navLinks as link}
						<NavigationMenu.Item>
							<NavigationMenu.Link
								href={link.href}
								class="inline-flex h-9 items-center rounded-md px-4 text-sm font-medium text-muted-foreground transition-colors hover:bg-accent hover:text-accent-foreground focus:outline-none"
							>
								{link.label}
							</NavigationMenu.Link>
						</NavigationMenu.Item>
					{/each}
				</NavigationMenu.List>
			</NavigationMenu.Root>
		</div>

		<div class="hidden items-center gap-2 md:flex">
			<Theme />
			<Button
				href="https://cal.com/calravi/30min"
				target="_blank"
				class="bg-primary px-5 text-sm font-semibold tracking-wide text-primary-foreground shadow-sm transition-all hover:opacity-90 active:scale-95"
			>
				Book Free Strategy Call
			</Button>
		</div>

		<div class="flex items-center gap-2 md:hidden">
			<Theme />
			<Sheet.Root bind:open={mobileOpen}>
				<Sheet.Trigger>
					{#snippet child({ props })}
						<Button
							{...props}
							variant="ghost"
							size="icon"
							class="h-9 w-9"
							aria-label={mobileOpen ? 'Close navigation menu' : 'Open navigation menu'}
						>
							<svg
								xmlns="http://www.w3.org/2000/svg"
								class="size-5"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
							</svg>
						</Button>
					{/snippet}
				</Sheet.Trigger>

				<Sheet.Content side="left" class="w-72 bg-background p-0">
					<Sheet.Header class="border-b border-border px-6 py-4">
						<a href="#home" onclick={close} class="flex items-center gap-2.5 select-none">
							<span
								class="flex h-7 w-7 items-center justify-center rounded-lg bg-primary text-primary-foreground"
							>
								<svg
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="3"
									stroke-linecap="round"
									stroke-linejoin="round"
									class="h-3.5 w-3.5"
								>
									<path d="M5 16L5 10L12 15L19 4L19 20" />
								</svg>
							</span>
							<Sheet.Title class="text-base font-bold text-foreground">makeitsup</Sheet.Title>
						</a>
					</Sheet.Header>

					<nav aria-label="Mobile navigation" class="flex flex-col gap-1 px-3 py-4">
						{#each navLinks as link}
							<a
								href={link.href}
								onclick={close}
								class="flex items-center rounded-md px-3 py-2.5 text-sm font-medium text-muted-foreground transition-colors hover:bg-accent hover:text-accent-foreground"
							>
								{link.label}
							</a>
						{/each}
					</nav>

					<div class="border-t border-border px-4 py-4">
						<Button
							href="#contact"
							onclick={close}
							class="w-full bg-primary text-sm font-semibold text-primary-foreground hover:opacity-90"
						>
							Book Free Strategy Call
						</Button>
					</div>
				</Sheet.Content>
			</Sheet.Root>
		</div>
	</nav>
</header>

<section
	class="relative w-full overflow-hidden bg-background"
	style="min-height: clamp(420px, 60vh, 680px);"
	id="hero-section"
>
	<div
		class="pointer-events-none absolute inset-0 opacity-[0.03]"
		style="background-image: linear-gradient(var(--foreground) 1px, transparent 1px), linear-gradient(90deg, var(--foreground) 1px, transparent 1px); background-size: 40px 40px;"
	></div>
	<div
		class="pointer-events-none absolute top-0 right-0 h-105 w-105 translate-x-1/4 -translate-y-1/4 rounded-full opacity-10"
		style="background: radial-gradient(circle, var(--primary) 0%, transparent 70%);"
	></div>

	<div class="relative mx-auto flex max-w-6xl items-center px-4 py-16 sm:px-6 md:py-24 lg:px-8">
		<div class="flex w-full flex-col gap-10 md:flex-row md:items-center md:gap-12 lg:gap-20">
			<div
				class="flex min-w-0 flex-1 flex-col items-center gap-6 text-center md:items-start md:text-left"
			>
				<h1
					class="font-heading text-4xl leading-[1.1] font-black tracking-tight sm:text-5xl lg:text-6xl"
				>
					Build Apps & Websites<br />
					<span class="text-primary">in 2 Weeks.</span>
				</h1>
				<p class="max-w-md items-center text-base leading-relaxed text-muted-foreground">
					We design, build and deploy web apps, mobile apps and AI tools.
				</p>
				<div class="flex flex-wrap items-center gap-4">
					<Button size="lg" href="https://cal.com/calravi/30min" target="_blank"
						>Start Your Project</Button
					>
					<Button variant="outline" size="lg" href="#process">See Process</Button>
				</div>
				<div
					class="mt-4 flex flex-wrap items-center justify-center gap-2 text-xs text-muted-foreground md:justify-start md:text-sm"
				>
					<span>✓ 5+ Products Launched</span>
					<span>•</span>
					<span>4.9/5 rating</span>
					<span>•</span>
					<span>2-week delivery</span>
				</div>
			</div>

			<div class="flex flex-1 justify-center md:justify-end">
				<!-- Grid with gap-6 ensures arrows center perfectly in the space between cards -->
				<div class="grid w-full max-w-md grid-cols-2 gap-6">
					<!-- 1. Idea Card -->
					<div
						class="relative flex flex-col items-center gap-2 rounded-xl border border-border bg-card p-4"
					>
						<div class="flex size-10 items-center justify-center rounded-lg bg-primary/10">
							<svg
								class="size-5 text-primary"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"
								/>
								<circle cx="12" cy="7" r="4" />
							</svg>
						</div>
						<span class="text-sm font-bold text-foreground">Idea</span>
						<span class="text-xs text-muted-foreground">Validate your idea</span>

						<!-- Arrow: Idea → Build (Right) -->
						<div class="absolute top-1/2 -right-3 hidden -translate-y-1/2 sm:flex">
							<svg viewBox="0 0 24 12" class="w-6 text-muted-foreground/40">
								<path
									d="M0 6 H18 M14 2 L18 6 L14 10"
									stroke="currentColor"
									stroke-width="1.5"
									stroke-dasharray="4 3"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</div>
					</div>

					<!-- 2. Build Card -->
					<div
						class="relative flex flex-col items-center gap-2 rounded-xl border border-border bg-card p-4"
					>
						<div class="flex size-10 items-center justify-center rounded-lg bg-primary/10">
							<svg
								class="size-5 text-primary"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"
								/>
							</svg>
						</div>
						<span class="text-sm font-bold text-foreground">Build</span>
						<span class="text-xs text-muted-foreground">Build MVP fast</span>

						<!-- Arrow: Build ↓ Launch (Down) -->
						<div class="absolute -bottom-3 left-1/2 hidden -translate-x-1/2 sm:flex">
							<svg viewBox="0 0 12 24" class="h-6 text-muted-foreground/40">
								<path
									d="M6 0 V18 M2 14 L6 18 L10 14"
									stroke="currentColor"
									stroke-width="1.5"
									stroke-dasharray="4 3"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</div>
					</div>

					<!-- 3. Grow Card -->
					<div
						class="relative flex flex-col items-center gap-2 rounded-xl border border-border bg-card p-4"
					>
						<div class="flex size-10 items-center justify-center rounded-lg bg-primary/10">
							<svg
								class="size-5 text-primary"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<line x1="18" y1="20" x2="18" y2="10" />
								<line x1="12" y1="20" x2="12" y2="4" />
								<line x1="6" y1="20" x2="6" y2="14" />
							</svg>
						</div>
						<span class="text-sm font-bold text-foreground">Grow</span>
						<span class="text-xs text-muted-foreground">Scale your product</span>
					</div>

					<!-- 4. Launch Card (Blue Theme) -->
					<div
						class="relative flex flex-col items-center gap-2 rounded-2xl border-2 border-primary bg-primary/10 p-4 shadow-lg shadow-primary/10 dark:bg-primary/20"
					>
						<div class="flex size-10 items-center justify-center rounded-xl bg-primary">
							<svg
								class="size-5"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path stroke-linecap="round" stroke-linejoin="round" d="M9 11l3 3L22 4" />
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"
								/>
							</svg>
						</div>
						<span class="text-sm font-bold text-primary">Launch</span>
						<span class="text-xs text-foreground/80">Launch to market</span>

						<!-- Arrow: Launch ← Grow (Left) -->
						<div class="absolute top-1/2 -left-3 hidden -translate-y-1/2 sm:flex">
							<svg viewBox="0 0 24 12" class="w-6 text-muted-foreground/40">
								<path
									d="M24 6 H6 M10 2 L6 6 L10 10"
									stroke="currentColor"
									stroke-width="1.5"
									stroke-dasharray="4 3"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<section id="process" class="bg-background py-16 md:py-24">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<h2 class="mb-2 text-3xl font-black tracking-tight text-foreground uppercase md:text-4xl">
				How We Work
			</h2>
			<p class="mx-auto mt-4 max-w-2xl text-base text-muted-foreground md:text-lg">
				A streamlined process to take your idea from concept to launch
			</p>
		</div>

		<div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
			<!-- Step 01 -->
			<Card.Root class="relative overflow-hidden rounded-xl border border-border bg-card p-6">
				<div class="mb-4">
					<span class="text-sm font-black tracking-wider text-foreground uppercase">Step - 01</span>
				</div>
				<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50">
					<div class="flex gap-3">
						<div
							class="flex size-12 items-center justify-center rounded-xl border border-border bg-background"
						>
							<IconCalendarClock class="size-5 text-muted-foreground" />
						</div>
						<div
							class="flex size-12 items-center justify-center rounded-xl border border-primary/30 bg-primary/5"
						>
							<svg
								class="size-5 text-blue-500"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"
								/>
							</svg>
						</div>
						<div
							class="flex size-12 items-center justify-center rounded-xl border border-border bg-background"
						>
							<IconMessageCircle class="size-5 text-muted-foreground" />
						</div>
						<div
							class="flex size-12 items-center justify-center rounded-xl border border-border bg-background"
						>
							<IconMail class="size-5 text-muted-foreground" />
						</div>
					</div>
				</div>
				<h3 class="mb-2 text-base font-black tracking-wide text-foreground uppercase">
					Discovery Call
				</h3>
				<p class="text-sm leading-relaxed text-muted-foreground">
					Free 30-min call to align on your vision and goals.
				</p>
			</Card.Root>

			<!-- Step 02 -->
			<Card.Root class="relative overflow-hidden rounded-xl border border-border bg-card p-6">
				<div class="mb-4">
					<span class="text-sm font-black tracking-wider text-foreground uppercase">Step - 02</span>
				</div>
				<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50">
					<div class="relative h-32 w-24 rounded-2xl border-2 border-border bg-background p-2">
						<div class="mb-2 h-2 w-12 rounded-full bg-muted"></div>
						<div class="mb-2 flex gap-1">
							<div class="size-8 rounded-full border border-border bg-background"></div>
							<div class="size-8 rounded-full border border-primary bg-primary/20"></div>
							<div class="size-8 rounded-full border border-border bg-background"></div>
						</div>
						<div class="space-y-1">
							<div class="h-1.5 w-full rounded-full bg-muted"></div>
							<div class="h-1.5 w-2/3 rounded-full bg-muted"></div>
						</div>
					</div>
				</div>
				<h3 class="mb-2 text-base font-black tracking-wide text-foreground uppercase">
					Design & Plan
				</h3>
				<p class="text-sm leading-relaxed text-muted-foreground">
					Wireframes and architecture plan in one week.
				</p>
			</Card.Root>

			<!-- Step 03 -->
			<Card.Root class="relative overflow-hidden rounded-xl border border-border bg-card p-6">
				<div class="mb-4">
					<span class="text-sm font-black tracking-wider text-foreground uppercase">Step - 03</span>
				</div>
				<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50 p-4">
					<div class="w-full rounded-lg border border-border bg-background p-3 font-mono text-xs">
						<div class="mb-1 text-muted-foreground">
							<span class="text-primary/500">sprint</span>(<span class="text-foreground">week</span
							>) {'{'} <br />
						</div>
						<div class="flex items-center gap-2 pl-3">
							<span class="text-green-500">✓</span>
							<span class="text-muted-foreground">Week 1 — Design complete</span>
						</div>
						<div class="flex items-center gap-2 pl-3">
							<span class="text-green-500">✓</span>
							<span class="text-muted-foreground">Week 2 — Core features live</span>
						</div>
						<div class="flex items-center gap-2 pl-3">
							<span class="text-primary">⟳</span>
							<span class="text-muted-foreground">Week 3 — Testing & launch</span>
						</div>
						<div class="text-muted-foreground">{'}'}</div>
						<div class="text-muted-foreground">{'build'}({'week'});</div>
					</div>
				</div>
				<h3 class="mb-2 text-base font-black tracking-wide text-foreground uppercase">
					Build & Grow
				</h3>
				<p class="text-sm leading-relaxed text-muted-foreground">
					Weekly sprints. You see progress every step.
				</p>
			</Card.Root>

			<!-- Step 04 -->
			<Card.Root class="relative overflow-hidden rounded-xl border border-border bg-card p-6">
				<div class="mb-4">
					<span class="text-sm font-black tracking-wider text-foreground uppercase">Step - 04</span>
				</div>
				<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50">
					<div class="relative">
						<svg class="h-24 w-24" viewBox="0 0 100 100" fill="none">
							<path
								d="M50 10 L70 35 L70 60 Q70 70 50 70 Q30 70 30 60 L30 35 Z"
								stroke="var(--primary)"
								stroke-width="2"
								fill="var(--primary)/10"
							/>
							<circle cx="50" cy="40" r="8" stroke="var(--primary)" stroke-width="2" fill="none" />
							<path
								d="M20 85 Q50 75 80 85"
								stroke="var(--border)"
								stroke-width="2"
								stroke-linecap="round"
								fill="none"
							/>
						</svg>
						<div
							class="absolute -bottom-2 left-1/2 h-8 w-16 -translate-x-1/2 rounded-full bg-muted/50 blur-sm"
						></div>
					</div>
				</div>
				<h3 class="mb-2 text-base font-black tracking-wide text-foreground uppercase">
					Launch & Support
				</h3>
				<p class="text-sm leading-relaxed text-muted-foreground">
					Go live. Handle deployment, and stay on hand for bug fixes and feature additions.
				</p>
			</Card.Root>

			<!-- CTA Card (spans 2 columns) -->
			<div
				class="flex items-center justify-center rounded-xl bg-primary p-8 md:col-span-2 md:p-10 lg:col-span-2"
			>
				<div class="text-center">
					<h3
						class="mb-6 text-2xl font-black tracking-wide text-primary-foreground uppercase md:text-3xl"
					>
						Let's Transform<br />Your Idea Into<br />Reality
					</h3>
					<Button
						size="lg"
						href="https://cal.com/calravi/30min"
						target="_blank"
						class="bg-foreground text-background hover:bg-foreground/90"
					>
						Start Your Project
					</Button>

					<div class="mt-6 flex flex-wrap items-center justify-center gap-3">
						<!-- Phone -->
						<a
							href="tel:+919350167284"
							class="flex items-center gap-2 rounded-lg bg-primary-foreground/10 px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary-foreground/20"
						>
							<svg
								class="h-4 w-4"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
								stroke-width="2"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
								/>
							</svg>
							<span>+91 9350167284</span>
						</a>

						<!-- Email -->
						<a
							href="mailto:info@makeitsup.com"
							class="flex items-center gap-2 rounded-lg bg-primary-foreground/10 px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary-foreground/20"
						>
							<IconMail class="h-4 w-4" />
							<span>Email Us</span>
						</a>

						<!-- Location -->
						<div
							class="flex items-center gap-2 rounded-lg bg-primary-foreground/10 px-4 py-2 text-sm font-medium text-primary-foreground"
						>
							<IconMapPins class="h-4 w-4" />
							<span>Remote Worldwide</span>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<section id="services" class="bg-background py-16 md:py-24">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="mb-16 text-center">
			<h2 class="mb-2 text-3xl font-black tracking-tight text-foreground uppercase md:text-4xl">
				WHAT WE PROVIDE
			</h2>
			<p class="mx-auto mt-4 max-w-2xl text-base text-muted-foreground md:text-lg">
				End-to-end development services tailored to your goals.
			</p>
		</div>

		<div class="grid grid-cols-1 gap-6 sm:grid-cols-3">
			{#each services as service (service.title)}
				<Card.Root
					class="group relative flex h-full min-h-60 flex-col items-center justify-start gap-4 overflow-hidden rounded-2xl border border-border bg-card p-8 text-center transition-all duration-300 hover:border-primary/50 hover:shadow-2xl hover:shadow-primary/10"
				>
					<div class="flex shrink-0 items-center gap-2">
						{#each service.icons as Icon}
							<div
								class="flex size-10 items-center justify-center rounded-2xl bg-primary/10 transition-all duration-300 group-hover:scale-110 group-hover:bg-primary/20 sm:size-14"
							>
								<Icon class="size-5 text-primary sm:size-6" />
							</div>
						{/each}
					</div>
					<div class="flex flex-col gap-2">
						<h3 class="text-sm font-bold tracking-wider uppercase">{service.title}</h3>
						<p class="text-xs text-muted-foreground">{service.description}</p>
					</div>

					<div
						class="pointer-events-none absolute inset-0 opacity-0 transition-opacity duration-300 group-hover:opacity-100"
					>
						<div class="absolute inset-0 bg-linear-to-t from-primary/5 to-transparent"></div>
					</div>
				</Card.Root>
			{/each}
		</div>
	</div>
</section>
