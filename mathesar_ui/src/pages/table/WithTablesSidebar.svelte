<script lang="ts">
  import { _ } from 'svelte-i18n';

  import { iconCollapseLeft, iconExpandRight } from '@mathesar/icons';
  import type { Table } from '@mathesar/models/Table';
  import {
    tableSidebarVisible,
    tableSidebarWidth,
  } from '@mathesar/stores/localStorage';
  import { Icon, WithPanel } from '@mathesar-component-library';

  import TablesSidebar from './TablesSidebar.svelte';

  /**
   * Places the tables sidebar to the left of the table area through the
   * shared `WithPanel` component. Owns the sidebar's collapsed state and
   * width: both are persisted in localStorage and restored on load. The
   * maximum width is clamped to the viewport so the resizer never ends
   * up off-screen; the saved preference is kept intact and restored on
   * wider viewports. Below a minimum viewport width the sidebar stays
   * closed regardless of the preference, for the same reason.
   */
  export let table: Table;

  const DEFAULT_WIDTH_PX = 220;
  const MIN_WIDTH_PX = 160;
  const MAX_WIDTH_PX = 480;
  /** Horizontal space always kept for the table area. */
  const MIN_TABLE_AREA_WIDTH_PX = 80;
  /**
   * Below this viewport width the sidebar stays closed whatever the saved
   * preference says: at that size the grid needs the full width, and an
   * open sidebar leaves the table invisible behind the inspector. The
   * preference itself is kept, so the sidebar returns on a wider window.
   */
  const MIN_VIEWPORT_FOR_SIDEBAR_PX = 960;

  let viewportWidth =
    typeof window !== 'undefined' ? window.innerWidth : DEFAULT_WIDTH_PX;
  let panelWidth = $tableSidebarWidth;

  $: sidebarShown =
    $tableSidebarVisible && viewportWidth >= MIN_VIEWPORT_FOR_SIDEBAR_PX;
  $: maxWidthPx = Math.max(
    0,
    Math.min(MAX_WIDTH_PX, viewportWidth - MIN_TABLE_AREA_WIDTH_PX),
  );
  $: minWidthPx = Math.min(MIN_WIDTH_PX, maxWidthPx);
  /** The saved width clamped to what the viewport can afford. */
  $: renderedWidth = Math.min(Math.max(panelWidth, minWidthPx), maxWidthPx);

  function persistWidth(width: number): void {
    const roundedWidth = Math.round(width);
    panelWidth = roundedWidth;
    tableSidebarWidth.set(roundedWidth);
  }

  function toggleSidebar(): void {
    tableSidebarVisible.update((visible) => !visible);
  }
</script>

<svelte:window bind:innerWidth={viewportWidth} />

<div class="with-tables-sidebar">
  <div class="table-area">
    <WithPanel
      placement="left"
      showPanel={sidebarShown}
      sizePx={renderedWidth}
      minSizePx={minWidthPx}
      maxSizePx={maxWidthPx}
      onResizeComplete={persistWidth}
    >
      <slot />
      <TablesSidebar slot="panel" {table} />
    </WithPanel>
  </div>
  <!-- The single visibility toggle. One button for both states, so focus
       stays on it across a toggle. It sits at the boundary between the
       sidebar and the grid: at the left edge of the grid when the sidebar
       is collapsed, on the panel's right edge (above the resizer) when
       expanded. Its invisible hit-area extends only to the right, away
       from the sidebar's content. Placed after `.table-area` so the
       sibling selector below can hide it while the panel resizes. -->
  <button
    type="button"
    class="sidebar-tab"
    class:expanded={sidebarShown}
    class:hidden-on-narrow-viewport={viewportWidth <
      MIN_VIEWPORT_FOR_SIDEBAR_PX}
    style={`left:${sidebarShown ? renderedWidth : 0}px`}
    aria-label={$_(sidebarShown ? 'hide_sidebar' : 'show_sidebar')}
    on:click={toggleSidebar}
  >
    <Icon {...sidebarShown ? iconCollapseLeft : iconExpandRight} />
  </button>
</div>

<style>
  .with-tables-sidebar {
    position: relative;
    display: flex;
    height: 100%;
    width: 100%;
    min-height: 0;
  }
  .table-area {
    flex: 1;
    min-width: 0;
    height: 100%;
    --WithPanel__resizer-size: 0.75rem;
  }
  /**
   * While the WithPanel resizer is being dragged, the tab's one-way
   * `left` would lag behind the moving panel edge, so hide it for the
   * duration of the drag; it reappears at the new edge on release.
   */
  .table-area:has(.with-panel.is-resizing) ~ .sidebar-tab {
    visibility: hidden;
  }
  /**
   * A small tab handle at the sidebar/grid boundary, vertically
   * centered, shown in both states of the sidebar. The invisible
   * ::after hit-area widens the tab to 1.5rem (24px) toward the grid,
   * meeting the pointer target minimum without covering sidebar
   * content. Renders above the WithPanel resizer.
   */
  .sidebar-tab {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 5;
    width: 0.8125rem;
    height: 2.75rem;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    line-height: 1;
    border: 0.0625rem solid var(--color-border-section);
    border-left: none;
    border-radius: 0 0.5rem 0.5rem 0;
    background-color: var(--color-bg-base);
    box-shadow: 0.0625rem 0.0625rem 0.25rem rgba(0, 0, 0, 0.12);
    color: var(--color-fg-base-muted);
    cursor: pointer;
  }
  /* No toggle where the sidebar cannot open: the tab would only cover
     the grid's first column. */
  .sidebar-tab.hidden-on-narrow-viewport {
    display: none;
  }
  .sidebar-tab::after {
    content: '';
    position: absolute;
    top: 0;
    left: 100%;
    /* Extends the pointer target to 24px wide (WCAG 2.5.8) regardless of
       the root font size, toward the grid and the resizer only. */
    width: calc(24px - 100%);
    height: 100%;
  }
  .sidebar-tab :global(svg) {
    width: 0.625rem;
    height: 0.625rem;
    display: block;
  }
  .sidebar-tab:hover {
    color: var(--color-fg-base);
    background-color: var(--color-bg-input-hover);
  }
  .sidebar-tab:focus-visible {
    outline: 0.125rem solid var(--color-border-input-focused);
    outline-offset: -0.125rem;
  }
</style>
