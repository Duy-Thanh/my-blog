+++
date = '2026-12-25T09:42:00Z'
draft = false
title = 'Designing a custom 64-bit RISC-V chip from zero to hero: INTRODUCE SystemVerilog'
tags = ["series", "long-series", "project", "big-project", "long-term-project", "riscv", "chipset", "systemverilog", "semiconductor", "rtl", "riscv64"]
description = 'From zero to hero: Design your own chip!'
+++

*Written in 2026-12-25 09:41 UTC*

*Status: In progress*

# My foreword and a few words to everyone

Hello everyone, It's been 2 months since my last post about the 64-bit RISC-V Chip Design project. My work was really busy during those two months, and yesterday I just got a new job (at least with salary, not like my old job, thank God)

I spent a day getting everything settled, and now, when everything is in order, we can start continuing our "little" project (well, maybe not so small :melting_face:)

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

```mermaid
flowchart TB
    subgraph VM["VIRTUAL MACHINE ARCHITECTURE"]
        direction TB
        VAPP["Application"]
        VGUEST["Guest Operating System"]
        VHYP["Hypervisor"]
        VHOST["Host Operating System"]
        VHW["Physical Hardware"]

        VAPP --> VGUEST
        VGUEST --> VHYP
        VHYP --> VHOST
        VHOST --> VHW
    end

    subgraph DOCKER["DOCKER CONTAINER ARCHITECTURE"]
        direction TB
        DAPP["Application"]
        DLIB["Application Libraries"]
        DC["Container Runtime"]
        DENGINE["Docker Engine"]
        DKERNEL["Shared Host Kernel"]
        DHW["Physical Hardware"]

        DAPP --> DLIB
        DLIB --> DC
        DC --> DENGINE
        DENGINE --> DKERNEL
        DKERNEL --> DHW
    end

    style VM fill:#3e2723,stroke:#ffab91,color:#fff
    style DOCKER fill:#0d47a1,stroke:#90caf9,color:#fff
```

For Microsoft Windows, Docker will need to create a Linux virtual machine and then run containers using the Linux kernel in that virtual machine. That's probably the reason why running Docker on Windows usually takes more resources, because the Windows kernel (NT Kernel) is not the Linux kernel and as far as I remember, the NT Kernel doesn't have this Namespace feature

As for macOS, I haven't researched how Docker runs on it, but I guess there still needs to be a Linux virtual machine, since macOS uses XNU, which is a separate kernel not Linux. If there is anything wrong or missing, please feel free to add and correct it for me!

The following figure describes the architectural overview of Docker

```mermaid
flowchart TB
    subgraph HOST["HOST MACHINE"]
        direction TB
        OS["Host Operating System<br/>Linux / Windows / macOS"]

        subgraph DOCKER["DOCKER ENGINE"]
            direction TB
            API["Docker API"]
            DAEMON["Docker Daemon<br/>(dockerd)"]

            subgraph IMAGES["IMAGE STORAGE"]
                IMG1["Ubuntu Image"]
                IMG2["Nginx Image"]
                IMG3["MySQL Image"]
            end

            subgraph CONTAINERS["RUNNING CONTAINERS"]
                C1["Container 1<br/>Ubuntu Application"]
                C2["Container 2<br/>Nginx Web Server"]
                C3["Container 3<br/>MySQL Database"]
            end

            API --> DAEMON
            DAEMON --> IMAGES
            DAEMON --> CONTAINERS

            IMG1 -.-> C1
            IMG2 -.-> C2
            IMG3 -.-> C3
        end

        KERNEL["Host Kernel<br/>Process / Network / Filesystem"]
        OS --> DOCKER
        DOCKER --> KERNEL
    end

    USER["Developer / User"] --> API

    classDef host fill:#263238,stroke:#90a4ae,color:#fff
    classDef engine fill:#1565c0,stroke:#64b5f6,color:#fff
    classDef image fill:#4527a0,stroke:#9575cd,color:#fff
    classDef container fill:#00695c,stroke:#4db6ac,color:#fff
    classDef kernel fill:#37474f,stroke:#78909c,color:#fff

    class OS,USER host
    class API,DAEMON engine
    class IMG1,IMG2,IMG3 image
    class C1,C2,C3 container
    class KERNEL kernel
```

