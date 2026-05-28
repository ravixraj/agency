<script>
	import { fly, fade } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';

	const name = 'Ravi Raj';
	const journey = [
		{
			type: 'work',
			title: 'Full Stack Developer',
			place: 'Freelance',
			period: 'Aug 2025 – Sep 2025',
			datetime: '2025-08/2025-09',
			description: 'Building production SaaS apps end-to-end, from DB schema to deployed UI.'
		},
		{
			type: 'work',
			title: 'Indie Hacking',
			place: 'Work on my Startup',
			period: '2026 – Present',
			datetime: '2026',
			description:
				'Shipped 2 startups and learn lots of things communcation, markiting, ship fast project.'
		}
	];

	// @ts-ignore
	function stagger(index, base = 0, step = 80) {
		return base + index * step;
	}
</script>

<svelte:head>
	<title>{name}, Software Engineer</title>
	<meta
		name="description"
		content="Self-taught developer working with TypeScript, Python and Rust. Building SaaS products and indie startups from Haryana, India."
	/>
</svelte:head>

<div class="mx-auto max-w-2xl space-y-10 px-4 py-10">
	<!-- ── IDENTITY ──────────────────────────────────────────────── -->
	<header
		in:fly={{ y: 12, duration: 400, delay: 0, easing: cubicOut }}
		class="flex items-start gap-5"
	>
		<img
			in:fade={{ duration: 350, delay: 60 }}
			src="/ravi.jpg"
			alt="{name}"
			width="80"
			height="80"
			class="h-20 w-20 shrink-0 rounded-2xl border border-border object-cover"
		/>

		<div class="min-w-0 flex-1">
			<div
				in:fly={{ y: 8, duration: 350, delay: 80, easing: cubicOut }}
				class="flex flex-wrap items-center gap-2"
			>
				<h1 class="text-xl font-semibold text-foreground">{name}</h1>
			</div>

			<p
				in:fly={{ y: 6, duration: 300, delay: 150, easing: cubicOut }}
				class="mt-0.5 text-sm text-muted-foreground"
			>
				SDE
			</p>

			<p
				in:fly={{ y: 6, duration: 300, delay: 210, easing: cubicOut }}
				aria-label="Location"
				class="mt-2 flex items-center gap-1 text-xs text-muted-foreground"
			>
				<svg
					aria-hidden="true"
					width="11"
					height="11"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				>
					<path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0 1 18 0z" />
					<circle cx="12" cy="10" r="3" />
				</svg>
				Remote
			</p>
		</div>

		<div
			in:fly={{ x: 20, duration: 400, delay: 300, easing: cubicOut }}
			class="hover:translate-x-0.9 ml-auto transition-transform sm:flex"
		>
			<a
				href="https://twitter.com/messages/compose?recipient_id=eravitw"
				target="_blank"
				rel="noopener noreferrer"
				class="group sm:text-md relative inline-flex items-center gap-1.5 text-sm font-semibold text-foreground/70 transition-colors hover:text-foreground"
			>
				<span>Work/Collab? DM me</span>
				<span
					class="absolute bottom-0 left-1/2 h-0.5 w-0 -translate-x-1/2 bg-primary/60 transition-all duration-500 ease-out group-hover:w-full"
					aria-hidden="true"
				></span>
			</a>
		</div>
	</header>

	<!-- ── BIO ───────────────────────────────────────────────────── -->
	<section
		in:fly={{ y: 10, duration: 350, delay: 320, easing: cubicOut }}
		aria-label="About"
		class="space-y-3 text-sm leading-relaxed text-muted-foreground"
	>
		<p>
			I'm a
			<strong class="font-medium text-foreground/90">self-taught developer</strong>
			and most of what I've learned comes from
			<strong class="font-medium text-foreground/90">
				hands-on projects, technical blogs, and learning from people around me
			</strong>.
		</p>

		<p>
			I mainly work with
			<code class="decoration-grey/50 rounded bg-muted px-1 underline underline-offset-4">
				TypeScript, Python or Rust
			</code>
			on a daily basis, and I'm comfortable owning the entire stack.
		</p>

		<p>
			Beyond tech, I like to explore things that bring me peace and spark my curiosity —
			<strong class="font-medium text-foreground/90">
				cooking, chess, cricket, traveling, and painting
			</strong>.
		</p>

		<address class="not-italic">
			<nav aria-label="Contact">
				Contact:
				<a
					href="https://github.com/ravixraj"
					target="_blank"
					rel="noopener noreferrer"
					class="decoration-grey/50 rounded bg-muted px-1 underline underline-offset-4"
				>
					Github
				</a>
				|
				<a
					href="https://x.com/eravitw"
					target="_blank"
					rel="noopener noreferrer"
					class="decoration-grey/50 rounded bg-muted px-1 underline underline-offset-4"
				>
					Twitter
				</a>
				|
				<a
					href="mailto:hello@raviraj.xyz"
					class="decoration-grey/50 rounded bg-muted px-1 underline underline-offset-4"
				>
					Gmail
				</a>
			</nav>
		</address>
	</section>

	<div in:fade={{ duration: 400, delay: 1480 }} class="h-px bg-border" role="separator"></div>

	<!-- ── PROOF OF WORK ─────────────────────────────────────────── -->
	<section
		in:fly={{ y: 10, duration: 350, delay: 1520, easing: cubicOut }}
		class="space-y-4"
		aria-label="Skills"
	>
		<h2 class="text-xs text-center font-semibold tracking-widest text-muted-foreground/60 uppercase">
			Proof of Work & Skill
		</h2>

		<ul class="m-0 flex items-center justify-center list-none flex-wrap gap-2 pb-4" role="list" aria-label="Technologies">
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/typescript/3178C6" alt="TypeScript" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/python/3776AB" alt="Python" /></li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/rust/DE5C43" alt="Rust" /></li>
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/nodedotjs/339933" alt="Node.js" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/bun/FBF0DF" alt="Bun" /></li>
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/react/61DAFB" alt="React Native" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/svelte/FF3E00" alt="Svelte" /></li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/hono/E36002" alt="Hono" /></li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/fastapi/009688" alt="FastAPI" /></li>
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/drizzle/22C55E" alt="Drizzle ORM" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/sqlite/003B57" alt="SQLite" /></li>
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/postgresql/336791" alt="PostgreSQL" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/docker/2496ED" alt="Docker" /></li>
			<li>
				<img class="size-6" src="https://cdn.simpleicons.org/cloudflare/F38020" alt="Cloudflare" />
			</li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/postman/FF6A00" alt="Postman" /></li>
			<li><img class="size-6" src="https://cdn.simpleicons.org/n8n/EA4B71" alt="n8n" /></li>
		</ul>

		<div in:fly={{ y: 8, duration: 350, delay: 1600, easing: cubicOut }} class="pt-2">
			<a
				href="https://github.com/ravixraj"
				target="_blank"
				rel="noopener noreferrer"
				class="block overflow-hidden rounded-lg border border-border p-3 transition-colors hover:border-primary/30"
			>
				<p class="mb-2 text-xs font-medium text-muted-foreground/60">GitHub Contributions</p>
				<img
					src="https://ghchart.rshah.org/ravixraj"
					alt="GitHub contribution chart for raviraj"
					class="w-full"
					loading="lazy"
				/>
			</a>
		</div>
	</section>

	<div in:fade={{ duration: 400, delay: 620 }} class="h-px bg-border" role="separator"></div>

	<!-- ── JOURNEY ───────────────────────────────────────────────── -->
	<section
		in:fly={{ y: 10, duration: 350, delay: 660, easing: cubicOut }}
		class="space-y-5"
		aria-label="Career journey"
	>
		<h2 class="text-xs text-center font-semibold tracking-widest text-muted-foreground/60 uppercase">
			Journey
		</h2>

		<ol class="relative m-0 ml-3 list-none p-0">
			<div
				in:fade={{ duration: 500, delay: 720 }}
				class="absolute top-2 bottom-2 left-0 w-px bg-border"
				aria-hidden="true"
			></div>

			{#each journey as item, i (item.title)}
				<li
					in:fly={{ y: 10, duration: 320, delay: stagger(i, 740, 100), easing: cubicOut }}
					class="relative pb-7 pl-6 last:pb-0"
				>
					<div
						in:fade={{ duration: 200, delay: stagger(i, 780, 100) }}
						aria-hidden="true"
						class="absolute top-1.75 left-0 h-2 w-2 -translate-x-1/2 rounded-full border
              {item.type === 'work'
							? 'border-primary/60 bg-primary/10'
							: 'border-muted-foreground/40 bg-muted-foreground/10'}"
					></div>

					<article>
						<div class="flex flex-wrap items-start justify-between gap-4">
							<div>
								<h3 class="text-sm font-medium text-foreground">{item.title}</h3>
								<p class="mt-0.5 text-xs text-muted-foreground">{item.place}</p>
							</div>
							<div class="flex flex-col items-end gap-1">
								<time
									datetime={item.datetime}
									class="font-mono text-xs whitespace-nowrap text-muted-foreground/60"
								>
									{item.period}
								</time>
								<span
									class="rounded border px-1.5 py-0.5 text-[10px]
                  {item.type === 'work'
										? 'border-primary/20 text-primary/60'
										: 'border-border text-muted-foreground/50'}"
								>
									{item.type === 'work' ? 'Work' : 'Education'}
								</span>
							</div>
						</div>

						{#if item.description}
							<p class="mt-1.5 text-xs leading-relaxed text-muted-foreground/70">
								{item.description}
							</p>
						{/if}
					</article>
				</li>
			{/each}
		</ol>
	</section>
</div>
