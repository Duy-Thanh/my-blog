+++
date = '2026-12-23T05:07:43Z'
draft = false
title = 'Designing a custom 64-bit RISC-V chip from zero to hero: PREPARE ENVIRONMENT'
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

# Why Docker?

Like I said, if you're using Linux, it's up to you whether you want to use Docker or not, because it's native Linux. However, for those who are using Microsoft Windows or macOS, they need to use Docker, because the tools we are about to use throughout are developed for Linux.

Docker is not virtualization like QEMU KVM or VMWare or VirtualBox that you often see. Docker does not virtualize any hardware, instead, it takes advantage of the Linux kernel with its accompanying feature called Namespace for isolation. That means our containers will use the same Linux kernel as the host operating system. This accidentally turns Linux into Docker's home turf

For Microsoft Windows, Docker will need to create a Linux virtual machine and then run containers using the Linux kernel in that virtual machine. That's probably the reason why running Docker on Windows usually takes more resources, because the Windows kernel (NT Kernel) is not the Linux kernel and as far as I remember, the NT Kernel doesn't have this Namespace feature

As for macOS, I haven't researched how Docker runs on it, but I guess there still needs to be a Linux virtual machine, since macOS uses XNU, which is a separate kernel not Linux. If there is anything wrong or missing, please feel free to add and correct it for me!

# Install Docker

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```