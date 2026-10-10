<script lang="ts">
	import {
		IconMapPins,
		IconMail,
		IconCalendarClock,
		IconMessageCircle,
		IconWorld,
		IconCode,
		IconDeviceMobile,
		IconRocket,
		IconServer,
		IconRobot,
		IconVideo,
		IconBrandWhatsapp
	} from '@tabler/icons-svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as NavigationMenu from '#lib/components/ui/navigation-menu/index.js';
	import * as Sheet from '#lib/components/ui/sheet/index.js';
	import Theme from '#lib/components/Theme.svelte';
	import * as Card from '#lib/components/ui/card/index.js';

	const navLinks = [
		{ label: 'Works', href: '#works' },
		{ label: 'Services', href: '#services' },
		{ label: 'Founder', href: '#founder' }
	];

	const services = [
		{
			icons: [IconWorld, IconDeviceMobile],
			title: 'WEB & MOBILE',
			description: 'Fast, scalable apps that users love and investors fund.'
		},
		{
			icons: [IconRocket, IconCode],
			title: 'SAAS & MVPS',
			description: 'From idea to live product in weeks, not months.'
		},
		{
			icons: [IconServer, IconRobot],
			title: 'BACKEND & AI',
			description: 'Secure, scalable servers and AI agents that work 24/7.'
		}
	];

	let mobileOpen = $state(false);

	function close() {
		mobileOpen = false;
	}

	import { cubicInOut } from 'svelte/easing';

	let currentIndex = $state(0);

	const texts = ['design', 'build', 'launch'];

	$effect(() => {
		const interval = setInterval(() => {
			currentIndex = (currentIndex + 1) % texts.length;
		}, 2000);

		return () => clearInterval(interval);
	});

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
		{ name: 'SQLite', url: 'https://cdn.simpleicons.org/sqlite/003B57' },
		{ name: 'Docker', url: 'https://cdn.simpleicons.org/docker/2496ED' },
		{ name: 'Nginx', url: 'https://cdn.simpleicons.org/nginx/009639' },
		{ name: 'Cloudflare', url: 'https://cdn.simpleicons.org/cloudflare/F38020' }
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
	<title>MakeItUP | Web & Mobile Apps Development Agency</title>
	<meta name="title" content="MakeItUP | Web & Mobile Apps Development Agency" />
	<meta
		name="description"
		content="We build apps and websites fast. From idea to launch in days, not months. MVP development, SaaS, AI agents & mobile apps. Book your free strategy call."
	/>
	<meta
		name="keywords"
		content="web design agency, app development agency, hire app developer, website development agency,hire web developers,landing page design,startup website design,conversion optimization,next.js development,react website agency,professional web design,custom website development,SEO optimized websites,fast website design,business website agency,web development services,SaaS website design,ecommerce web development,UI UX design agency,responsive web design,modern website design"
	/>
	<meta name="author" content="raviraj" />
	<meta name="robots" content="index, follow" />
	<meta name="language" content="English" />

	<!-- Canonical URL -->
	<link rel="canonical" href="https://agency.raviraj.xyz" />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://agency.raviraj.xyz" />
	<meta property="og:title" content="Web & Mobile Apps Development Agency" />
	<meta
		property="og:description"
		content="We build apps and websites fast. From idea to launch in days, not months."
	/>
	<!-- <meta property="og:image" content="/og-image.png" /> -->
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:locale" content="en_US" />
	<meta property="og:site_name" content="MakeItUP" />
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
			<span class="text-lg font-bold tracking-tight text-foreground">MakeItUP</span>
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
				<IconVideo class="size-4" />
				Let's Talk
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
							<Sheet.Title class="text-base font-bold text-foreground">MakeItUP</Sheet.Title>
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
							href="https://cal.com/calravi/30min"
							target="_blank"
							onclick={close}
							class="w-full bg-primary text-sm font-semibold text-primary-foreground hover:opacity-90"
						>
							<IconVideo class="size-4" />
							Let's Talk
						</Button>
					</div>
				</Sheet.Content>
			</Sheet.Root>
		</div>
	</nav>
