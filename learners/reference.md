---
title: 'Glossary'
---

## Glossary

[Amazon Elastic Compute Cloud (Amazon EC2)]{#amazon-ec2}
:   The core [Amazon Web Services (AWS)](#aws) service for renting scalable virtual computing instances on demand.

[Amazon Machine Image (AMI)]{#ami}
:   A pre-configured snapshot containing an operating system, software packages, and configuration settings used to launch an [Amazon EC2](#amazon-ec2) [instance](#instance).

[Amazon Web Services (AWS)]{#aws}
:   A commercial cloud computing provider offering on-demand compute (such as [Amazon EC2](#amazon-ec2)) and storage services.

[APT (Advanced Package Tool)]{#apt}
:   The command-line package manager used on Debian and Ubuntu Linux systems to search for (`apt search`), update package metadata for (`sudo apt update`), and install (`sudo apt install`) software packages.

[Cloud computing]{#cloud-computing}
:   The practice of renting remote computing resources (processors, memory, disk storage, and networking) over the internet on demand rather than purchasing and maintaining physical hardware locally.

[High Performance Computing Cluster (HPCC)]{#hpcc}
:   A shared collection of networked computers—commonly operated by universities, research institutions, or national centers—where users submit computational jobs to a [scheduler](#scheduler).

[Instance]{#instance}
:   A single virtual computer provisioned on a cloud platform with a chosen operating system, number of processors, memory, and storage.

[IP address]{#ip-address}
:   A unique numerical identifier assigned to a computer on a network (such as `172.31.23.125`) used to locate and connect to a cloud [instance](#instance) over [SSH](#ssh).

[On-demand instance]{#on-demand-instance}
:   A cloud [instance](#instance) rented immediately at a standard hourly rate for as long as it remains running, with full control over when it is started or [terminated](#terminate).

[PuTTY]{#putty}
:   A free, open-source [SSH](#ssh) client commonly used on Windows to connect to remote Linux servers and cloud instances.

[Scheduler]{#scheduler}
:   Software on a shared [HPCC](#hpcc) that queues submitted jobs and allocates processors, memory, and runtime as resources become available.

[Secure Shell (SSH)]{#ssh}
:   An encrypted network protocol (and matching command-line tool `ssh`) for securely connecting to and running commands on a remote computer.

[Spot instance]{#spot-instance}
:   A discounted cloud [instance](#instance) backed by spare provider capacity that can be interrupted when demand or prices rise; suitable for fault-tolerant or interruptible workloads.

[`sudo`]{#sudo}
:   Short for "superuser do"; a Unix/Linux command that allows an authorized user to execute commands with administrative privileges (for example, installing system software with [APT](#apt)).

[Terminal multiplexer]{#terminal-multiplexer}
:   A program—such as [`tmux` or `screen`](#tmux-screen)—that manages persistent command-line sessions on a remote machine so running jobs continue even if your [SSH](#ssh) connection drops.

[Terminate]{#terminate}
:   Permanently shut down and delete a cloud [instance](#instance) so it stops accruing charges; logging off (`exit`) alone does not terminate a running instance.

[`tmux` / `screen`]{#tmux-screen}
:   [Terminal multiplexers](#terminal-multiplexer) that let you start named shell sessions, detach from them while processes keep running in the background, and reattach later.


