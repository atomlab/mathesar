<script lang="ts">
  import { _ } from 'svelte-i18n';

  import type { Table } from '@mathesar/models/Table';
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
   * schema, shown to the left of the table grid. Sizing, collapsing and
   * persistence are handled by the parent `WithTablesSidebar`.
   */
  export let table: Table;

  $: schemaNameStore = $currentSchema?.name;
  $: schemaName = $schemaNameStore ?? '';
  $: activeTableOid = table.oid;

  function handleTableClick(event: MouseEvent, t: Table): void {
    if (t.oid === activeTableOid) {
      event.preventDefault();
      event.stopPropagation();
    }
  }
</script>

<aside class="tables-sidebar" aria-label={$_('schema_tables')}>
  <div class="heading">
    <span class="schema-name">{schemaName}</span>
  </div>
  <nav aria-label={$_('tables')}>
    <ul>
      {#each $currentTables as t (t.oid)}
        <li class:active={t.oid === activeTableOid}>
          <a
            href={getLinkForTableItem(t.schema.database.id, t.schema.oid, t)}
            class="table-link"
            aria-current={t.oid === activeTableOid ? 'page' : undefined}
            on:click={(event) => handleTableClick(event, t)}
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
</aside>

<style>
  .tables-sidebar {
    display: flex;
    flex-direction: column;
    height: 100%;
    width: 100%;
    min-width: 0;
    border-right: 0.0625rem solid var(--color-border-section);
    background-color: var(--color-bg-base);
    padding: var(--sm2);
  }
  nav {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
  }
  .heading {
    display: flex;
    align-items: center;
    padding: var(--sm1) var(--sm2);
    font-weight: 600;
  }
  .schema-name {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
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
  .table-link:focus-visible {
    outline: 0.125rem solid var(--color-border-input-focused);
    outline-offset: -0.125rem;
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
