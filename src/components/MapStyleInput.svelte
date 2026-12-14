<script>
  import { onDestroy, onMount, createEventDispatcher } from 'svelte';
  import { createBranchUrl } from '../branch-utils';
  import { shortcut } from '../shortcut';
  import { fetchUrl } from '../fetch-url';
  import StylesDropdown from './inputs/StylesDropdown.svelte';
  import Dropdown from './inputs/Dropdown/Dropdown.svelte';

  const dispatch = createEventDispatcher();

  export let dropdownDisplayOptions;
  export let dropdownValue;
  export let rendererOptions;
  export let rendererValue;
  export let activeUrl;
  export let index;
  export let mapIdIndex;

  let selected;

  let textInput;

  $: precompileOptions = dropdownValue?.precompile
    ? dropdownValue?.precompile?.options
    : null;

  // Checkbox values can set an optional `section` to be listed under their own
  // heading. Values without one stay under "Compile options". Values that share
  // a `dropdown` label are shown as one dropdown instead of checkboxes, so only
  // one of them can be selected at a time.
  // Values can set `showIf(style)` to be shown only for styles it accepts,
  // e.g. only for styles that declare the variable the value sets. The style
  // is fetched from the active URL; until it loads, those values are hidden.
  let showIfStyle = null;
  let showIfUrl = null;
  const loadShowIfStyle = async url => {
    showIfUrl = url;
    showIfStyle = null;
    try {
      const style = await fetchUrl(url);
      if (showIfUrl === url) showIfStyle = style;
    } catch (err) {
      // Leave conditional values hidden
    }
  };
  $: if (
    activeUrl &&
    activeUrl !== showIfUrl &&
    precompileOptions?.values?.some(v => v?.showIf)
  ) {
    loadShowIfStyle(activeUrl);
  }
  const isShown = (value, style) =>
    !value?.showIf || (!!style && value.showIf(style));

  $: precompileSections = (precompileOptions?.values ?? []).reduce(
    (sections, value, index) => {
      if (!isShown(value, showIfStyle)) return sections;
      const label = value?.section ?? 'Compile options';
      let section = sections.find(s => s.label === label);
      if (!section) {
        section = { label, items: [] };
        sections.push(section);
      }
      if (value?.dropdown) {
        let dropdown = section.items.find(
          item => item.dropdown === value.dropdown
        );
        if (!dropdown) {
          dropdown = { dropdown: value.dropdown, values: [], index };
          section.items.push(dropdown);
        }
        // Any option can rename the entry that selects none of them
        if (value.dropdownNoneLabel)
          dropdown.noneLabel = value.dropdownNoneLabel;
        // ...or move it, e.g. into the middle of a high-to-low list
        if (value.dropdownNoneIndex !== undefined)
          dropdown.noneIndex = value.dropdownNoneIndex;
        dropdown.values.push(value);
      } else {
        section.items.push({ value, index });
      }
      return sections;
    },
    []
  );

  // The selected value of a dropdown, or '' when none of its values is active
  const getDropdownValue = (values, active = []) =>
    active.filter(v => values.some(d => d.value === v)).pop() ?? '';

  let landmark3Dtoggle = dropdownValue?.landmarks3D ?? false;

  let focused = false;
  let error = null;

  let allowPolling = true;
  onDestroy(() => {
    // Cancel any polling in destroyed components
    allowPolling = false;
  });

  onMount(() => {
    selected = dropdownValue;
    textInput = selected.defaultText;
    // This runs only on mount to check for localhost in url to continuously poll
    poll(selected.url);
  });

  // This will continue to poll/fetch the style at a local URL to allow live changes to be picked up
  const poll = url => {
    const pollCondition = str => {
      if (!allowPolling || !str || activeUrl !== str) return false;
      const absolutePathRegex = new RegExp('^(?:[a-z+]+:)?//', 'i');
      return str.includes('localhost') || !absolutePathRegex.test(str);
    };

    // Simple polling for any style on localhost
    // Check that should poll to set timer
    if (pollCondition(url)) {
      // Check poll condition again to cancel action for a url
      setTimeout(() => pollCondition(url) && fetchStyle(url, true), 3000);
    }
  };

  // Handle updating the map store
  const handleMapStyleUpdate = mapObj => {
    // Clean up style before dispatching
    const excludedKeys = ['dropdownType', 'selected', 'defaultText'];
    let value = {
      ...Object.fromEntries(
        Object.entries(mapObj).filter(([k, v]) => !excludedKeys.includes(k))
      ),
    };
    if (selected.dropdownType === 'branch') {
      value.branch = textInput;
    }
    if (mapObj) {
      value.id = mapObj.id ?? mapObj?.style?.id;
      value.name = mapObj.name ?? mapObj?.style?.name;
    }

    dispatch('updateMapStore', { value });
  };

  // Fetch the style json from the URL
  const fetchStyle = async (url, isPolling = false) => {
    let style;
    try {
      const data = await fetchUrl(url);
      // TODO make a better check that it is style and not arbitrary object
      if (data && typeof data === 'object') {
        // TODO create checks by type for non-mapbox maps
        style = data;
        poll(url);
        if (isPolling) {
          dispatch('updateMapStore', { value: { style, isPolling } });
        } else {
          handleMapStyleUpdate({ ...selected, style, url, isPolling });
        }
        return { status: '200' };
      }
    } catch (err) {
      const { status, message } = err;
      error = new Error(message);
      return { status };
    }
  };

  // Change the URL by fetching the style and polling if necessary
  const onChangeUrl = async url => {
    const { status } = await fetchStyle(url);
    if (status === '200') {
      selected.url = url;
      // Call poll after setting selected.url on success
      poll(url);
    }
    dispatch('setUrl', { value: url });
  };

  // Submit URL from a custom or branch style
  const submitUrl = async () => {
    const { dropdownType, pattern } = selected;

    // Branch values always have an `id` field
    let nextLocalUrl =
      dropdownType === 'branch'
        ? createBranchUrl(pattern, textInput, selected.id)
        : textInput;

    if (selected?.url === nextLocalUrl) return;
    if (nextLocalUrl.includes('localhost')) {
      const [preface, address] = nextLocalUrl.split('localhost');
      // Fetch doesn't accept localhost unless prefaced with http://
      // This adds the preface if not present
      if (!preface) {
        nextLocalUrl = `http://localhost${address}`;
      }
    }
    onChangeUrl(nextLocalUrl);
  };

  const onChangeSelected = () => {
    // If dropdownValue matches our current selected value, return early
    const isSame = Object.entries(dropdownValue).every(kv => {
      const [k, v] = kv;
      if (k === 'url') return true;
      if (selected && selected[k] === v) return true;
    });
    if (isSame) return;

    const prevDropdownType = selected?.dropdownType;
    selected = dropdownValue;
    error = null;
    // Submit the URL or open text input under different conditions
    const { dropdownType } = selected;
    switch (dropdownType) {
      case 'preset': {
        const { type, url } = selected;
        if (['google', 'leaflet'].includes(type)) {
          handleMapStyleUpdate(selected);
          break;
        }
        onChangeUrl(url);
        break;
      }
      case 'branch': {
        if (textInput && prevDropdownType === 'branch') {
          submitUrl();
        }
        break;
      }
      case 'custom': {
        break;
      }
    }

    textInput = selected.defaultText;
  };

  const onKeySubmit = () => {
    if (focused) {
      submitUrl();
    }
  };

  const handleOnFocus = () => {
    focused = true;
  };

  const handleOnBlur = () => {
    focused = false;
    if (error) {
      textInput = selected.defaultText;
    }
  };

  const resetError = text => {
    if (!error || text === undefined) return;
    error = null;
  };

  // Reset error on beginning to type again
  $: resetError(textInput);

  // When the selected value changes, update text input and potentially fetch style
  $: onChangeSelected(dropdownValue);

  const onChangeCompileOption = value => {
    let active = selected?.selectedPrecompileOption ?? [];
    active = active.includes(value)
      ? active.filter(v => v !== value)
      : active.concat([value]);
    selected = { ...selected, selectedPrecompileOption: active };
    handleMapStyleUpdate(selected);
  };

  const onChangeDropdown = (values, value) => {
    let active = (selected?.selectedPrecompileOption ?? []).filter(
      v => !values.some(d => d.value === v)
    );
    if (value) active = active.concat([value]);
    selected = { ...selected, selectedPrecompileOption: active };
    handleMapStyleUpdate(selected);
  };

  const onUpdateLandmarks = () => {
    landmark3Dtoggle = !landmark3Dtoggle;
    selected = { ...selected, landmarks3D: landmark3Dtoggle };
    handleMapStyleUpdate(selected);
  };
