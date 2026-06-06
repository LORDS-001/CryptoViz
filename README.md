# CryptoViz — HTML Edition
Real-Time Crypto Trading & Analytics Dashboard

A zero-dependency, single-file cryptocurrency analytics dashboard built with vanilla HTML, CSS, and JavaScript. No build tools. No frameworks. No backend. Open the file in a browser and it runs.


Table of Contents

Overview
Quick Start
Pages & Features
Sidebar Navigation
Live Interactions
File Structure
Design System
JavaScript Architecture
Chart Rendering Engine
Data Layer
Browser Support
Extending the Project


Overview
CryptoViz is a fully self-contained single HTML file that delivers a professional-grade crypto intelligence dashboard. Six pages are navigable via a collapsible sidebar — covering a main overview, market cap analytics, token flow tracking, whale transaction monitoring, blockchain network health, and market dominance breakdowns.
All charts are rendered with the native Canvas 2D API — no chart library required. All data is generated client-side using a seeded pseudo-random walk, so the app runs completely offline after the initial font load.

Quick Start
No installation. No terminal. No dependencies.
bash# Option 1 — just open it
open cryptoviz.html

# Option 2 — serve locally (avoids font CORS on some systems)
npx serve .
# or
python3 -m http.server 8080
Then visit http://localhost:8080/cryptoviz.html.

Note: An internet connection is only needed on first load to fetch DM Sans and JetBrains Mono from Google Fonts. All functionality runs entirely offline after that.


Pages & Features
Dashboard
The central overview — all key metrics visible at a glance.

4 metric cards — Market Cap, 24h Volume, Gas Price (Gwei), Active Addresses. Each card has a color-coded right-border accent stripe and is clickable to navigate to the relevant detail page.
Market Dominance donut — Canvas-drawn pie chart with percentage labels and a color legend. Clicking navigates to the Dominance page.
Token Flows bar chart — Grouped inflow/outflow bars for 8 assets. Toggle between Inflows and Outflows mode without leaving the page.
Whale Movements panel — Canvas area chart of 24-hour transaction volume with the 3 most recent large transactions listed below.
Network Activity panel — Dual-line canvas chart (Transaction TPS + Block Time) across 7 days, with a 3-stat summary grid beneath it.
4 stat mini-cards — Total Value Locked, DEX Volume, and similar KPIs, each with an inline canvas sparkline.
Token Flows table — The 5 most recent transactions with type tag, token name, amount, USD value, truncated addresses, and relative timestamp.

Market Cap

4 metric cards — Total Market Cap, BTC Dominance, ETH Dominance, Alt Season Index.
History area chart — Switchable between 7D / 1M / 3M / 1Y. Each timeframe regenerates the canvas chart.
Distribution donut — Donut chart with percentage labels baked into each segment.
Market Cap Heatmap — 8-coin grid. Each cell uses color intensity to represent 24h change magnitude. Filterable by All / Layer 1 / DeFi / Stablecoins (UI controls wired, visual filter).

Token Flows

4 metric cards — Total Inflows, Total Outflows, Net Flow, Transaction count.
Full-width bar chart — Switchable between Inflows, Outflows, and Net views.
Complete transactions table — All 8 sample transactions. Live-searchable by token name, from-address, or to-address. Filterable by All / Inflow / Outflow.

Whale Movements

4 metric cards — Total Volume, Transaction Count, Average Size, Largest TX.
24h volume area chart — Canvas-rendered with dot markers at each data point.
By Exchange bars — 5-exchange horizontal progress bar breakdown with animated fill.
Full transactions table — All 7 whale transactions, searchable and filterable by token (BTC / ETH) or direction (Incoming / Outgoing).

Network Activity

4 metric cards — TPS, Avg Block Time, Hash Rate, Gas Price.
ComposedChart — TPS area + Block Time line on the same canvas, dual-axis, 7-day span.
Network Health panel — Per-chain uptime percentage and TPS for Ethereum, Bitcoin, Solana, and BNB Chain with animated progress bars.
Tabbed detail chart — Tabs for TPS / Block Times / Gas Fees / Nodes. Each tab renders a fresh 30-point canvas area chart with its own seeded dataset.

Market Dominance

Multi-line history chart — BTC, ETH, BNB, SOL plotted over 30 days on the same canvas.
Donut chart — Current distribution with proportional segments.
Asset Breakdown table — Dominance %, market cap, 24h change, and a per-row 14-point inline sparkline for each of the top 5 assets. Sparklines are canvas-drawn inline with the table row.


