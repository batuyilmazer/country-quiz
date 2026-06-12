<script>
  import { onMount } from 'svelte';
  import { feature } from 'topojson-client';
  import { geoPath, geoMercator } from 'd3-geo';
  import { COUNTRY_NAMES, SKIP_IDS } from './lib/countryNames.js';

  const W = 480;
  const H = 360;
  const LS_KEY = 'country-quiz';

  let allCountries = [];
  let remaining = [];
  let current = null;
  let pathData = '';
  let inputValue = '';
  let suggestions = [];
  let showSuggestions = false;
  let status = null; // 'correct' | 'wrong'

  // persisted state
  let correctIds = new Set();
  let wrongIds = new Set(); // wrong attempts (can retry next session)
  $: score = correctIds.size;
  $: total = correctIds.size + wrongIds.size;

  function loadStorage() {
    try {
      const raw = localStorage.getItem(LS_KEY);
      if (!raw) return;
      const data = JSON.parse(raw);
      correctIds = new Set(data.correct ?? []);
      wrongIds = new Set(data.wrong ?? []);
    } catch {}
  }

  function saveStorage() {
    localStorage.setItem(LS_KEY, JSON.stringify({
      correct: [...correctIds],
      wrong: [...wrongIds],
    }));
  }

  onMount(async () => {
    loadStorage();
    const topo = await import('world-atlas/countries-110m.json');
    const src = topo.default ?? topo;
    const fc = feature(src, src.objects.countries);
    allCountries = fc.features.filter(f => f.id && COUNTRY_NAMES[f.id] && !SKIP_IDS.has(f.id));
    buildRemaining();
    nextCountry();
  });

  function buildRemaining() {
    remaining = allCountries.filter(f => !correctIds.has(f.id));
  }

  function buildPath(feat) {
    const projection = geoMercator().fitExtent([[10, 10], [W - 10, H - 10]], feat);
    return geoPath().projection(projection)(feat) || '';
  }

  function nextCountry() {
    status = null;
    inputValue = '';
    suggestions = [];
    showSuggestions = false;
    if (remaining.length === 0) { current = null; return; }
    const idx = Math.floor(Math.random() * remaining.length);
    current = remaining[idx];
    pathData = buildPath(current);
  }

  function onInput(e) {
    const val = e.target.value;
    inputValue = val;
    if (val.length < 1) { suggestions = []; showSuggestions = false; return; }
    const lower = val.toLowerCase();
    suggestions = Object.values(COUNTRY_NAMES)
      .filter(name => name.toLowerCase().includes(lower))
      .sort((a, b) => {
        const aStart = a.toLowerCase().startsWith(lower);
        const bStart = b.toLowerCase().startsWith(lower);
        if (aStart && !bStart) return -1;
        if (!aStart && bStart) return 1;
        return a.localeCompare(b);
      })
      .slice(0, 8);
    showSuggestions = suggestions.length > 0;
  }

  function selectSuggestion(name) {
    inputValue = name;
    showSuggestions = false;
    checkGuess(name);
  }

  function onKeydown(e) {
    if (e.key === 'Enter') {
      showSuggestions = false;
      checkGuess(inputValue);
    } else if (e.key === 'Escape') {
      showSuggestions = false;
    }
  }

  function checkGuess(guess) {
    if (!current || !guess.trim() || status !== null) return;
    const correct = COUNTRY_NAMES[current.id];
    if (guess.trim().toLowerCase() === correct.toLowerCase()) {
      status = 'correct';
      correctIds = new Set([...correctIds, current.id]);
      wrongIds.delete(current.id);
      remaining = remaining.filter(f => f.id !== current.id);
    } else {
      status = 'wrong';
      wrongIds = new Set([...wrongIds, current.id]);
    }
    saveStorage();
  }

  function reveal() {
    if (status !== null) return;
    status = 'wrong';
    wrongIds = new Set([...wrongIds, current.id]);
    saveStorage();
  }

  function resetProgress() {
    correctIds = new Set();
    wrongIds = new Set();
    saveStorage();
    buildRemaining();
    nextCountry();
  }
</script>

