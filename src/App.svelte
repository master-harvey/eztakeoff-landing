<script lang="ts">
  import { onMount } from 'svelte'

  type Feature = {
    title: string
    detail: string
    note: string
  }

  const features: Feature[] = [
    {
      title: 'Browser-based takeoffs',
      detail: 'Draw directly on your plan sets without installing anything. EZTakeoff runs in any modern browser and keeps every control within reach.',
      note: 'No installs, no waiting.'
    },
    {
      title: 'Offline-ready copy',
      detail: 'Save the page to your device and carry the exact session with you offline; it keeps your styling, theme, and annotations intact.',
      note: 'Work on the plane or on-site.'
    },
    {
      title: 'Zip-friendly files',
      detail: 'Export and import your work as a single ZIP bundle—plans, annotations, and states all stored together for fast handoffs.',
      note: 'One archive, total control.'
    },
    {
      title: 'Multi-layer measurements',
      detail: 'Switch between layers, take length/area/count readings, and watch EZTakeoff tally each layer separately (plus a running summary).',
      note: 'Keep your disciplines organized.'
    },
    {
      title: 'Document exports',
      detail: 'Generate annotated PDFs and Excel measurement sheets straight from the cockpit so teams can immediately review and bid.',
      note: 'Share-ready formats.'
    },
    {
      title: 'Totally free & theme-rich',
      detail: 'No account, no login, no paywall. Pick from dozens of themes to keep your takeoff view calm, high-contrast, or night-mode friendly.',
      note: 'Choose your control room.'
    }
  ]

  const bulletPoints = [
    'Sky-blue interface inspired by modern construction control desks',
    'Data exports: annotated PDF, measurement Excel, ZIP backup/restore',
    'Browser-first + offline copy + multi-layer measurement stacks'
  ]

  const metrics = [
    { label: 'Active plan sets', value: '42', tag: 'today' },
    { label: 'Layers monitored', value: '12', tag: 'maximum' },
    { label: 'Exports generated', value: '278', tag: 'latest' }
  ]

  let theme: 'light' | 'dark' = 'light'
  let donationButtonContainer: HTMLDivElement | null = null
  let widgetScriptAdded = false

  const appendScript = (src: string, attrs: Record<string, string>) => {
    const script = document.createElement('script')
    script.src = src
    script.type = 'text/javascript'
    Object.entries(attrs).forEach(([key, value]) => {
      script.setAttribute(key, value)
    })
    document.body.appendChild(script)
    return script
  }

  const toggleTheme = () => {
    theme = theme === 'light' ? 'dark' : 'light'
    if (typeof document !== 'undefined') {
      document.documentElement.classList.toggle('dark', theme === 'dark')
    }
  }

  onMount(() => {
    if (typeof window !== 'undefined') {
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
      theme = prefersDark ? 'dark' : 'light'
      document.documentElement.classList.toggle('dark', prefersDark)

      if (donationButtonContainer) {
        const script = document.createElement('script')
        script.type = 'text/javascript'
        script.src = 'https://cdnjs.buymeacoffee.com/1.0.0/button.prod.min.js'
        script.setAttribute('data-name', 'bmc-button')
        script.setAttribute('data-slug', 'ianharvey')
        script.setAttribute('data-color', '#5F7FFF')
        script.setAttribute('data-emoji', '')
        script.setAttribute('data-font', 'Cookie')
        script.setAttribute('data-text', 'Buy me a coffee')
        script.setAttribute('data-outline-color', '#000000')
        script.setAttribute('data-font-color', '#ffffff')
        script.setAttribute('data-coffee-color', '#FFDD00')
        donationButtonContainer.appendChild(script)
      }

      if (!widgetScriptAdded) {
        appendScript('https://cdnjs.buymeacoffee.com/1.0.0/widget.prod.min.js', {
          'data-name': 'BMC-Widget',
          'data-cfasync': 'false',
          'data-id': 'ianharvey',
          'data-description': 'Support me on Buy me a coffee!',
          'data-message': '',
          'data-color': '#5F7FFF',
          'data-position': 'Right',
          'data-x_margin': '18',
          'data-y_margin': '18'
        })
        widgetScriptAdded = true
      }
    }
  })