Sidebar Navigation
The sidebar is the primary navigation surface and supports two states:
StateWidthBehaviourExpanded240pxFull labels, live price strip, section headings, user cardCollapsed64pxIcon-only; labels and prices hidden; hover shows a floating tooltip
Sidebar contents (expanded):

Logo + brand name
Live price strip — BTC, ETH, SOL with real-time price and percentage change, updated every 4 seconds
Main Menu — Dashboard, Market Cap, Token Flows, Whale Movements, Network Activity, Dominance. Active page indicated by a teal left-border stripe and tinted background.
Tools section — Portfolio, Alerts (red badge showing count), Settings
User card — avatar initials, name, and role at the bottom

Toggle: A circular button sits on the right edge of the sidebar. Clicking it slides between states with a 250ms cubic-bezier transition. Charts re-render after the transition completes to fit the new content area width.

Live Interactions
InteractionBehaviourClick metric cardNavigates to the relevant detail pageClick any panelNavigates to that panel's detail pageSidebar toggleSmooth width animation; chart redraw after transitionHover nav item (collapsed)Floating label tooltip appearsInflows / Outflows toggleRe-renders bar chart for the selected modeTimeframe buttons (7D / 1M / 3M / 1Y)Regenerates history chart data and redraws canvasNetwork tab (TPS / Blocks / Fees / Nodes)Renders a new 30-point chart per tabFilter buttons (All / Inflow / Outflow / BTC…)Filters visible table rows instantlySearch inputFilters table rows by token, address, or destination as you typeHover canvas chartTooltip shows data value at cursor positionLive price tickAll prices drift every 4 seconds; sidebar strip and topbar updateUTC clockUpdates every second in the topbarWindow resizeAll canvas charts re-render at new dimensionsHeatmap cell hoverscale(1.03) transform on hoverTable row hoverSubtle background highlightCard hovertranslateY(-2px) lift with border color brighteningProgress barsAnimate to their target width on page render

