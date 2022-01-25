## Overview

By leveraging a common runtime and carefully integrated resource monitoring, the ARENA Runtime Supervisor (ARTS) can handle very heterogeneous compute resources, across compute classes, from small embedded devices to edge servers.

We currently have three runtime environments being worked on to interact with ARTS:
 - [Linux Runtime](https://github.com/conix-center/arena-runtime-linux)
 - [Embedded Runtime](https://github.com/conix-center/arena-runtime-zephyr)
 - [Browser Runtime](https://github.com/conix-center/arena-runtime-browser)

We also maintain a [native runtime](https://github.com/conix-center/arena-runtime-native) for prototyping.

You can use the issue tracker to start discussions, suggestions, etc.

Design Notes:
- [Runtime Design Notes (a bit browser focused)](https://docs.google.com/presentation/d/1HJaQPFMV_sUyMLoiXciZn9KVTCNXCgQ5LeNxbp_Vf2U/edit?usp=sharing).
- [Embedded Runtime Design Notes](https://docs.google.com/presentation/d/1BP3cx1oRckuiQTNVvrfEUUt9D-pV1mHmJwtnUMnffGU/edit?usp=sharing).
- [WASM Runtime](https://docs.google.com/presentation/d/1ct9bClsRzJkhFdodOgXcstwlvqPF2DRBjoUFE6IaaJ0/edit#slide=id.gceb88ba8ff_0_10)

The documentation site for ARTS can be found [here](https://conix-center.github.io/arts/).

## Runtime Quick Start Links/Notes

### Python interpreter we use 
<!-- markdown-link-check-disable-next-line -->
https://github.com/conix-center/RustPython-for-the-Arena

### Embedded runtime
See slides. Needs a gateway to setup (e.g. python program on your laptop). 

<!-- markdown-link-check-disable-next-line -->
https://github.com/conix-center/arena-runtime-zephyr

### Basic runtime, cli
Simple runtime, good to learn how to use/get started with WAMR

<!-- markdown-link-check-disable-next-line -->
https://github.com/conix-center/arena-runtime-mini

### WAMR
https://github.com/bytecodealliance/wasm-micro-runtime

