<script lang="ts">
  import { onMount } from "svelte";
  import { audioAnalysis, readSpectrumLevels } from "$lib/audio-analysis";

  let mounted = false;
  let live = false;
  let levels = Array<number>(7).fill(0);
  let bins = new Uint8Array(0);
  let analyser: AnalyserNode | null = null;
  let frame: number | null = null;
  let lastSample = 0;
  let reducedMotion = false;

  $: if (mounted) update($audioAnalysis.analyser, $audioAnalysis.active);

  function stop() {
    if (frame !== null) window.cancelAnimationFrame(frame);
    frame = null;
    lastSample = 0;
    live = false;
    levels = Array<number>(7).fill(0);
  }

  function update(next: AnalyserNode | null, active: boolean) {
    if (next !== analyser) {
      analyser = next;
      bins = new Uint8Array(next?.frequencyBinCount || 0);
      levels = Array<number>(7).fill(0);
    }
    if (!active || !analyser || document.hidden) {
      stop();
      return;
    }
    live = true;
    if (frame === null) frame = window.requestAnimationFrame(sample);
  }

  function sample(timestamp: number) {
    frame = null;
    if (!mounted || !$audioAnalysis.active || !analyser || document.hidden) {
      stop();
      return;
    }
    // The bars contain measured frequency energy only; silence settles to dots.
    // A lower refresh rate keeps the information available with reduced motion.
    if (timestamp - lastSample >= (reducedMotion ? 125 : 32)) {
      const measured = readSpectrumLevels(analyser, bins);
      levels = measured.map((level, index) => {
        const previous = levels[index] || 0;
        return previous + (level - previous) * (level > previous ? 0.75 : 0.4);
      });
      lastSample = timestamp;
    }
    frame = window.requestAnimationFrame(sample);
  }

  onMount(() => {
    mounted = true;
    const preference = window.matchMedia("(prefers-reduced-motion: reduce)");
    const motionChanged = () => { reducedMotion = preference.matches; };
    const visibilityChanged = () => update($audioAnalysis.analyser, $audioAnalysis.active);
    motionChanged();
    preference.addEventListener("change", motionChanged);
    document.addEventListener("visibilitychange", visibilityChanged);
    return () => {
      mounted = false;
      stop();
      preference.removeEventListener("change", motionChanged);
      document.removeEventListener("visibilitychange", visibilityChanged);
    };
  });
</script>

<span class="brand-mark" class:live data-testid="brand-mark" data-state={live ? "playing" : "idle"} aria-hidden="true">
  <svg class="live-spectrum" data-testid="logo-spectrum" viewBox="0 0 32 32" fill="currentColor">
    {#each levels as level, index}
      {@const height = 3 + Math.max(0, Math.min(1, level)) * 23}
      <rect x={3.1 + index * 4} y={16 - height / 2} width="1.8" height={height} rx="0.9" />
    {/each}
  </svg>
</span>

<style>
  /* The name is the logo, so nothing shows here until there is sound to draw */
  .brand-mark { display: inline-block; width: 32px; height: 32px; flex: none; }
  .live-spectrum { display: block; width: 32px; height: 32px; color: var(--name); opacity: 0; transition: opacity 180ms ease; }
  .live .live-spectrum { opacity: 1; }
  @media (prefers-reduced-motion: reduce) { .live-spectrum { transition: none; } }
</style>
