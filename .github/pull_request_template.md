## What changed

<!-- One paragraph. What the patch does, not what it is near. -->

## What it measured

<!--
  A patch that changes behaviour without a number attached will be read and
  then sat on. Give the before and the after, over a window, on the same
  scene class. If it fixes a crash, give the run that used to die and the run
  that did not.
-->

| | before | after |
|---|---|---|
|  |  |  |

## Run

```powershell
.\run2.ps1 -Tag x -Seconds 300 -More '...'
```

## Checks

- [ ] Builds clean on `--profile release` and `--profile diag`
- [ ] No `unwrap()` on anything the title controls
- [ ] Every constant that comes from the world is named and explained
- [ ] The lighting and colour path is untouched
