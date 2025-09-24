<script lang="ts">
  // Example content you can tweak
  const stats = [
    { label: 'Active Users', value: '12k+' },
    { label: 'Communities', value: '230+' },
    { label: 'Uptime', value: '99.98%' },
    { label: 'Open Source Projects', value: '18' }
  ];

  const values = [
    {
      title: 'User-First',
      desc: 'We obsess over clarity, speed, and accessibility for everyone.'
    },
    {
      title: 'Build in the Open',
      desc: 'We share our work, learnings, and tools with the community.'
    },
    {
      title: 'Quality at Speed',
      desc: 'Ship fast, test thoroughly, and refine continuously.'
    }
  ];

  const team = [
    { name: 'Ariya Chen', role: 'Founder & CEO', initials: 'AC' },
    { name: 'Marco Ruiz', role: 'CTO', initials: 'MR' },
    { name: 'Linh Tran', role: 'Design Lead', initials: 'LT' },
    { name: 'Kenji Sato', role: 'Platform Engineer', initials: 'KS' }
  ];
</script>

<svelte:head>
  <title>About — YourApp</title>
  <meta name="description" content="Learn about our mission, values, and the team behind YourApp." />
</svelte:head>

<!-- Page wrapper -->
<div class="min-h-screen bg-white text-zinc-800 dark:bg-zinc-950 dark:text-zinc-100">

  <!-- Hero -->
  <section class="relative overflow-hidden">
    <div class="absolute inset-0 -z-10 blur-2xl opacity-30 dark:opacity-20"
         aria-hidden="true">
      <div class="h-64 w-64 rounded-full bg-gradient-to-tr from-indigo-400 via-sky-400 to-emerald-400 absolute -top-16 -left-10"></div>
      <div class="h-72 w-72 rounded-full bg-gradient-to-tr from-fuchsia-400 via-violet-400 to-blue-400 absolute bottom-0 right-0"></div>
    </div>

    <div class="mx-auto max-w-6xl px-6 pt-20 pb-12 md:pt-28 md:pb-16">
      <p class="mb-3 inline-flex items-center gap-2 rounded-full border border-zinc-200/70 px-3 py-1 text-xs font-medium text-zinc-600 backdrop-blur
                 dark:border-zinc-800/70 dark:text-zinc-300">
        <span class="h-2 w-2 rounded-full bg-emerald-500"></span> Since 2022
      </p>
      <h1 class="text-3xl font-bold tracking-tight sm:text-4xl md:text-5xl">
        We build tools that help people connect and create.
      </h1>
      <p class="mt-4 max-w-2xl text-base text-zinc-600 dark:text-zinc-400">
        YourApp is a community platform focused on fast, delightful experiences.
        Our stack is simple, our standards are high, and our roadmap is public.
      </p>

      <div class="mt-6 flex flex-wrap gap-3">
        <a href="/"
           class="inline-flex items-center rounded-xl border border-zinc-200 px-4 py-2 text-sm font-medium hover:bg-zinc-50
                  dark:border-zinc-800 dark:hover:bg-zinc-900">
          Home
        </a>
        <a href="/contact"
           class="inline-flex items-center rounded-xl bg-zinc-900 px-4 py-2 text-sm font-medium text-white hover:opacity-90
                  dark:bg-white dark:text-zinc-900">
          Contact Us
        </a>
      </div>
    </div>
  </section>

  <!-- Stats -->
  <section class="mx-auto max-w-6xl px-6 py-10 md:py-14">
    <div class="grid grid-cols-2 gap-6 rounded-2xl border border-zinc-200 p-6 md:grid-cols-4 md:gap-8 md:p-8
                dark:border-zinc-800">
      {#each stats as s}
        <div class="text-center">
          <div class="text-2xl font-semibold md:text-3xl">{s.value}</div>
          <div class="mt-1 text-sm text-zinc-600 dark:text-zinc-400">{s.label}</div>
        </div>
      {/each}
    </div>
  </section>

  <!-- Mission -->
  <section class="mx-auto max-w-6xl px-6 py-10 md:py-16">
    <div class="grid items-center gap-10 md:grid-cols-2">
      <div>
        <h2 class="text-2xl font-semibold md:text-3xl">Our Mission</h2>
        <p class="mt-4 text-zinc-600 dark:text-zinc-400">
          Empower creators and communities with software that’s fast, accessible, and a joy to use.
          We believe great experiences come from a relentless focus on fundamentals—performance,
          clarity, and craft.
        </p>
        <ul class="mt-6 space-y-3 text-zinc-700 dark:text-zinc-300">
          <li class="flex items-start gap-3">
            <span class="mt-1 inline-block h-2 w-2 rounded-full bg-emerald-500"></span>
            Accessible by default
          </li>
          <li class="flex items-start gap-3">
            <span class="mt-1 inline-block h-2 w-2 rounded-full bg-indigo-500"></span>
            Private and secure
          </li>
          <li class="flex items-start gap-3">
            <span class="mt-1 inline-block h-2 w-2 rounded-full bg-fuchsia-500"></span>
            Built with and for the community
          </li>
        </ul>
      </div>

      <!-- Illustration -->
      <div class="relative">
        <div class="aspect-[4/3] w-full rounded-2xl border border-zinc-200 bg-gradient-to-tr from-zinc-50 to-zinc-100 p-6
                    shadow-sm dark:border-zinc-800 dark:from-zinc-900 dark:to-zinc-950">
          <div class="grid h-full w-full place-items-center rounded-xl border border-dashed border-zinc-300
                      dark:border-zinc-700">
            <span class="text-sm text-zinc-500 dark:text-zinc-400">Drop a product shot / diagram here</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Values -->
  <section class="mx-auto max-w-6xl px-6 py-10 md:py-16">
    <h2 class="text-2xl font-semibold md:text-3xl">What we value</h2>
    <div class="mt-6 grid gap-6 md:grid-cols-3">
      {#each values as v}
        <article class="rounded-2xl border border-zinc-200 p-6 shadow-sm transition hover:shadow-md
                        dark:border-zinc-800">
          <h3 class="text-lg font-medium">{v.title}</h3>
          <p class="mt-2 text-sm text-zinc-600 dark:text-zinc-400">{v.desc}</p>
        </article>
      {/each}
    </div>
  </section>

  <!-- Team -->
  <section class="mx-auto max-w-6xl px-6 py-10 md:py-16">
    <div class="md:flex md:items-end md:justify-between">
      <h2 class="text-2xl font-semibold md:text-3xl">Meet the team</h2>
      <p class="mt-2 text-zinc-600 dark:text-zinc-400 md:mt-0">
        Small, multidisciplinary, and remote-friendly.
      </p>
    </div>

    <div class="mt-6 grid gap-6 sm:grid-cols-2 md:grid-cols-4">
      {#each team as m}
        <div class="rounded-2xl border border-zinc-200 p-6 shadow-sm dark:border-zinc-800">
          <div class="flex items-center gap-4">
            <div class="grid h-12 w-12 place-items-center rounded-full bg-zinc-100 text-sm font-semibold
                        text-zinc-700 dark:bg-zinc-900 dark:text-zinc-200">
              {m.initials}
            </div>
            <div>
              <div class="font-medium">{m.name}</div>
              <div class="text-sm text-zinc-600 dark:text-zinc-400">{m.role}</div>
            </div>
          </div>
        </div>
      {/each}
    </div>
  </section>

  <!-- CTA -->
  <section class="mx-auto max-w-6xl px-6 pb-20 pt-8 md:pb-28">
    <div class="rounded-2xl border border-zinc-200 bg-gradient-to-tr from-zinc-50 to-white p-8 text-center shadow-sm
                dark:border-zinc-800 dark:from-zinc-900 dark:to-zinc-950">
      <h3 class="text-xl font-semibold md:text-2xl">Want to build with us?</h3>
      <p class="mx-auto mt-2 max-w-2xl text-sm text-zinc-600 dark:text-zinc-400">
        We’re hiring engineers, designers, and community leads who care about craft and user experience.
      </p>
      <div class="mt-5">
        <a href="/careers"
           class="inline-flex items-center rounded-xl bg-emerald-600 px-5 py-2.5 text-sm font-medium text-white hover:opacity-90">
          See open roles
        </a>
      </div>
    </div>
  </section>
</div>