</script>

<div class="map-style-input">
  <StylesDropdown
    {dropdownDisplayOptions}
    {dropdownValue}
    {index}
    onSelect={v => dispatch('selectOption', { dropdownId: v })}
  />

  {#if selected?.dropdownType === 'custom' || selected?.dropdownType === 'branch'}
    <div class="custom-input">
      <input
        class:input-error={error}
        bind:value={textInput}
        on:focus={handleOnFocus}
        on:blur={handleOnBlur}
        placeholder={selected.dropdownType === 'branch'
          ? 'enter a branch name'
          : 'enter a url to a style'}
      />
      <button
        use:shortcut={{ code: 'Enter', callback: onKeySubmit }}
        on:click={submitUrl}
        disabled={selected?.url === textInput}>Submit</button
      >
    </div>
  {/if}
  {#if !!error}
    <div class="error-message">
      {error}
    </div>
  {/if}

  <div class="renderer-control">
    <span class="nowrap">Rendered with</span>
    <Dropdown
      options={rendererOptions.map(v => ({ label: v.name, value: v.value }))}
      activeValue={rendererValue}
      onSelect={v => dispatch('selectRenderer', { value: v })}
      direction="up"
    />
  </div>

  <!-- Precompile controls -->
  {#key mapIdIndex}
    {#if precompileOptions?.type === 'checkbox'}
      {#if precompileOptions.values.length}
        <div class="checkbox-container">
          {#each precompileSections as section}
            <div class="checkbox-options">
              <div class="checkbox-label">{section.label}:</div>
              {#each section.items as item}
                {#if item.dropdown}
                  <div class="dropdown-row">
                    <label for={`${mapIdIndex}-${item.index}`}
                      >{item.dropdown}</label
                    >
                    <select
                      id={`${mapIdIndex}-${item.index}`}
                      value={getDropdownValue(
                        item.values,
                        selected?.selectedPrecompileOption
                      )}
                      on:change={e =>
                        onChangeDropdown(item.values, e.target.value)}
                    >
                      {#each item.values as value, i}
                        {#if i === (item.noneIndex ?? 0)}
                          <option value="">{item.noneLabel ?? 'default'}</option
                          >
                        {/if}
                        <option value={value.value}
                          >{value?.label ?? value.value}</option
                        >
                      {/each}
                      {#if (item.noneIndex ?? 0) >= item.values.length}
                        <option value="">{item.noneLabel ?? 'default'}</option>
                      {/if}
                    </select>
                  </div>
                {:else}
                  <div class="checkbox-row">
                    <input
                      type="checkbox"
                      id={`${mapIdIndex}-${item.index}`}
                      checked={selected?.selectedPrecompileOption &&
                        selected.selectedPrecompileOption.includes(
                          item.value.value
                        )}
                      on:click={() => onChangeCompileOption(item.value.value)}
                    />
                    <label for={`${mapIdIndex}-${item.index}`}
                      >{item.value?.label ?? item.value.value}</label
                    >
                  </div>
                {/if}
              {/each}
            </div>
          {/each}
        </div>
      {/if}
    {/if}
  {/key}

  <!-- Landmark toggles controls -->
  {#key mapIdIndex}
    {#if dropdownValue?.deckGlLayer}
      <div class="checkbox-container">
        <div class="checkbox-options">
          <div class="checkbox-label">3D tiles:</div>

          <div class="checkbox-row">
            <input
              type="checkbox"
              id={`${mapIdIndex}-3d`}
              checked={selected?.landmarks3D}
              on:click={onUpdateLandmarks}
            />

            <label for={`${mapIdIndex}-3d`}
              >{dropdownValue?.deckGlLayer?.label ?? null}</label
            >
          </div>
        </div>
      </div>
    {/if}
  {/key}
</div>

<style>
  .checkbox-container {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .checkbox-options {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .checkbox-row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .checkbox-label {
    font-weight: bold;
  }

  .dropdown-row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .dropdown-row label {
    white-space: nowrap;
  }

  .dropdown-row select {
    flex-grow: 1;
    min-width: 0px;
  }

  .map-style-input {
    margin-top: 6px;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    max-width: 300px;
  }

  .custom-input {
    margin-top: 0px;
    display: flex;
    flex-wrap: nowrap;
    gap: 0.25rem;
  }

  .custom-input input {
    flex-grow: 1;
    width: 0;
  }

  .input-error:focus {
    outline: none;
    border-color: red;
  }

  .error-message {
    background-color: lightcoral;
    border-style: solid;
    border-color: red;
    border-width: 1px;
    border-radius: 4px;
    padding: 6px;
    color: white;
  }

  .nowrap {
    white-space: nowrap;
  }

  .renderer-control {
    align-items: center;
    display: flex;
    flex-direction: row;
    gap: 0.5rem;
    flex-wrap: nowrap;
  }

  .renderer-control select {
    flex-grow: 1;
    min-width: 0px;
  }

  select,
  option.selected {
    display: block;
    text-overflow: ellipsis;
    white-space: nowrap;
    overflow: hidden;
  }
</style>