File Structure
cryptoviz.html          ← The entire application — one self-contained file
README.md               ← This file
Inside cryptoviz.html:
cryptoviz.html
├── <head>
│   ├── Google Fonts — DM Sans + JetBrains Mono
│   └── <style>
│       ├── CSS custom properties (design tokens)
│       ├── App shell layout (.app-shell, .sidebar, .main-area)
│       ├── Topbar
│       ├── Page system (.page, @keyframes fadeIn)
│       ├── Dashboard components (metric cards, mid-row, panels)
│       ├── Chart areas and canvas wrappers
│       ├── Tables, tags, badges, tabs
│       ├── Detail page layouts
│       └── Utility classes
└── <body>
    ├── .app-shell
    │   ├── <aside.sidebar>
    │   │   ├── .sidebar-toggle (collapse button)
    │   │   ├── .sidebar-logo
    │   │   ├── #sidebarPrices (live price strip)
    │   │   ├── .sidebar-nav (nav items)
    │   │   └── .sidebar-bottom (user card)
    │   └── .main-area
    │       ├── .topbar (#topbarBreadcrumb, #topbarPrices)
    │       └── .main-scroll
    │           ├── #page-dashboard
    │           ├── #page-marketcap
    │           ├── #page-tokenflows
    │           ├── #page-whale
    │           ├── #page-network
    │           └── #page-dominance
    └── <script>
        ├── Data constants (COINS, DOMINANCE, WHALE_TXS, FLOW_TXS)
        ├── Seeded random + genLine()
        ├── Canvas chart helpers (drawLineChart, drawBarChart, drawDonut)
        ├── resizeCanvas()
        ├── toggleSidebar()
        ├── navigate() — page switching + sidebar active sync + breadcrumb update
        ├── buildNavPrices() — sidebar + topbar price injection
        ├── renderDashboard() and per-section builders
        ├── renderMarketCapPage()
        ├── renderTokenFlowsPage()
        ├── renderWhalePage()
        ├── renderNetworkPage()
        ├── renderDominancePage()
        ├── liveUpdate() — price drift interval
        ├── resize listener
        └── init()

Design System
CSS Custom Properties
All visual tokens are defined on :root and used consistently throughout:
VariableValueUsage--bg#0d0f14Page background--bg2#13161eSidebar and topbar--bg3#181c26Inputs, badge backgrounds--card#161a23Panel / card background--card2#1c2030Tooltip background--border#232838Default panel borders--border2#2d3348Hover borders, tooltip borders--teal#00d4aaPrimary accent — active nav, charts, inflow--teal2#00b893Teal hover state--orange#f7931aBTC brand color, price display--red#e85454Negative change, outflow, alert badge--green#22c55ePositive change, inflow--blue#3b82f6Whale chart, blue stat card--purple#a855f7Active address accent--yellow#eab308BNB color--text#e2e8f0Primary body text--text2#94a3b8Secondary text, nav labels--text3#64748bMuted text, table headers--font'DM Sans', sans-serifAll UI text--mono'JetBrains Mono', monospaceAll numeric data
Typography
FontRoleWeightsDM SansNavigation, headings, labels, buttons, body copy300 · 400 · 500 · 600 · 700 · 800JetBrains MonoPrices, percentages, wallet addresses, timestamps, amounts300 · 400 · 500 · 600
Visual Conventions

Accent stripes — 3px colored right-border on dashboard metric cards indicating data category
Active nav indicator — 3px teal left-border ::before pseudo-element on the active .nav-item
Gradient fills — all area/line charts use a createLinearGradient top-to-transparent fill matching the line color
Glow effect — ctx.shadowColor + ctx.shadowBlur applied to primary chart lines before stroking
Card hover lift — transform: translateY(-2px) + border color transition via inline event listeners
Pulsing live dot — @keyframes pulse2 on a 6px green circle in the topbar
Page transitions — .page elements fade in with @keyframes fadeIn (opacity 0→1 + translateY 8px→0) on .active class assignment
Scrollbar — Custom 4px slim scrollbar styled to match the dark theme globally


JavaScript Architecture
The entire application logic lives in a single <script> block at the bottom of <body>. It is organized into clearly separated sections:
Navigation
jsnavigate(page)

Removes .active from all .page elements; adds it to #page-{page}
Syncs sidebar active state on all [data-page] nav items
Updates the topbar breadcrumb #topbarPageName
Scrolls .main-scroll to top
Calls renderPage(page) after a 50ms tick (allows DOM paint before canvas sizing)

jstoggleSidebar()

Toggles .collapsed on #sidebar
Calls renderPage() after 280ms (post-transition) to resize all canvases

Page Renderers
Each page has a dedicated render function called every time the page is navigated to:
FunctionResponsibilityrenderDashboard()Calls all 6 section builders for the dashboardbuildMetricCards()Injects the 4 top metric cards with click handlersbuildDonut()Draws the dominance donut via Canvas 2DbuildTokenFlowChart()Draws the inflow/outflow grouped bar chartbuildWhaleSection()Draws the whale area chart + injects the transaction listbuildNetworkChart()Draws the dual-line network chartbuildStatCards()Injects 4 mini-cards and draws a sparkline on eachbuildFlowsTable()Injects the 5-row token flows tablerenderMarketCapPage()Metric cards, history area chart, donut, heatmaprenderTokenFlowsPage()Metric cards, full bar chart, searchable/filterable tablerenderWhalePage()Metric cards, volume chart, exchange bars, filtered tablerenderNetworkPage()Metric cards, composed chart, health bars, tabbed chartrenderDominancePage()Multi-line chart, donut, asset breakdown table with sparklines
Live Updates
jsfunction liveUpdate() {
  COINS.forEach(c => {
    c.price *= (1 + (Math.random() - 0.499) * 0.001);
    c.chg   += (Math.random() - 0.5) * 0.05;
    c.chg    = Math.max(-20, Math.min(20, c.chg));
  });
  buildNavPrices();
}
setInterval(liveUpdate, 4000);
Mutates the COINS array in place and re-injects the sidebar and topbar price HTML every 4 seconds.
Resize Handling
jswindow.addEventListener('resize', () => {
  const active = document.querySelector('.page.active');
  if (active) renderPage(active.id.replace('page-', ''));
});
Re-renders the entire active page on window resize. resizeCanvas() is called inside every chart builder and reads the parent container's actual padded width before setting canvas.width.

Chart Rendering Engine
All charts are drawn with the native Canvas 2D API. No third-party chart library is used.
drawLineChart(ctx, W, H, datasets, labels, opts)
Renders one or more line series with:

5-row horizontal grid lines
Left Y-axis with smart number formatting ($1.2B, $450M, 32.5)
Bottom X-axis labels with auto step interval
Per-series gradient fill (color + '44' → color + '00')
Line stroke with shadowBlur glow
Optional dot markers
Multi-series legend in the top-left corner

drawBarChart(ctx, W, H, labels, inData, outData)
Renders grouped vertical bars:

Side-by-side green (inflow) and red (outflow) bars per label
5-row horizontal grid
Y-axis with $XM / $XB formatted labels
Bottom X-axis coin symbol labels

drawDonut(ctx, W, H, data, cx, cy, r, showLabels)
Renders a donut/pie chart:

Segments drawn with arc() + inner radius cutout
Optional percentage labels positioned at the midpoint of each segment's arc
paddingAngle-equivalent via slight arc inset

resizeCanvas(canvas)
jsfunction resizeCanvas(canvas) {
  const parent  = canvas.parentElement;
  const style   = getComputedStyle(parent);
  const pl      = parseFloat(style.paddingLeft)  || 0;
  const pr      = parseFloat(style.paddingRight) || 0;
  const w       = Math.max(100, (parent.clientWidth || 600) - pl - pr);
  canvas.width  = w;
  return w;
}
Reads the container's computed padding and subtracts it before setting canvas.width, preventing overflow in grid/flex layouts.

Data Layer
Seeded Pseudo-Random Walk
All chart data is generated deterministically using a Linear Congruential Generator:
jsfunction seedRand(seed) {
  let s = Math.abs(seed) % 99999 + 1;
  return () => {
    s = (s * 1664525 + 1013904223) & 0xffffffff;
    return (s >>> 0) / 0xffffffff;
  };
}

function genLine(base, n, vol, seed) {
  const r = seedRand(seed);
  const d = [];
  let v = base * (0.85 + r() * 0.3);
  for (let i = 0; i < n; i++) {
    v *= (1 + (r() - 0.49) * vol);
    v = Math.max(v, base * 0.4);
    d.push(v);
  }
  d[d.length - 1] = base;   // anchor final value to current price
  return d;
}
The same seed always produces the same shape. Switching pages, toggling the sidebar, or resizing the window never causes the chart to jump to a new random shape.
Tracked Assets
8 assets are tracked across all pages: BTC, ETH, SOL, BNB, XRP, ADA, DOGE, AVAX
Each coin object carries:
js{
  id:    'BTC',        // Identifier key
  name:  'Bitcoin',    // Display name
  sym:   'BTC',        // Ticker
  price: 67432.58,     // Current USD price (drifts via liveUpdate)
  chg:   2.34,         // 24h % change (drifts via liveUpdate)
  mcap:  1331,         // Market cap in USD billions
  vol:   42.1,         // 24h volume in USD billions
  color: '#f7931a',    // Brand color used in charts and icons
}

Browser Support
Requires a modern browser with Canvas 2D API support.
BrowserMinimum VersionStatusChrome90+✅ Fully supportedFirefox88+✅ Fully supportedSafari14+✅ Fully supportedEdge90+✅ Fully supportedInternet ExplorerAny❌ Not supported

Extending the Project
Connect a live price API
Replace the COINS array initialization with a fetch, and swap liveUpdate() for a polling interval:
jsasync function loadPrices() {
  const res  = await fetch('https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=8');
  const data = await res.json();
  data.forEach((coin, i) => {
    COINS[i].price = coin.current_price;
    COINS[i].chg   = coin.price_change_percentage_24h;
  });
  buildNavPrices();
  renderPage(document.querySelector('.page.active').id.replace('page-', ''));
}
setInterval(loadPrices, 30000);
loadPrices();
Add a candlestick chart
The Canvas 2D setup is already in place — extend drawLineChart with OHLC bar rendering using rectangle primitives (ctx.fillRect) for bodies and line primitives (ctx.moveTo / ctx.lineTo) for wicks.
Persist sidebar state
js// Save
localStorage.setItem('sidebar-collapsed', sidebar.classList.contains('collapsed'));

// Restore on init
if (localStorage.getItem('sidebar-collapsed') === 'true') sidebar.classList.add('collapsed');
Add more coins
Push additional entries to COINS following the schema above. The sidebar prices, tables, heatmap, and bar charts all iterate over COINS and will include the new entries automatically.
Split into separate files
For larger teams or projects requiring a build step, the natural split is:
index.html          ← Shell only (no inline styles or scripts)
css/
  variables.css     ← CSS custom properties
  layout.css        ← App shell, sidebar, topbar
  components.css    ← Cards, tables, charts, badges
js/
  data.js           ← COINS, DOMINANCE, WHALE_TXS, FLOW_TXS
  seed.js           ← seedRand, genLine
  charts.js         ← drawLineChart, drawBarChart, drawDonut, resizeCanvas
  nav.js            ← navigate, toggleSidebar, buildNavPrices
  pages/
    dashboard.js
    marketcap.js
    tokenflows.js
    whale.js
    network.js
    dominance.js
  main.js           ← liveUpdate, resize listener, init()

CryptoViz HTML Edition · Vanilla HTML · CSS · JavaScript · Canvas 2D API
