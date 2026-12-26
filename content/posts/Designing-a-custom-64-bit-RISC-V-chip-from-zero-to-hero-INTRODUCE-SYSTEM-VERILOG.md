+++
date = '2026-12-25T09:42:00Z'
draft = false
title = 'Designing a custom 64-bit RISC-V chip from zero to hero: INTRODUCE SystemVerilog'
tags = ["series", "long-series", "project", "big-project", "long-term-project", "riscv", "chipset", "systemverilog", "semiconductor", "rtl", "riscv64"]
description = 'From zero to hero: Design your own chip!'
+++

*Written in 2026-12-25 09:41 UTC*

*Status: In progress*

# Introduction

In the previous article we set up a development environment using Docker with the latest Debian 13 (trixie) image and development kit. Now is a good time to learn about SystemVerilog. This is an industry standard language used by chip design companies such as Google, Apple, Intel, Samsung, AMD, NVIDIA, .... to design their chips

Now, let's boot up our development environment:

```bash
docker run -it --rm -v "$(pwd):/workspace" rv64i-dev
```

Wait for the shell to appear:

```bash
~/rv64i $ docker run -it --rm -v "$(pwd):/workspace" rv64i-dev
root@fa2fe034d77e:/workspace#
```

And get ready for SystemVerilog today!

# What is SystemVerilog?

