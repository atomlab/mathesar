<script lang="ts">
  import {
    faChevronLeft,
    faChevronRight,
  } from '@fortawesome/free-solid-svg-icons';
  import { _ } from 'svelte-i18n';

  import type { Table } from '@mathesar/models/Table';
  import {
    tableSidebarVisible,
    tableSidebarWidth,
  } from '@mathesar/stores/localStorage';
  import { currentSchema } from '@mathesar/stores/schemas';
  import { currentTables } from '@mathesar/stores/tables';
  import {
    getLinkForTableItem,
    getTableIcon,
    getTableIconColor,
    isTableView,
  } from '@mathesar/utils/tables';
  import { Icon } from '@mathesar-component-library';

  /**
   * A persistent, phpMyAdmin-style list of the tables of the current
   * schema, shown to the left of the table grid.
   */
  export let table: Table;

  const DEFAULT_WIDTH = 220;
  const MIN_WIDTH = 160;
  const MAX_WIDTH = 480;
  const KEYBOARD_RESIZE_STEP = 16;

  /**
   * Width currently being dragged. Kept separately from the store so we
   * only persist the final value on pointer-up instead of on every move.
   */
  let liveWidth: number | null = null;
  let resizing = false;

  $: width = Math.min(
    MAX_WIDTH,
    Math.max(MIN_WIDTH, liveWidth ?? $tableSidebarWidth),
  );

  function setClampedWidth(w: number) {
    tableSidebarWidth.set(Math.min(MAX_WIDTH, Math.max(MIN_WIDTH, w)));
  }

  function startResize(event: PointerEvent) {
    const handle = event.currentTarget;
    if (!(handle instanceof HTMLElement)) return;
    const sidebarEl = handle.closest<HTMLElement>('.tables-sidebar');
    if (!sidebarEl) return;
    event.preventDefault();
    resizing = true;
    document.body.classList.add('sidebar-resizing');
    handle.setPointerCapture(event.pointerId);
    const { left } = sidebarEl.getBoundingClientRect();
    const onMove = (e: PointerEvent) => {
      liveWidth = Math.min(MAX_WIDTH, Math.max(MIN_WIDTH, e.clientX - left));
    };
    const stop = () => {
      handle.removeEventListener('pointermove', onMove);
      handle.removeEventListener('pointerup', stop);
      handle.removeEventListener('pointercancel', stop);
      if (liveWidth !== null) {
        tableSidebarWidth.set(liveWidth);
      }
      liveWidth = null;
      resizing = false;
      document.body.classList.remove('sidebar-resizing');
    };
    handle.addEventListener('pointermove', onMove);
    handle.addEventListener('pointerup', stop);
    handle.addEventListener('pointercancel', stop);
  }

  function resetWidth() {
    tableSidebarWidth.set(DEFAULT_WIDTH);
  }

  function handleKeydown(event: KeyboardEvent) {
    switch (event.key) {
      case 'ArrowLeft':
        event.preventDefault();
        setClampedWidth($tableSidebarWidth - KEYBOARD_RESIZE_STEP);
        break;
      case 'ArrowRight':
        event.preventDefault();
        setClampedWidth($tableSidebarWidth + KEYBOARD_RESIZE_STEP);
        break;
      case 'Home':
        event.preventDefault();
        tableSidebarWidth.set(MIN_WIDTH);
        break;
      case 'End':
        event.preventDefault();
        tableSidebarWidth.set(MAX_WIDTH);
        break;
      default:
        break;
    }
  }

  $: tables = [...($currentTables ?? [])];
  $: schemaNameStore = $currentSchema?.name;
  $: schemaName = $schemaNameStore ?? '';
  $: isActive = (t: Table) => t.oid === table.oid;
</script>