# Install Docker

Installing Docker is quite simple; you can use the default package manager for the Linux distribution you are running. However, if you prefer not to do that (as I do), you can perform a manual installation using the installer provided directly by Docker

Open Terminal and type:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
rm get-docker.sh
```

**Note to Gentoo users**: The above script will **not work** and you will need to follow the steps below. Note, these steps are **only for Gentoo**, if you are not using Gentoo please skip this part

Open Terminal and type:

```bash
sudo emerge --ask app-containers/docker
```

**Press "Y"** button on the keyboard to enable installation:

```bash
nek0c7@gentoo ~ $ sudo emerge --ask app-containers/docker
Password: 

These are the packages that would be merged, in order:

Calculating dependencies ... done!
Dependency resolution took 4.17 s (backtrack: 0/20).

[ebuild  N     ] app-containers/runc-1.5.3  USE="seccomp -apparmor (-selinux) -test" 
[binary  N g   ] acct-group/docker-0-r3-2 
[binary  N g   ] sys-process/tini-0.19.0-r2-7  USE="args static" 
[binary  N g   ] app-containers/containerd-2.4.2-3  USE="cri seccomp -apparmor -btrfs -device-mapper (-selinux) -test" 
[binary  N g   ] app-containers/docker-29.9.3-3  USE="container-init overlay2 seccomp -apparmor -btrfs (-cuda) (-selinux) -systemd" 

Would you like to merge these packages? [Yes/No]
```

Installation will take some time, so please be patient. It usually takes a few minutes if you use Gentoo's pre-built binary, but if you don't enable the repository to use Gentoo's pre-built binary, your computer will have to be rebuilt and it will take a long time!

And then Docker Compose:

```bash
sudo emerge --ask app-containers/docker-compose
```

**Press "Y"** button on the keyboard to enable installation:

```bash
These are the packages that would be merged, in order:

Calculating dependencies ... done!
Dependency resolution took 3.18 s (backtrack: 0/20).

[binary  N g   ] app-containers/docker-cli-29.9.3-1  USE="(-selinux)" 
[ebuild  N     ] app-containers/docker-compose-5.7.1 

Would you like to merge these packages? [Yes/No] 
```

That's the section for Gentoo users. **Starting from this section onwards will be the general section, users of other distros can continue to follow from this section onwards**

Next is to turn on the service for Docker:

*(Note, the systemd part can **apply** to other distros that also use systemd such as Debian, RHEL, Ubuntu, not necessarily Gentoo, so you can use this part if your computer is running systemd, or if you use OpenRC, use the OpenRC part)*

**OpenRC**:

```bash
sudo rc-update add docker default
sudo rc-service docker start
```

**systemd**:

```bash
sudo systemctl enable --now docker.service
```

After starting the Docker service, you still need to use `sudo` to use Docker. To avoid this, add the current user to the docker group:

```bash
sudo usermod -aG docker $USER
```

`$USER` is the variable name in Bash shell that stores the current user's username

After adding a user to the Docker group, use this command to make the change take effect immediately, or log out and log back in for it to take effect:

```bash
newgrp docker
```

Finally, the equally important step is to check if Docker is installed correctly, run the following command without sudo:

```bash
docker run hello-world
```

If the result that appears is not an error requiring you to use sudo or something else, and returns something like this, then you have successfully installed Docker:

```bash
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete 
d5e71e642bf5: Download complete 
Digest: sha256:8c1bdbe92e92a6c632bd8ece95b3547a40c7607df1e44fd91f649a030a4abdd1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

# What will you need?