<main>
  <header>
    <h1>Country Silhouette Quiz</h1>
    <div class="header-right">
      <div class="score">{score} correct · {remaining.length} left</div>
      <button class="btn-reset" on:click={resetProgress} title="Reset progress">↺</button>
    </div>
  </header>

  <div class="card">
    {#if allCountries.length === 0}
      <div class="loading">Loading countries…</div>
    {:else if remaining.length === 0}
      <div class="completed">
        <div class="completed-icon">🌍</div>
        <h2>All done!</h2>
        <p>You've correctly identified all {score} countries.</p>
        <button class="btn-primary" on:click={resetProgress}>Play again</button>
      </div>
    {:else if current}
      <svg viewBox="0 0 {W} {H}" class="country-svg" class:correct={status === 'correct'} class:wrong={status === 'wrong'}>
        <path d={pathData} />
      </svg>

      {#if status === 'correct'}
        <div class="banner correct-banner">
          Correct! It's <strong>{COUNTRY_NAMES[current.id]}</strong>
        </div>
      {:else if status === 'wrong'}
        <div class="banner wrong-banner">
          The answer was <strong>{COUNTRY_NAMES[current.id]}</strong>
        </div>
      {/if}

      {#if !status}
        <div class="input-wrap">
          <input
            type="text"
            placeholder="Guess the country…"
            value={inputValue}
            on:input={onInput}
            on:keydown={onKeydown}
            on:blur={() => setTimeout(() => (showSuggestions = false), 120)}
            on:focus={() => inputValue.length > 0 && (showSuggestions = suggestions.length > 0)}
            autocomplete="off"
            spellcheck="false"
          />
          {#if showSuggestions}
            <ul class="suggestions">
              {#each suggestions as s}
                <!-- svelte-ignore a11y-click-events-have-key-events -->
                <!-- svelte-ignore a11y-no-noninteractive-element-interactions -->
                <li on:mousedown={() => selectSuggestion(s)}>{s}</li>
              {/each}
            </ul>
          {/if}
        </div>
        <div class="actions">
          <button class="btn-primary" on:click={() => { showSuggestions = false; checkGuess(inputValue); }}>
            Submit
          </button>
          <button class="btn-ghost" on:click={reveal}>Reveal</button>
        </div>
      {:else}
        <div class="actions">
          <button class="btn-primary" on:click={nextCountry}>Next Country →</button>
        </div>
      {/if}
    {/if}
  </div>
</main>

<style>
  :global(*, *::before, *::after) { box-sizing: border-box; }

  :global(body) {
    margin: 0;
    background: #0f1117;
    color: #e2e8f0;
    font-family: 'Inter', system-ui, sans-serif;
    min-height: 100vh;
  }

  main {
    max-width: 560px;
    margin: 0 auto;
    padding: 2rem 1rem;
  }

  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 1.5rem;
  }

  h1 {
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    margin: 0;
    color: #f8fafc;
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .score {
    font-size: 0.9rem;
    font-variant-numeric: tabular-nums;
    color: #94a3b8;
  }

  .btn-reset {
    background: none;
    border: none;
    color: #64748b;
    font-size: 1.1rem;
    cursor: pointer;
    padding: 0.2rem 0.4rem;
    border-radius: 4px;
    line-height: 1;
    transition: color 0.15s;
  }

  .btn-reset:hover { color: #94a3b8; }

  .card {
    background: #1e2130;
    border-radius: 16px;
    padding: 1.5rem;
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .country-svg {
    width: 100%;
    height: auto;
    background: #161927;
    border-radius: 10px;
    border: 2px solid #2d3348;
    display: block;
  }

  .country-svg path {
    fill: #4a7cf7;
    stroke: #2a4db0;
    stroke-width: 1.5;
    stroke-linejoin: round;
    transition: fill 0.4s, stroke 0.4s;
  }

  .country-svg.correct path { fill: #22c55e; stroke: #15803d; }
  .country-svg.wrong path   { fill: #ef4444; stroke: #991b1b; }

  .banner {
    text-align: center;
    padding: 0.6rem 1rem;
    border-radius: 8px;
    font-size: 0.95rem;
  }

  .correct-banner { background: rgba(34,197,94,0.15); color: #86efac; }
  .wrong-banner   { background: rgba(239,68,68,0.15);  color: #fca5a5; }

  .input-wrap {
    position: relative;
  }

  input {
    width: 100%;
    background: #0f1117;
    border: 2px solid #2d3348;
    border-radius: 8px;
    padding: 0.65rem 1rem;
    font-size: 1rem;
    color: #f1f5f9;
    outline: none;
    transition: border-color 0.2s;
  }

  input:focus {
    border-color: #4a7cf7;
  }

  .suggestions {
    position: absolute;
    top: calc(100% + 4px);
    left: 0;
    right: 0;
    background: #1e2130;
    border: 2px solid #2d3348;
    border-radius: 8px;
    margin: 0;
    padding: 0.25rem 0;
    list-style: none;
    z-index: 10;
    box-shadow: 0 8px 24px rgba(0,0,0,0.5);
  }

  .suggestions li {
    padding: 0.5rem 1rem;
    cursor: pointer;
    font-size: 0.9rem;
    color: #cbd5e1;
    transition: background 0.1s;
  }

  .suggestions li:hover {
    background: #2d3348;
    color: #f1f5f9;
  }

  .actions {
    display: flex;
    gap: 0.75rem;
  }

  button {
    border: none;
    border-radius: 8px;
    padding: 0.6rem 1.2rem;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    transition: opacity 0.15s, transform 0.1s;
  }

  button:active { transform: scale(0.97); }

  .btn-primary {
    background: #4a7cf7;
    color: #fff;
    flex: 1;
  }

  .btn-primary:hover { opacity: 0.9; }

  .btn-ghost {
    background: #2d3348;
    color: #94a3b8;
  }

  .btn-ghost:hover { background: #374151; }

  .loading {
    text-align: center;
    color: #64748b;
    padding: 2rem;
  }

  .completed {
    text-align: center;
    padding: 2.5rem 1rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.75rem;
  }

  .completed-icon { font-size: 3rem; }

  .completed h2 {
    margin: 0;
    font-size: 1.4rem;
    color: #f1f5f9;
  }

  .completed p {
    margin: 0;
    color: #94a3b8;
    font-size: 0.9rem;
  }

  .completed .btn-primary {
    margin-top: 0.5rem;
    padding: 0.7rem 2rem;
    flex: unset;
  }
</style>
