<script>
  import { faXmark, faDownload } from '@fortawesome/free-solid-svg-icons';
  import Fa from 'svelte-fa/src/fa.svelte';
  import MapStyleInputWrapper from './MapStyleInputWrapper.svelte';
  import MapLocationControl from './MapLocationControl.svelte';
  import {
    showDisplays as showDisplaysStore,
    linkLocations as linkLocationsStore,
    maps as mapsStore,
    mapObj as mapObjStore,
  } from '../stores';
  export let index;
  export let name;
  export let onClose;
  export let disableClose;
  export let mapState;
  export let stylesheet;
  export let mapIdIndex;

  let locationProps;

  $: ({ showBoundaries, showCollisions, ...locationProps } = mapState);

  // Only MapLibre and Mapbox maps have a style to download
  $: mapInstance = $mapObjStore?.[index];
  $: canDownloadStyle = typeof mapInstance?.getStyle === 'function';

  const slugify = str =>
    String(str ?? '')
      .toLowerCase()
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-+|-+$/g, '');

  // Download the style as the map is drawing it now, after any precompile
  // options (variants, densities) have been applied, so it can be loaded in
  // MapLibre or Maputnik as is
  const downloadStyle = () => {
    const style = mapInstance?.getStyle?.();
    if (!style) return;
    const branch = $mapsStore?.[index]?.branch;
    const filename =
      [slugify(name), slugify(branch)].filter(Boolean).join('-') || 'style';
    const blob = new Blob([JSON.stringify(style, null, 2)], {
      type: 'application/json',
    });
    const href = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = href;
    a.download = `${filename}.json`;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(href), 1000);
  };
</script>

{#if $showDisplaysStore}
  <div class="map-label">
    <button class="close-button" on:click={onClose} disabled={disableClose}>
      <Fa icon={faXmark} />
    </button>
    <div class="map-name">{name}</div>
    <div class="options-container">
      <MapStyleInputWrapper {index} {stylesheet} {mapIdIndex} />
      {#if canDownloadStyle}
        <button
          class="download-style-button"
          on:click={downloadStyle}
          title="Download this map's style, with the selected options applied, as a style.json"
        >
          <Fa icon={faDownload} /> Download style.json
        </button>
      {/if}
      {#if !$linkLocationsStore && Object.keys(locationProps).length}
        <div class="location-control">
          <MapLocationControl on:mapState {...locationProps} />
        </div>
      {/if}
    </div>
  </div>
{/if}

<style>
  .map-label {
    background: white;
    box-shadow: 0 0 10px 2px rgb(0 0 0 / 10%);
    padding: 1em;
    display: flex;
    flex-direction: column;
    position: relative;
    max-width: 300px;
  }

  .map-name {
    font-size: 1.25em;
    font-weight: bold;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .close-button {
    background-color: transparent;
    border: none;
    position: absolute;
    top: 0;
    right: 0;
    padding: 6px;
  }

  .close-button:hover {
    cursor: pointer;
    color: black;
  }

  .close-button:disabled {
    cursor: not-allowed;
    color: lightgray;
  }

  .options-container {
    display: flex;
    flex-direction: column;
    align-items: left;
    justify-content: center;
  }

  .download-style-button {
    margin-top: 12px;
    align-self: flex-start;
  }

  .location-control {
    margin-top: 12px;
    display: flex;
    justify-content: left;
  }
</style>
