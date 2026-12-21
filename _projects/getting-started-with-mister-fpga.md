---
layout: post
title: Getting Started with MiSTer FPGA
date: '2021-01-31 12:00:00'
tags: [Emulation, MiSTer FPGA, Projects, Retrocomputing, Retrogaming]
series: "Getting Started with MiSTer FPGA"
status: completed
---

MiSTer is an open project that recreates classic computers, game consoles and arcade machines using modern FPGA hardware. I planned to deep-dive on some of the retro computing cores, but first I wanted to get the basics right.

### Project Notes

Status | Completed
Goal | Get a MiSTer FPGA set up and ready for the cores

I started with a [hardware overview]({% post_url 2020-08-22-mister-fpga-introduction-and-hardware-overview %}): the Terasic DE10-Nano board, the cores, the Linux-based OS that runs them, and the add-ons. Then I [installed and set up MiSTer]({% link _howto/how-to-setup-mister-fpga.md %}), and finally [set up network access]({% link _howto/how-to-setup-mister-fpga-network-access-and-copying-files.md %}) so I could copy games and files onto it.

With the basics in place, I moved on to the retro PC: [DOS Gaming on MiSTer FPGA]({% link _projects/ms-dos-gaming-on-mister-fpga-with-the-ao486-core.md %}).

{% include series-list.html %}

More details:

- [MiSTer FPGA]({% link _hardware/mister-fpga.md %}) — what MiSTer is, and the add-on boards I use

<br />
