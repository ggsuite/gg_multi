<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Allow gg_multi_maintain 0.3

## Motivation

- `gg do maintain` waited without a hint for pull requests that need a
  manual merge; gg_multi_maintain 0.3 names them and reports each one
- gg_multi allowed only gg_multi_maintain 0.2, so gg would never get it

## Strategy

- Raise the constraint to `gg_multi_maintain: ^0.3.0`

## Dependency updates

- gg_multi_maintain 0.3.0: before a run, gg names every GitHub repo whose
  pull request will need a manual merge, and why; during the run it prints
  `Merge manually: <url> (<org>/<repo>)` for each such pull request and
  keeps it in `<ticket>/.gg/maintain_logs/manual_merges.txt`
