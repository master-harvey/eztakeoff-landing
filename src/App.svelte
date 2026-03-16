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
    <div class="nav-brand">
      <p class="logo">EZTakeoff</p>
    </div>
    <p></p>
    <div class="nav-actions">
      <a class="get-started" href="https://app.eztakeoff.site">Get Started</a>
      <button class="theme-toggle" on:click={toggleTheme} aria-label="Toggle dark mode">
        {#if theme === 'light'}
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M21.75 15.5a.75.75 0 0 1-.1.5 9.27 9.27 0 0 1-7.9 4.37A9.25 9.25 0 0 1 4.5 11.12a9.27 9.27 0 0 1 5.63-8.5.75.75 0 0 1 1 .87 7.5 7.5 0 0 0 9.38 9.38.75.75 0 0 1 1.24.63Z"/></svg>
        {:else}
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4" stroke="none"/><line x1="12" y1="2" x2="12" y2="5"/><line x1="12" y1="19" x2="12" y2="22"/><line x1="4.93" y1="4.93" x2="6.34" y2="6.34"/><line x1="17.66" y1="17.66" x2="19.07" y2="19.07"/><line x1="2" y1="12" x2="5" y2="12"/><line x1="19" y1="12" x2="22" y2="12"/><line x1="4.93" y1="19.07" x2="6.34" y2="17.66"/><line x1="17.66" y1="6.34" x2="19.07" y2="4.93"/></svg>
        {/if}
      </button>
    </div>
  </nav>

  <header class="hero">
    <div class="hero-content">
      <h1>Completely free Takeoff software, no login required</h1>
      <p class="lead">
        EZTakeoff lets estimators and field teams draw on plan sets to create length/perimeter, and area estimations, as well as count measurements.
        Quantities can be exported to excel format along with an annotated PDF. Projects can be saved to a zip file that contains everything and allows you to pick up right were you left off or share with a team member.
        This tool makes it more affordable and easier than ever to get started making bids and sharing takeoffs with your team.
      </p>
      <div class="hero-actions">
        <a class="primary" href="https://app.eztakeoff.site">Open the app</a>
      </div>
    </div>
    <div class="hero-panel">
      <img src="/eztakeoff-screenshot.png" alt="EZTakeoff application screenshot" class="hero-screenshot" />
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
      <h2>Save your session, export your takeoff, and hand it off instantly.</h2>
      <p>
        EZTakeoff keeps your team aligned with the measurements you trust. Zip the plan state, keep it offline, and deliver
        annotated PDFs and Excel sheets without building another toolchain.
      </p>
    </div>
    <a class="cta-link" href="https://app.eztakeoff.site">
      Get Started ↗
    </a>
  </section>

  <footer class="footer">
    <div>
      <h2>EZTakeoff runs free, donations keep it healthy.</h2>
      <p>
        No subscriptions needed, no account, always ready in the browser. If you find the tool valuable, a small donation
        keeps the service updated and growing.
      </p>
      <a class="donation-link" href="https://www.buymeacoffee.com/ianharvey" target="_blank" rel="noreferrer">Visit my Buy Me a Coffee page</a>
    </div>
    <div class="donation-widget" bind:this={donationButtonContainer}></div>
  </footer>
</div>
