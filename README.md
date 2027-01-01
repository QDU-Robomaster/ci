# QDU-Robomaster/ci

CI building blocks for QDU repositories that depend on private QDU modules.

- `.github/workflows/module-ci.yml`: reusable module CI, same inputs as `xrobot-org/XRobot` `module-ci.yml@v1`, plus a git-auth step. Call with `secrets: inherit`.
- `.github/workflows/bsp-stm32-ci.yml` and `.github/workflows/bsp-ci.yml`: reusable STM32 and generic BSP CI, same inputs as `xrobot-org/XRobot` `bsp-stm32-ci.yml` / `bsp-ci.yml`, plus git-auth before `xrobot setup`. Call with `secrets: inherit`.
- `.github/actions/git-auth`: composite action for inline workflows (BSPs). Mints a read-only token from the QDU CI GitHub App and lets git read private QDU repositories.

Required organization secrets: `QDU_CI_APP_ID`, `QDU_CI_APP_PRIVATE_KEY` (App with Contents: read-only on the private repositories).
This repository is public and holds no secrets.