</header>

<section
	class="relative flex min-h-[clamp(420px,60vh,680px)] w-full items-center justify-center overflow-hidden bg-background"
	id="hero-section"
>
	<div
		class="mx-auto flex w-full max-w-6xl flex-col items-center justify-center px-4 sm:px-6 lg:px-8"
	>
		<!-- Hero Heading -->
		<div class="my-8 max-w-4xl text-center">
			<h1 class="text-3xl font-bold tracking-tight text-foreground uppercase md:text-4xl">
				We
				<span
					class="inline-grid h-[1.2em] place-items-center overflow-hidden align-baseline text-primary"
					aria-live="polite"
					aria-atomic="true"
				>
					{#each texts as text, i}
						{#if i === currentIndex}
							<span
								class="col-start-1 row-start-1 whitespace-nowrap"
								in:fly={{ y: 8, duration: 450, easing: cubicInOut }}
								out:fly={{ y: -8, duration: 450, easing: cubicInOut }}
							>
								{text}
							</span>
						{/if}
					{/each}
				</span>
				web, mobile apps & AI agents.
			</h1>
		</div>

		<!-- Grid with gap-8 ensures arrows center perfectly in the space between cards -->
		<div class="grid w-full max-w-md grid-cols-2 gap-8">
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
				<div class="absolute top-1/2 -right-4 hidden -translate-y-1/2 sm:flex">
					<svg viewBox="0 0 32 12" class="w-8 text-muted-foreground/60">
						<path
							d="M0 6 H26 M22 2 L26 6 L22 10"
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

				<!-- Arrow: Build ↓ Grow (Down) -->
				<div class="absolute -bottom-4 left-1/2 hidden -translate-x-1/2 sm:flex">
					<svg viewBox="0 0 12 32" class="h-8 text-muted-foreground/60">
						<path
							d="M6 0 V26 M2 22 L6 26 L10 22"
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
				<div class="absolute top-1/2 -left-4 hidden -translate-y-1/2 sm:flex">
					<svg viewBox="0 0 32 12" class="w-8 text-muted-foreground/60">
						<path
							d="M32 6 H6 M10 2 L6 6 L10 10"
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
			<div in:fly={{ y: 30, duration: 600, delay: 0, easing: cubicInOut }}>
				<Card.Root
					class="relative h-full overflow-hidden rounded-xl border border-border bg-card p-6 transition-all duration-300 hover:border-primary/30 hover:shadow-lg hover:shadow-primary/5"
				>
					<div class="mb-4">
						<span class="text-sm font-black tracking-wider text-foreground uppercase"
							>Step - 01</span
						>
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
			</div>

			<!-- Step 02 -->
			<div in:fly={{ y: 30, duration: 600, delay: 100, easing: cubicInOut }}>
				<Card.Root
					class="relative h-full overflow-hidden rounded-xl border border-border bg-card p-6 transition-all duration-300 hover:border-primary/30 hover:shadow-lg hover:shadow-primary/5"
				>
					<div class="mb-4">
						<span class="text-sm font-black tracking-wider text-foreground uppercase"
							>Step - 02</span
						>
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
						Wireframes and architecture plan in few days.
					</p>
				</Card.Root>
			</div>

			<!-- Step 03 -->
			<div in:fly={{ y: 30, duration: 600, delay: 200, easing: cubicInOut }}>
				<Card.Root
					class="relative h-full overflow-hidden rounded-xl border border-border bg-card p-6 transition-all duration-300 hover:border-primary/30 hover:shadow-lg hover:shadow-primary/5"
				>
					<div class="mb-4">
						<span class="text-sm font-black tracking-wider text-foreground uppercase"
							>Step - 03</span
						>
					</div>
					<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50 p-4">
						<div class="w-full rounded-lg border border-border bg-background p-3 font-mono text-xs">
							<div class="mb-1 text-muted-foreground">
								<span class="text-primary/500">sprint</span>(<span class="text-foreground"
									>week</span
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
						Weekly sprints. You see working code every Friday.
					</p>
				</Card.Root>
			</div>

			<!-- Step 04 -->
			<div in:fly={{ y: 30, duration: 600, delay: 300, easing: cubicInOut }}>
				<Card.Root
					class="relative h-full overflow-hidden rounded-xl border border-border bg-card p-6 transition-all duration-300 hover:border-primary/30 hover:shadow-lg hover:shadow-primary/5"
				>
					<div class="mb-4">
						<span class="text-sm font-black tracking-wider text-foreground uppercase"
							>Step - 04</span
						>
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
								<circle
									cx="50"
									cy="40"
									r="8"
									stroke="var(--primary)"
									stroke-width="2"
									fill="none"
								/>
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
						We deploy and provide 30 days free support.
					</p>
				</Card.Root>
			</div>

			<!-- CTA Card (spans 2 columns) -->
			<div
				in:fly={{ y: 30, duration: 600, delay: 400, easing: cubicInOut }}
				class="md:col-span-2 lg:col-span-2"
			>
				<div
					class="flex h-full items-center justify-center rounded-xl bg-primary p-8 transition-transform duration-300 hover:scale-[1.01] md:p-10"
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
							<IconVideo class="size-5" />
							Book Free Strategy Call
						</Button>

						<div class="mt-6 flex flex-wrap items-center justify-center gap-3">
							<!-- WhatsApp -->
							<a
								href="https://api.whatsapp.com/send?phone=919350167284"
								class="flex items-center gap-2 rounded-lg bg-primary-foreground/10 px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary-foreground/20"
							>
								<IconBrandWhatsapp class="size-4" />
								<span>Send a Message</span>
							</a>

							<!-- Email -->
							<a
								href="mailto:hello@raviraj.xyz"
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
	</div>
</section>

<section id="services" class="bg-background py-16 md:py-24">
	<div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<h2 class="mb-2 text-3xl font-black tracking-tight text-foreground uppercase md:text-4xl">
				What We Provide
			</h2>
			<p class="mx-auto mt-4 max-w-2xl text-base text-muted-foreground md:text-lg">
				End-to-end development services tailored to your goals.
			</p>
		</div>

		<Card.Root class="relative overflow-hidden rounded-xl border border-border bg-card p-6 md:p-8">
			<div class="grid grid-cols-1 gap-8 md:grid-cols-3">
				{#each services as service, i (service.title)}
					<div
						in:fly={{ y: 30, duration: 600, delay: i * 150, easing: cubicInOut }}
						class="group flex h-full flex-col"
					>
						<div class="mb-4">
							<h3 class="mb-2 text-base font-black tracking-wide text-foreground uppercase">
								{service.title}
							</h3>
						</div>
						<div class="mb-6 flex h-40 items-center justify-center rounded-lg bg-muted/50">
							<div class="flex gap-3">
								{#each service.icons as Icon, iconIndex}
									<div
										class="flex size-12 items-center justify-center rounded-xl border transition-all duration-300 group-hover:scale-110 {iconIndex ===
										0
											? 'border-primary/30 bg-primary/5'
											: 'border-border bg-background'}"
									>
										<Icon
											class="size-5 transition-colors duration-300 {iconIndex === 0
												? 'text-primary'
												: 'text-muted-foreground group-hover:text-primary'}"
										/>
									</div>
								{/each}
							</div>
						</div>
						<p class="text-sm leading-relaxed text-muted-foreground">
							{service.description}
						</p>
					</div>
				{/each}
			</div>
		</Card.Root>
	</div>
</section>

<section id="founder" class="bg-background py-16 md:py-24">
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
						Talk With me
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
</section>
