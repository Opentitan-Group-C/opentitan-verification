# Team Workflow

## Handoff Order
For each IP block (`sram_ctrl`, `rom_ctrl`, `hmac`), work progresses in the following order:

`spec` → `vplan` → `tests` → `coverage`

## Branching & Pull Requests
- `main` is protected; nobody pushes directly to it.
- Branch naming convention: `<ip>/<stage>-<name>`  
  *(Example: `hmac/vplan-pavan`)*
- Every change goes through a pull request with at least **one teammate review**.

## Commit Messages
- Keep commit messages short and descriptive.
- Prefix every commit message with the IP name:  
  *(Example: `hmac: add vplan for key-handling`)*