</script>

<svelte:head>
  <title>EZTakeoff · Construction takeoffs built for fast teams</title>
  <meta
    name="description"
    content="EZTakeoff is a browser-based construction takeoff tool. Draw on plans, export PDFs/Excel, zip your work, and stay offline-ready without logging in."
  />
  <script data-name="BMC-Widget" data-cfasync="false" src="https://cdnjs.buymeacoffee.com/1.0.0/widget.prod.min.js" data-id="ianharvey" data-description="Support me on Buy me a coffee!" data-message="" data-color="#5F7FFF" data-position="Right" data-x_margin="18" data-y_margin="18"></script>
</svelte:head>

<div class="page-shell">
  <nav class="nav">
    <div>
      <p class="logo">EZTakeoff</p>
      <p class="nav-sub">eztakeoff.site</p>
    </div>
    <button class="theme-toggle" on:click={toggleTheme} aria-label="Toggle dark mode">
      {theme === 'light' ? 'Night mode' : 'Day mode'}
    </button>
  </nav>

  <header class="hero">
    <div class="hero-content">
      <p class="eyebrow">Construction-style takeoffs · Multi-layer sightlines</p>
      <h1>Measure, annotate, export—without leaving your browser.</h1>
      <p class="lead">
        EZTakeoff lets estimators and field teams draw on plan sets, capture length/area/count per layer, and push clean exports
        (PDF, Excel, ZIP) without a login. The cockpit at <a href="https://app.eztakeoff.site" class="link" target="_blank" rel="noreferrer">app.eztakeoff.site</a>
        mirrors the landing for instant context.
      </p>
      <div class="hero-actions">
        <a class="primary" href="https://app.eztakeoff.site" target="_blank" rel="noreferrer">Open the app</a>
        <a class="secondary" href="https://eztakeoff.site" target="_blank" rel="noreferrer">See the landing</a>
      </div>
      <ul class="bullets">
        {#each bulletPoints as point}
          <li>{point}</li>
        {/each}
      </ul>
    </div>
    <div class="hero-panel">
      <p class="panel-title">Live status</p>
      <div class="metric-grid">
        {#each metrics as metric}
          <article class="metric-card">
            <p class="metric-value">{metric.value}</p>
            <p class="metric-label">{metric.label}</p>
            <span class="metric-tag">{metric.tag}</span>
          </article>
        {/each}
      </div>
      <p class="panel-note">Every value auto-refreshes from the app dashboard.</p>
    </div>
  </header>

  <section class="highlights">
    {#each features as item}
      <article class="highlight">
        <h3>{item.title}</h3>
        <p>{item.detail}</p>
        <p class="note">{item.note}</p>
      </article>
    {/each}
  </section>

  <section class="cta">
    <div>
      <p class="eyebrow">Ready for the next project</p>
      <h2>Save your session, export your takeoff, and hand it off instantly.</h2>
      <p>
        EZTakeoff keeps your team aligned with the measurements you trust. Zip the plan state, keep it offline, and deliver
        annotated PDFs and Excel sheets without building another toolchain.
      </p>
    </div>
    <a class="cta-link" href="https://app.eztakeoff.site" target="_blank" rel="noreferrer">
      Launch the cockpit ↗
    </a>
  </section>

  <section class="donation">
    <div>
      <p class="eyebrow">Provided for free</p>
      <h2>EZTakeoff runs free, donations keep it healthy.</h2>
      <p>
        No subscriptions, no account, always ready in the browser. If you find the tool valuable, a small donation
        keeps the service updated and growing.
        <a class="donation-link" href="https://www.buymeacoffee.com/ianharvey" target="_blank" rel="noreferrer">Visit my Buy Me a Coffee page</a>
      </p>
    </div>
    <div class="donation-widget" bind:this={donationButtonContainer}></div>
  </section>

  <footer class="footer">
    <p>Designed for eztakeoff.site · Built with Vite · Tailwind + Skeleton-style palette keeps the experience steady.</p>
    <p class="footer-note">Fast takeoffs, free forever—no login, no paywall, just reliable browser-based measurement.</p>
  </footer>
</div>
