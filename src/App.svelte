<script>
  import Validator from './lib/Validator.svelte';

  let state = $state({
    jsonData: null,
    loading: true,
    error: null,
  });

  async function loadData() {
    state.loading = true;
    state.error = null;
    try {
      const response = await fetch('/trusted_list_matches.json');
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      state.jsonData = await response.json();
    } catch (err) {
      state.error = `Failed to load data: ${err.message}`;
    } finally {
      state.loading = false;
    }
  }

  $effect(() => {
    loadData();
  });
</script>

<main>
  <h1>🔍 Trusted List Validator</h1>
  <p>Validate matches between VisualPhishNet and PhishPedia trusted lists</p>

  {#if state.loading}
    <div class="card">
      <p>Loading data...</p>
    </div>
  {:else if state.error}
    <div class="card">
      <p style="color: red;">❌ {state.error}</p>
      <button class="btn" onclick={loadData}>Retry</button>
    </div>
  {:else if state.jsonData}
    <Validator data={state.jsonData} />
  {/if}
</main>

<style>
  main {
    text-align: center;
    padding: 1em;
    max-width: 800px;
    margin: 0 auto;
  }

  h1 {
    color: #333;
    font-size: 2.5em;
    margin-bottom: 0.5em;
  }

  p {
    color: #666;
    font-size: 1.1em;
    margin-bottom: 2em;
  }
</style>
