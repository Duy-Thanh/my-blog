+++
date = '2026-12-23T05:07:43Z'
draft = false
title = 'Designing a custom 64-bit RISC-V chip from zero to hero: PREAPRE ENVIRONMENT'
tags = ["series", "long-series", "project", "big-project", "long-term-project", "riscv", "chipset", "systemverilog", "semiconductor", "rtl", "riscv64"]
description = 'From zero to hero: Design your own chip!'
+++

*Written in 2026-12-23 05:09 UTC*

*Status: In progress*

# My foreword and a few words to everyone

Hello everyone, It's been 2 months since my last post about the 64-bit RISC-V Chip Design project. My work was really busy during those two months, and yesterday I just got a new job (at least with salary, not like my old job, thank God)

I spent a day getting everything settled, and now, when everything is in order, we can start continuing our "little" project (well, maybe not so small :v)

Before starting this article, I would like to wish everyone a Merry Christmas and a time to enjoy the happiest and warmest Christmas and New Year holidays with your family!

Now, let's get started setting up the environment!

# What do you need?

- A Linux computer
- A development and testing toolkit for SystemVerilog

You can use any Linux distro you want, because the toolkits we need are developed for Linux.

However, what if you are using Linux but don't want your environment to be contaminated, or for some reason you don't want to install that toolkit on your Linux, or are you using Microsoft Windows or macOS?

Don't worry, we have a very powerful tool for this: **Docker**. This is also a great tool and can run cross-platform (although with Microsoft Windows, you need to get used to the GUI written in Electron which is quite heavy)

I wrote this entire series with the assumption that you are using Linux, for macOS and Microsoft Windows, here are useful links that can help you install Docker (I use Google to find these links):

- **Docker (Windows)**: [https://docs.docker.com/desktop/setup/install/windows-install/](https://docs.docker.com/desktop/setup/install/windows-install/)
- **macOS**: [https://docs.docker.com/desktop/setup/install/mac-install/](https://docs.docker.com/desktop/setup/install/mac-install/)

Or, on macOS, you can also use **OrbStack** (*Note, this is not an advertisement!*): [https://docs.orbstack.dev/quick-start](https://docs.orbstack.dev/quick-start)