{#if $tableSidebarVisible}
  <aside
    class="tables-sidebar"
    class:resizing
    style="width:{width}px; min-width:{width}px"
    aria-label={$_('schema_tables')}
  >
    <div class="heading">
      <span class="schema-name" title={schemaName}>
        {schemaName}
      </span>
      <button
        type="button"
        class="collapse"
        title={$_('hide_sidebar')}
        aria-label={$_('hide_sidebar')}
        aria-expanded="true"
        on:click={() => tableSidebarVisible.set(false)}
      >
        <Icon data={faChevronLeft} />
      </button>
    </div>
    <nav aria-label={$_('tables')}>
      <ul>
        {#each tables as t (t.oid)}
          <li class:active={isActive(t)}>
            <a
              href={getLinkForTableItem(t.schema.database.id, t.schema.oid, t)}
              class="table-link"
              aria-current={isActive(t) ? 'page' : undefined}
            >
              <Icon
                {...getTableIcon(t)}
                style={`color:${getTableIconColor(t)}`}
              />
              <span class="name" class:view={isTableView(t)}>{t.name}</span>
            </a>
          </li>
        {/each}
      </ul>
    </nav>
    <div
      class="resize-handle"
      role="separator"
      aria-orientation="vertical"
      tabindex="0"
      aria-label={$_('resize_sidebar_help')}
      title={$_('resize_sidebar_help')}
      aria-valuemin={MIN_WIDTH}
      aria-valuemax={MAX_WIDTH}
      aria-valuenow={width}
      aria-valuetext={`${width}px`}
      on:pointerdown={startResize}
      on:dblclick={resetWidth}
      on:keydown={handleKeydown}
    />
    <button
      type="button"
      class="collapse-fab"
      title={$_('hide_sidebar')}
      aria-label={$_('hide_sidebar')}
      aria-expanded="true"
      on:click={() => tableSidebarVisible.set(false)}
    >
      <Icon data={faChevronLeft} />
    </button>
  </aside>
{:else}
  <button
    type="button"
    class="expand-fab"
    title={$_('show_sidebar')}
    aria-label={$_('show_sidebar')}
    aria-expanded="false"
    on:click={() => tableSidebarVisible.set(true)}
  >
    <Icon data={faChevronRight} />
  </button>
{/if}

<style>
  :global(body.sidebar-resizing) {
    cursor: col-resize;
    user-select: none;
  }
  .tables-sidebar {
    display: flex;
    flex-direction: column;
    height: 100%;
    position: relative;
    border-right: 1px solid var(--color-border-section);
    background-color: var(--color-bg-base);
    padding: var(--sm2);
  }
  nav {
    overflow-y: auto;
    flex: 1;
    min-height: 0;
  }
  .tables-sidebar.resizing {
    user-select: none;
  }
  .resize-handle {
    position: absolute;
    top: 0;
    bottom: 0;
    right: -3px;
    width: 7px;
    z-index: 6;
    padding: 0;
    border: none;
    background: none;
    cursor: col-resize;
    touch-action: none;
  }
  .resize-handle:hover,
  .resize-handle:focus-visible {
    background: linear-gradient(
      to right,
      transparent,
      var(--color-selection-subtle-2)
    );
  }
  .resize-handle:focus-visible {
    outline: 2px solid var(--color-focus-outline, currentColor);
    outline-offset: -2px;
  }
  .heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: var(--sm1) var(--sm2);
    font-weight: 600;
  }
  .schema-name {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .collapse,
  .collapse-fab,
  .expand-fab {
    border: none;
    background: none;
    cursor: pointer;
    color: var(--color-fg-base-muted);
    padding: 0 var(--sm1);
    border-radius: var(--border-radius-s);
  }
  .collapse :global(svg),
  .collapse-fab :global(svg),
  .expand-fab :global(svg) {
    width: 12px;
    height: 12px;
    display: block;
  }
  .collapse-fab :global(svg) {
    width: 10px;
    height: 10px;
  }
  .expand-fab :global(svg) {
    width: 10px;
    height: 10px;
  }
  .collapse:hover,
  .collapse-fab:hover,
  .expand-fab:hover {
    color: var(--color-fg-base);
    background-color: var(--color-bg-input-hover);
  }
  .collapse:focus-visible,
  .collapse-fab:focus-visible,
  .expand-fab:focus-visible,
  .table-link:focus-visible {
    outline: 2px solid var(--color-focus-outline, currentColor);
    outline-offset: 2px;
  }
  .collapse-fab {
    position: absolute;
    top: 50%;
    right: 0;
    transform: translateY(-50%);
    z-index: 5;
    width: 13px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 1px solid var(--color-border-section);
    border-right: none;
    border-radius: 8px 0 0 8px;
    background-color: var(--color-bg-base);
    padding: 0;
    line-height: 1;
    overflow: hidden;
    /**
     * Rest-state visibility per theme: the dark theme needs a brighter
     * tab to stay visible against dark backgrounds, the light theme
     * needs a stronger dim. Tweak these two values independently.
     */
    --fab-rest-opacity: 0.6;
    opacity: var(--fab-rest-opacity);
    box-shadow: -1px 1px 4px rgba(0, 0, 0, 0.12);
    transition: opacity 0.15s ease;
  }
  .collapse-fab:hover,
  .collapse-fab:focus-visible {
    opacity: 1;
    color: var(--color-fg-base);
    background-color: var(--color-bg-input-hover);
  }
  /**
   * Collapsed state: a small tab handle attached to the left edge of the
   * grid, vertically centered. It is absolutely positioned so the table
   * area keeps its full width, and it fades in on hover so it stays
   * unobtrusive at rest.
   */
  .expand-fab {
    position: absolute;
    top: 50%;
    left: 0;
    transform: translateY(-50%);
    z-index: 5;
    width: 13px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
    line-height: 1;
    border: 1px solid var(--color-border-section);
    border-left: none;
    border-radius: 0 8px 8px 0;
    background-color: var(--color-bg-base);
    box-shadow: 1px 1px 4px rgba(0, 0, 0, 0.12);
    transition: opacity 0.15s ease;
  }
  .expand-fab:hover,
  .expand-fab:focus-visible {
    opacity: 1;
    color: var(--color-fg-base);
    background-color: var(--color-bg-input-hover);
  }
  :global(body.theme-light) .collapse-fab,
  :global(body.theme-light) .expand-fab {
    --fab-rest-opacity: 0.55;
  }
  :global(body.theme-dark) .collapse-fab,
  :global(body.theme-dark) .expand-fab {
    --fab-rest-opacity: 0.7;
  }
  ul {
    list-style: none;
    margin: 0;
    padding: 0;
  }
  li.active {
    background-color: var(--color-selection-subtle-1);
    border-radius: var(--border-radius-s);
  }
  .table-link {
    display: flex;
    align-items: center;
    gap: var(--sm2);
    padding: var(--sm1) var(--sm2);
    color: var(--color-fg-base);
    text-decoration: none;
    border-radius: var(--border-radius-s);
  }
  .table-link:hover {
    background-color: var(--color-bg-input-hover);
  }
  .name {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .name.view {
    font-style: italic;
  }
</style>