We have installed Docker on our device, however, having just installed Docker we cannot do anything right away, because we are still missing the Docker image, and now we will need to build the Docker image ourselves

Docker allows us to define our own `Dockerfile`, in which we will declare the OS image we want to use, as well as optionally run commands using `RUN`

We need to do three things:

- Which OS should we choose?
- What tools do we need for this project?
- What problems might we encounter?

Okay, the first question is an open question. However, I recommend that you use an OS that is a popular distro like Debian or Ubuntu, because they have a huge application store and a large user base (that's right, a large user base means a large amount of software built for it. This is also true for distros, where many users from many different professions and different uses use the same distro, there are also more software compiled for that distro and there is a larger community to help you if you encounter problems. problem with that tool on that distro)

Here, I will choose Debian. You can choose Ubuntu, and the way to install software is quite similar because they both use the APT package manager and `.deb` file. Remember to look up the image name for the operating system you are using on the official website [https://hub.docker.com/u/library](https://hub.docker.com/u/library)

Next is what we will install. I will list the software that in this series we will use:

| Packages                     | Main uses                                                       | Why is this RV64I project needed?                                                                                                                                                                                                                                                        |
| ---------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `build-essential`              | Pre-installed `gcc`, `g++`, `libc-dev` and basic C/C++ compiler tools | Verilator does not run the simulation directly but compiles your SystemVerilog code into C++ code. Without this set, the simulation binary cannot be compiled                                                                                                                            |
| `make`                         | Build automation tool via Makefile.                             | Run a single command (e.g., `make sim`, `make lint`, `make wave`...) instead of retyping a long, cumbersome string of parameters every time you modify your code. (Actually, `build-essential` already includes `make`, but I’ve listed it explicitly for the sake of clarity) |
| `git`                          | Source code version management                                  | Used to manage project repo and later clone standard test suites to run CPU tests                                                                                                                                                                   |
| `ca-certificates`              | Original set of SSL/TLS certificates                            | Without it, the Debian/Ubuntu container will report an HTTPS authentication error every time you use git clone or download files from GitHub                                                                                                                                               |
| `python3`                      | Python interpreter                                              | Write some small auxiliary scripts: convert 64-bit binary files to `.hex`, load into `$readmemh`, automatically generate test vectors, or parse log results                                                                                                                                  |
| `verilator`                    | High-speed SystemVerilog compiler and lint                      | Main tools. It both checks harsh hardware errors (accidental latches, 32/64 bit width deviation, multiple drivers), and compiles SystemVerilog circuits to C++ to run testbench super fast                                                                                                          |
| `iverilog`                     | Icarus Verilog (lightweight emulator)                           | Used to quickly test small modules when first learning to type SystemVerilog syntax (`-g2012`), no need to write cumbersome C++ testbench like Verilator                                                                                                                                              |
| `gtkwave`                      | Waveform viewer                                                 | Open the `.vcd`/`.fst` file to look at each edge of the clock pulse, see if the 64-bit register jumps to the right or wrong value. (If you already have `GTKWave` installed on the host computer, you can remove this package from the `Dockerfile` to lighten the image)                      |
| `gcc-riscv64-unknown-elf`      | C/ASM to RISC-V bare-metal cross-compiler                       | It's already 64-bit, just pass the `-march=rv64i -mabi=lp64` flag to translate the C/Assembly code straight into the program for your RV64I CPU                                                                                                                          |
| `binutils-riscv64-unknown-elf` | RISC-V binary processing toolkit (`as`, `ld`, `objdump`, `objcopy`)     | Use `objdump -d` to examine the machine code generated by the Assembly (especially the **\*W** commands with LD/SD), and objcopy to extract the raw binary/hex file to load into Instruction Memory                                                                                            |

Next are the running environment issues:

- What is the working directory in the container? Or do we have to create it ourselves on the root directory?
- What shell will we use?
- When installing software using a package manager, how can we enter data where the package manager needs us to confirm?

Especially the third question. It is 100% certain that the package manager will ask us to input something. Furthermore, the package manager is not something we can touch like the working directory and shell we will use, the package manager is part of the image and exists as an executable file.

We'll tackle the first two quickly. On most modern distros, the default is always `/bin/bash`, so we can always use `/bin/bash` without thinking. In the `Dockerfile` file, there is no statement that sets an environment variable so that Docker will read that environment variable to start the shell for us. Once the initialization process is complete, we will have to manually launch `/bin/bash`. A single simple command will help us do this:

```Dockerfile
CMD ["/bin/bash"]
```

This command specifies when the container starts, which command it will run. Since `/bin/bash` is an executable file, we can absolutely use CMD to launch `/bin/bash` **after the entire initialization and installation process of our previous software and the internal image has been completed**

I bolded them for a reason. Yes, this command will be placed at the **end of the Dockerfile**, although it can be placed anywhere, and it depends on the purpose and intention of the programmer. That means, with this image, we will not need to run any more special commands, we will just need to run `/bin/bash`, because we are doing a chip design project, and all the software we have installed before and no further configuration is needed

By the way, here's a great question:

*"So when launching a container, when using CMD ["/bin/bash"], NO SHELL is running before, then, how is the /bin/bash command launched?"*

In fact, Docker does not need to have a shell running before launching `/bin/bash`. Docker Runtime (`runc`, where `runc` is an executable file that runs on the host operating system) uses syscall to spawn processes. Syscall (System Call) is the gateway for user area applications (Ring 3/EL0) to communicate and use kernel services that are located in a higher privileged area (Ring 0/EL1)

The execution flow will essentially be:

```mermaid
flowchart TD
    A["docker run -it my-image"] --> B["Docker CLI"]
    B --> C["Docker Daemon"]
    C --> D["containerd"]
    D --> E["containerd-shim"]
    E --> F["OCI Runtime"]

    F --> G["Create container environment"]
    G --> H["Configure namespaces"]
    H --> I["Configure cgroups"]
    I --> J["Configure root filesystem"]
    J --> K["Prepare process execution"]

    K --> L["execve('/bin/bash', argv, envp)"]
    L --> M["Linux Kernel"]
    M --> N["Load ELF executable"]
    N --> O["Initialize process memory"]
    O --> P["Start /bin/bash"]

    style L fill:#1565c0,color:#fff
    style M fill:#4527a0,color:#fff
    style P fill:#00695c,color:#fff
```

There are no extra steps to launch an intermediate shell before `/bin/bash`. Instead, `runc init` replaces itself with `/bin/bash` using `execve()`. Because runc init holds PID 1 only to set up the container environment (namespaces, cgroups, rootfs), its job ends right there, it has no signal-handling code like a real Linux init. If you add a dedicated init process like `tini`, leaving runc init on PID 1 would conflict with it.

Normally, when a program finishes its work, it exits. While the host's PID 1 exiting triggers a kernel panic, inside a container's PID namespace, PID 1 exiting causes the kernel to terminate all other processes in that namespace and shut down the container. That is why control is handed off directly to `/bin/bash` or `tini`.

With this setup, the exit code of PID 1 (e.g., `/bin/bash`) becomes the exit code of the container itself, and you save the memory that runc init would otherwise keep occupying

For example:

```c
#include <unistd.h>

int main() {
    char *args[] = {
        "/bin/bash",
        NULL
    };

    char *env[] = {
        "PATH=/usr/bin:/bin",
        NULL
    };

    execve("/bin/bash", args, env);

    return 1;
}
```

I plan to do a series about Docker right after this project, and I will talk in more detail about this, stay tuned!

The next problem is the working directory. In containers, the default user is root and has no working directory. We need to create and set it to the working directory so that when the container starts up, we are already in the working directory, no need to `cd` anymore

To do this, we can use 

```Dockerfile
RUN mkdir /workspace && cd /workspace
```

But wait, Docker even has its own keyword to solve this problem, so we will use it quickly. This command must be placed before `CMD ["/bin/bash"]` and of course after the entire software initialization and installation process is complete:

```Dockerfile
WORKDIR /workspace
```

The next issue is the OS container image we will use. Since we are committed to using Debian, at the time of writing, we have the latest version, Debian 13 (trixie). But Debian Trixie's original container image is crammed with unnecessary tools, so we'll use the slim version to remove those unnecessary tools:

```Dockerfile
FROM debian:trixie-slim
```

It needs to be placed at the beginning of the `Dockerfile` file

Next, to prepare in advance for `apt` to ask you Yes/No questions or input, set an environment variable to tell Debian that this is a non-interactive environment (because when building the image, there is no way to send input):

```Dockerfile
ENV DEBIAN_FRONTEND=noninteractive
```

This paragraph needs to be placed before the section installing the necessary software and tools. And the biggest block will be the one that installs the software using `apt`:

```Dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    make \
    git \
    ca-certificates \
    python3 \
    verilator \
    iverilog \
    gtkwave \
    gcc-riscv64-unknown-elf \
    binutils-riscv64-unknown-elf \
    && rm -rf /var/lib/apt/lists/*
```

Thus, the entire file content will be:

```Dockerfile
FROM debian:trixie-slim

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    make \
    git \
    ca-certificates \
    python3 \
    verilator \
    iverilog \
    gtkwave \
    gcc-riscv64-unknown-elf \
    binutils-riscv64-unknown-elf \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
CMD ["/bin/bash"]
```

Open your editor (Visual Studio Code or whichever one you are familiar with), create a new folder to serve as your workspace, and paste the code above into a file named `Dockerfile` located at the root of that folder. Throughout this series, I will assume that you are using Visual Studio Code (it's free and has an extensive ecosystem)

Now, press `` Ctrl + ` `` to open Terminal inside Visual Studio Code. Here, we need to do two things: Once the `Dockerfile` has been defined, we will use it to create a container image that comes with pre-installed toolkits (think of it as the "Swiss Army knife" for this entire project) and an interactive shell interface:

```bash
docker build -t rv64i-dev .
```

Now you will need to sit and wait for Docker to build the image for you, and if you do not encounter any errors, you will see long lines of logs running on the Terminal screen. Don't worry, it's doing its job!

The build process is quite fast, because originally we just pulled the original Debian image and installed the toolkit, so it will depend more on your network speed than your computer configuration. It usually takes less than five minutes. If it takes longer, please wait patiently and don't press `Ctrl + C`!

If you see these log lines at the end, the image has been built:

```bash
...
Processing triggers for systemd (257.13-1~deb13u1) ...
Processing triggers for libc-bin (2.41-12+deb13u6) ...
Processing triggers for ca-certificates (20250419+deb13u1) ...
Updating certificates in /etc/ssl/certs...
0 added, 0 removed; done.
Running hooks in /etc/ca-certificates/update.d...
done.
 ---> Removed intermediate container 9dad8272d198
 ---> 5c16103cefa0
Step 4/5 : WORKDIR /workspace
 ---> Running in 3be8ddfa5630
 ---> Removed intermediate container 3be8ddfa5630
 ---> c4c9cdff22f1
Step 5/5 : CMD ["/bin/bash"]
 ---> Running in b57c3b890a9b
 ---> Removed intermediate container b57c3b890a9b
 ---> 3c27dcc08b65
Successfully built 3c27dcc08b65
Successfully tagged rv64i-dev:latest
```

***(Note: You might encounter this warning (2026/12/25), but don’t worry! It simply means that this command is slated for removal in a future release, and you can still use it for now. I will provide an update if anything changes later on!)***:

```bash
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/
```

Once the image has been built, we can absolutely create multiple containers with that one image, and later if needed, you can update this image by deleting the old image and running the build command again, so it's very convenient

Now, we need to create the working container. The image itself is just like a hard drive that stores the OS, it's static, so we need to create a container, which is like a skeleton, and mount that image as rootfs. We also need a way to move the code we write from the host into the container

Therefore, the easiest way is to create a temporary container each time we work and mount our working directory in the container (which is the /workspace directory) with our current working directory on the host computer.

The following command can do that:

```bash
docker run -it --rm -v "$(pwd):/workspace" rv64i-dev
```

And since `/bin/bash` is currently PID 1, when you type `exit`, the container will also exit, and since this is a temporary container, our original image will be clean and completely reusable for the next run

Now, try creating a file in your working directory on the host computer, then run the above command. Here, I will use `touch hello.txt` to create an empty `hello.txt` file, then run the temporary container launch command as above to check if it is really connected:

```bash
~/rv64i $ touch hello.txt
~/rv64i $ ls
Dockerfile  hello.txt
docker run -it --rm -v "$(pwd):/workspace" rv64i-dev
root@ac57923bfb5e:/workspace#
```

By default we are root, so there is no need to run sudo if unfortunately we need it later. Now that we are in our working directory in the container, let's try to check if the file hello.txt exists:

```bash
root@ac57923bfb5e:/workspace# ls
Dockerfile  hello.txt
root@ac57923bfb5e:/workspace#
```

Fine! Now type `exit` and check if any containers are still running:

```bash
root@ac57923bfb5e:/workspace# exit
exit
~/rv64i $ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED      STATUS                  PORTS     NAMES
d1180abd21f2   hello-world   "/hello"   2 days ago   Exited (0) 2 days ago             xenodochial_sammet
```

There are no more running containers, the `hello-world` container was used to check if Docker was installed correctly in the previous section and it has also exited, in addition there are no more running containers. For comparison, when the container is running, it will have (not counting the `hello-world` container):

```bash
~/rv64i $ docker ps -a
CONTAINER ID   IMAGE         COMMAND       CREATED         STATUS                  PORTS     NAMES
fa2fe034d77e   rv64i-dev     "/bin/bash"   6 seconds ago   Up 5 seconds                      cool_wiles
d1180abd21f2   hello-world   "/hello"      2 days ago      Exited (0) 2 days ago             xenodochial_sammet
```

We can clearly see the difference when the container is running and a new container will appear using our `rv64i-dev` image. Since this is a temporary container, when you type `exit`, the container will exit (because /bin/bash is PID 1), and the container will also be purged from the list of containers when checked with `docker ps -a`

# Conclusion

In the next article of this series, we will learn together about SystemVerilog, our main programming language in this project. This is also the industry standard programming language that all semiconductor and chip development corporations such as Google, Apple, and Samsung use

However, to go from a chip design specified by SystemVerilog to actually holding a chip of our own design requires one more step, which is through EDA and the PDK software suite

Unfortunately, this is the hardest step because this is the most exclusive and closed playground from tools to libraries. Currently, Synopsys EDA and Cadence EDA are the two best tools, but they are closed and you have to pay millions of dollars to a clear legal entity with a PDK set that is closed by each chip foundry

Even more difficult, PDK is not a unified set of libraries, but is exclusively based on the proprietary data of each chip foundry's machines and they do not share with each other. For example, TSMC's PDK is completely different from Samsung's PDK and Intel's PDK. Even Samsung does not know what TSMC's PDK is like, just as Intel cannot know what Samsung's PDK is like. It is each corporation's secret, protected as their vital asset. As well as difficulties due to geopolitical barriers, laws, and export control policies

Therefore, EDA and molding into actual physical chips is beyond the coverage of this series. I can only suggest what you should do when you want to cast it into a real physical chip. Please understand that

The Christmas and New Year holidays are coming. Hope you have a peaceful holiday with your loved ones!

**Merry Christmas and Happy New Year 2027!**