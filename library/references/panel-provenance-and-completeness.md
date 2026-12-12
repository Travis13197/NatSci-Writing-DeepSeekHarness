# Panel provenance and completeness gate

Use before any figure rebuild, restyle or journal reformat.

## Required table

For every source figure, list each panel with:

| source figure | source panel | source claim | current figure | current panel | data/source | status | note |
|---|---|---|---|---|---|---|---|

Status is one of: present, moved, merged, split, added, dropped.

## Rules

1. Build the table from the manuscript legends and the source figure, not from the new analysis tables.
2. Every dropped or merged panel needs an explicit reason and a destination; silence is a failure.
3. Style audit runs after completeness audit. A figure cannot pass on colour, font and gutter alone.
4. Added panels must carry a provenance row and a claim that is not already carried by a source panel.
5. Re-check labels after any split: source d(i)/d(ii) must not silently become d/e in the legend.
6. Store the table with the figure contract and cite it in the release notes.

## Failure mode this prevents

A new pipeline generates a clean six-panel figure from new tables; the old manuscript had 22 panels. The style audit passes, but the paper has lost content. The completeness gate fails before style is scored.
