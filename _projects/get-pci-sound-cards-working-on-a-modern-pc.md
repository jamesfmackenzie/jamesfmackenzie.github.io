---
layout: post
title: Get PCI Sound Cards Working on a Modern PC
date: '2026-10-26 23:00:00'
tags: [MS-DOS, PC, Projects, Retrocomputing, Sound Cards]
series: "PCI Sound on a Modern PC"
status: in progress
hero: isa-and-pci-sound-cards.jpg
hero_alt: "An ISA sound card and a PCI Sound Blaster Live! 5.1, side by side"
---

I want to play original DOS games stupidly fast, with sound from a real late-1990s sound card. This project is about finding the fastest PC that can still run a real 1990s sound card in native DOS, and getting the cards working in it with real hardware, not emulation.

### Project Notes

Status | In progress
Goal | Find the fastest PC that can run a late-1990s PCI sound card in native DOS, and get DOS games playing through it in hardware, not emulation.

It started with [I Love Software Rendering]({% post_url 2026-10-13-i-love-software-rendering %}), which is why I want a fast PC running native DOS in the first place.

[Why Don't PCI Sound Cards Work on a Modern PC?]({% post_url 2026-10-26-why-pci-sound-cards-dont-work-in-dos-on-modern-pcs %}) sets out the problem, and the four things that have to work. Then [Finding the Fastest Possible DOS PC]({% post_url 2026-11-15-finding-the-fastest-possible-dos-pc %}) works out which chipsets and CPUs can still host a PCI sound card in DOS.

[Why Did My Keyboard Freeze?]({% post_url 2026-11-21-why-did-my-keyboard-freeze %}) is where the real work starts: switching on subtractive decode in the bridge and the chipset, a frozen keyboard, and first sound.

[Getting Sound Effects Working in DOS]({% post_url 2026-12-21-getting-sound-effects-working-in-dos %}) adds the digitised sound effects, with Yamaha's `DSDMA`, a PC with too much memory for DOS, and Doom playing with full sound.

{% include series-list.html %}

More details:

- [Supermicro X10SAE]({% link _hardware/supermicro-x10sae.md %}) — the board I'm using, with real PCI slots
- [Technical Glossary]({% link _reference/technical-glossary.md %}) — the terms that come up along the way
- [SBEMU]({% link _software/sbemu.md %}) — the emulation alternative
- [SBEMU Just Killed Your DOS Gaming PC]({% post_url 2023-03-12-sbemu-just-killed-your-dos-gaming-pc %})
- [I made 3Dfx Voodoo2 work on a modern PC!]({% post_url 2026-08-30-voodoo-2-on-a-modern-pc %}) — another PCI card on a modern board, through a PCIe-to-PCI adapter

The project continues!

<br />
