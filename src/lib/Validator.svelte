<script>
  let { data } = $props();

  // Convert data to array format for easier navigation - use $state for proper mutation tracking
  let entries = $state([]);
  
  // Initialize entries when data changes
  $effect(() => {
    entries = Object.entries(data).map(([key, options]) => ({
      key,
      options,
      result: null, // 'matched', 'not-matched', or null
      selectedOption: null // index of selected option if matched
    }));
  });

  let currentIndex = $state(0);
  let selectedOptionIndex = $state(0);
  let isComplete = $state(false);
  let history = $state([]); // Track history for going back

  // Get current entry
  const currentEntry = $derived(() => entries[currentIndex]);
  
  // Progress calculation
  const progress = $derived(() => {
    const completed = entries.filter(e => e.result !== null).length;
    return Math.round((completed / entries.length) * 100);
  });

  // Statistics
  const stats = $derived(() => {
    const completed = entries.filter(e => e.result !== null);
    const matched = completed.filter(e => e.result === 'matched');
    const notMatched = completed.filter(e => e.result === 'not-matched');
    
    return {
      total: entries.length,
      completed: completed.length,
      remaining: entries.length - completed.length,
      matched: matched.length,
      notMatched: notMatched.length,
      matchRate: completed.length > 0 ? Math.round((matched.length / completed.length) * 100) : 0
    };
  });

  // Keyboard event handler
  function handleKeydown(event) {
    if (isComplete || entries.length === 0 || !currentEntry()) return;

    switch (event.key) {
      case 'ArrowRight':
        event.preventDefault();
        markAsMatched();
        break;
      case 'ArrowLeft':
        event.preventDefault();
        markAsNotMatched();
        break;
      case 'ArrowUp':
        event.preventDefault();
        if (selectedOptionIndex > 0) {
          selectedOptionIndex--;
        }
        break;
      case 'ArrowDown':
        event.preventDefault();
        if (selectedOptionIndex < currentEntry().options.length - 1) {
          selectedOptionIndex++;
        }
        break;
      case ' ':
        event.preventDefault();
        goBack();
        break;
    }
  }

  function markAsMatched() {
    if (currentIndex >= entries.length || !currentEntry()) return;
    
    const current = currentEntry();
    
    // Save current state to history
    history.push({
      index: currentIndex,
      previousResult: current.result,
      previousSelectedOption: current.selectedOption
    });

    current.result = 'matched';
    current.selectedOption = selectedOptionIndex;
    moveToNext();
  }

  function markAsNotMatched() {
    if (currentIndex >= entries.length || !currentEntry()) return;
    
    const current = currentEntry();
    
    // Save current state to history
    history.push({
      index: currentIndex,
      previousResult: current.result,
      previousSelectedOption: current.selectedOption
    });

    current.result = 'not-matched';
    current.selectedOption = null;
    moveToNext();
  }

  function moveToNext() {
    if (currentIndex < entries.length - 1) {
      currentIndex++;
      selectedOptionIndex = 0;
    } else {
      isComplete = true;
    }
  }

  function goBack() {
    if (history.length === 0) return;

    const lastState = history.pop();
    
    // Restore the previous entry state
    const entry = entries[lastState.index];
    entry.result = lastState.previousResult;
    entry.selectedOption = lastState.previousSelectedOption;
    
    // Move to that entry
    currentIndex = lastState.index;
    selectedOptionIndex = lastState.previousSelectedOption || 0;
    isComplete = false;
  }

  function exportResults() {
    const results = {
      metadata: {
        total: stats().total,
        completed: stats().completed,
        matched: stats().matched,
        notMatched: stats().notMatched,
        matchRate: stats().matchRate,
        timestamp: new Date().toISOString()
      },
      matches: {},
      notMatched: []
    };

    entries.forEach(entry => {
      if (entry.result === 'matched') {
        results.matches[entry.key] = {
          target: entry.options[entry.selectedOption].target,
          similarity_score: entry.options[entry.selectedOption].similarity_score
        };
      } else if (entry.result === 'not-matched') {
        results.notMatched.push(entry.key);
      }
    });

    const blob = new Blob([JSON.stringify(results, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'validation_results.json';
    a.click();
    URL.revokeObjectURL(url);
  }

  function restart() {
    // Reset all entries
    entries.forEach(entry => {
      entry.result = null;
      entry.selectedOption = null;
    });
    
    currentIndex = 0;
    selectedOptionIndex = 0;
    isComplete = false;
    history = [];
  }

  // Handle option selection with proper keyboard support
  function selectOption(index, event) {
    selectedOptionIndex = index;
  }

  function handleOptionKeydown(event, index) {
    if (!currentEntry()) return;
    
    switch (event.key) {
      case 'Enter':
      case ' ':
        event.preventDefault();
        selectedOptionIndex = index;
        break;
      case 'ArrowUp':
        event.preventDefault();
        if (index > 0) {
          document.querySelector(`[data-option-index="${index - 1}"]`)?.focus();
        }
        break;
      case 'ArrowDown':
        event.preventDefault();
        if (index < currentEntry().options.length - 1) {
          document.querySelector(`[data-option-index="${index + 1}"]`)?.focus();
        }
        break;
    }
  }

  // Add keyboard event listener
  $effect(() => {
    document.addEventListener('keydown', handleKeydown);
    return () => {
      document.removeEventListener('keydown', handleKeydown);
    };
  });
</script>

<div class="validator">
  {#if !isComplete && entries.length > 0 && currentEntry()}
    <!-- Progress bar -->
    <div class="progress">
      <div class="progress-bar" style="width: {progress()}%"></div>
    </div>
    
    <div class="progress-text">
      Progress: {stats().completed} / {stats().total} ({progress()}%)
    </div>

    <!-- Current entry -->
    <div class="card">
      <h2>Entry {currentIndex + 1} of {entries.length}</h2>
      <h3 class="source-name">{currentEntry().key}</h3>
      <p class="instruction">Select the best match from the options below:</p>
      
      <div class="options">
        {#each currentEntry().options as option, index}
          <button
            class="option" 
            class:selected={index === selectedOptionIndex}
            data-option-index={index}
            type="button"
            role="option"
            aria-selected={index === selectedOptionIndex}
            tabindex={index === selectedOptionIndex ? 0 : -1}
            onkeydown={(event) => handleOptionKeydown(event, index)}
            onclick={() => selectOption(index)}
          >
            <div class="option-target">{option.target}</div>
            <div class="option-score">Score: {option.similarity_score.toFixed(3)}</div>
          </button>
        {/each}
      </div>
      
      <div class="controls">
        <p><strong>Keyboard Controls:</strong></p>
        <div class="control-grid">
          <div>← Left Arrow: Not Matched</div>
          <div>→ Right Arrow: Matched</div>
          <div>↑↓ Up/Down: Select Option</div>
          <div>Space: Go Back</div>
        </div>
      </div>
    </div>

    <!-- Action buttons -->
    <div class="actions">
      <button class="btn secondary" onclick={markAsNotMatched}>
        ❌ Not Matched (←)
      </button>
      <button class="btn" onclick={markAsMatched}>
        ✅ Matched (→)
      </button>
      {#if history.length > 0}
        <button class="btn secondary" onclick={goBack}>
          ↶ Go Back (Space)
        </button>
      {/if}
    </div>
  {:else if entries.length === 0}
    <!-- Loading state -->
    <div class="card">
      <p>Loading entries...</p>
    </div>
  {:else}
    <!-- Results -->
    <div class="card">
      <h2>🎉 Validation Complete!</h2>
      <p>You have successfully validated all {stats().total} entries.</p>
      
      <div class="stats">
        <div class="stat-card">
          <h3>Total Entries</h3>
          <div class="stat-value">{stats().total}</div>
        </div>
        <div class="stat-card">
          <h3>Matched</h3>
          <div class="stat-value matched">{stats().matched}</div>
        </div>
        <div class="stat-card">
          <h3>Not Matched</h3>
          <div class="stat-value not-matched">{stats().notMatched}</div>
        </div>
        <div class="stat-card">
          <h3>Match Rate</h3>
          <div class="stat-value">{stats().matchRate}%</div>
        </div>
      </div>

      <div class="actions">
        <button class="btn" onclick={exportResults}>
          📊 Export Results
        </button>
        <button class="btn secondary" onclick={restart}>
          🔄 Start Over
        </button>
      </div>
    </div>
  {/if}

  <!-- Current stats (always visible) -->
  <div class="card stats-summary">
    <h3>Current Statistics</h3>
    <div class="stats-inline">
      <span>Completed: {stats().completed}</span>
      <span>Matched: <span class="matched">{stats().matched}</span></span>
      <span>Not Matched: <span class="not-matched">{stats().notMatched}</span></span>
      <span>Rate: {stats().matchRate}%</span>
    </div>
  </div>
</div>

<style>
  .validator {
    max-width: 800px;
    margin: 0 auto;
  }

  .progress-text {
    text-align: center;
    margin: 10px 0;
    font-weight: 500;
    color: #4b5563;
  }

  .source-name {
    font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', monospace;
    background: #f1f5f9;
    padding: 8px 16px;
    border-radius: 6px;
    display: inline-block;
    margin: 10px 0;
    color: #1e40af;
  }

  .instruction {
    color: #4b5563;
    font-size: 1.1em;
    margin-bottom: 20px;
  }

  .options {
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin: 20px 0;
  }

  .option-target {
    font-weight: 600;
    font-size: 1.1em;
    margin-bottom: 4px;
  }

  .option-score {
    color: #6b7280;
    font-size: 0.9em;
  }

  .control-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 8px;
    font-size: 0.9em;
    color: #6b7280;
  }

  .actions {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin: 20px 0;
    flex-wrap: wrap;
  }

  .stat-value {
    font-size: 2em;
    font-weight: bold;
    color: #1f2937;
  }

  .stat-value.matched {
    color: #10b981;
  }

  .stat-value.not-matched {
    color: #ef4444;
  }

  .stats-summary {
    margin-top: 20px;
  }

  .stats-inline {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
    font-weight: 500;
  }

  .stats-inline .matched {
    color: #10b981;
  }

  .stats-inline .not-matched {
    color: #ef4444;
  }

  @media (max-width: 600px) {
    .actions {
      flex-direction: column;
    }
    
    .control-grid {
      grid-template-columns: 1fr;
    }
    
    .stats-inline {
      flex-direction: column;
      gap: 8px;
    }
  }
</style> 