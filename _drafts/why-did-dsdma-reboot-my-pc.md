---
layout: post
title: "Why Did DSDMA Reboot My PC?"
summary: "FM music is playing from a real PCI sound card in DOS. Now for the hard part: digitised sound effects. Yamaha wrote a tool for exactly this back in 1999. On my Haswell Xeon, it rebooted the PC instantly. What gives?"
tags: [MS-DOS, PC, Posts, Retrocomputing, Sound Cards]
---
<!-- DRAFT: post 4 of the five-post plan. Working title; alternatives in the session. -->
<!-- TODO: hero. No Doom photo exists from this session; candidates are vault photo 54 (clean load) or a new shot of Doom running. -->

In [the last post]({% post_url 2026-11-21-why-did-my-keyboard-freeze %}), I got FM music playing from a [Yamaha YMF724]({% link _hardware/yamaha-ymf724.md %}) in DOS, on my Supermicro X10SAE. A real PCI sound card, on a Haswell Xeon!

But FM is only half of it. The music in most games is FM, but the sound effects (the explosions, the gunshots, the speech) are digitised samples. And those need the other two things on my list: interrupts and DMA.


### Why DMA won't just work

When a game plays a digitised sound, it doesn't send the samples to the card itself. It programs the PC's [8237 DMA controller]({% link _reference/technical-glossary.md %}#dma-controller-8237) to stream them from memory to the card in the background, while the game gets on with everything else.

On an ISA card, that was easy. There was a wire running from the card straight to the 8237.

A PCI card has no such wire. The game still writes its DMA settings to the 8237's ports, and on a modern PC there's still an 8237 inside the chipset to receive them. But that's where they stop. Unlike 220h and 388h, the chipset [claims those ports for itself]({% link _reference/technical-glossary.md %}#positive-decode). [Intel's datasheet](https://www.intel.com/content/dam/www/public/us/en/documents/datasheets/8-series-chipset-pch-datasheet.pdf) lists every one of them under its own DMA controller (Table 9-2), so subtractive decode never sends them on. The card never hears a thing.


### The card has its own DMA controller

The YMF724 has a trick up its sleeve. Inside, it has its own copy of the 8237's registers: the same address, count and mode registers, laid out the same way. Back in the late 90s, some chipsets ([Distributed DMA]({% link _reference/technical-glossary.md %}#ddma)) could copy the game's DMA settings into a block like this in hardware.

Modern chipsets can't. So Yamaha wrote a program that does it in software: `DSDMA`.

`DSDMA` is a [TSR]({% link _reference/technical-glossary.md %}#tsr). It sits in memory, catches the game's writes to the 8237's ports, and repeats them into the card's own DMA registers. The card then fetches the samples from memory by itself.

I've used it before. It's what got DOS sound working on my [OptiPlex 380]({% post_url 2025-12-28-the-ugly-dell-optiplex-that-became-my-dream-retro-gaming-pc %}), on an Intel ICH7 chipset from 2005. The X10SAE's chipset is almost a decade newer. Would it still work?


### What about interrupts?

The other half is interrupts. When the card finishes playing a chunk of sound, it raises an [IRQ]({% link _reference/technical-glossary.md %}#irq) to ask the game for the next one.

A PCI card's interrupt is handed out by the BIOS at boot. Yamaha's setup tool, `SETUPDS`, reported the card on IRQ 5, which is exactly where most games expect a Sound Blaster. So, on paper, interrupts were fine. I'd find out for sure once something actually played.


### First try: an instant reboot

Yamaha's driver package comes with a batch file, `LOADTSR.BAT`. It runs `SETUPDS`, which checks whether the chipset can do DMA for the card by itself. If it can't, the batch file loads `DSDMA`.

I ran it. `SETUPDS` printed its settings, `DSDMA` printed its banner… and the PC rebooted.

![The X10SAE's screen just before the reboot. LOADTSR.BAT runs SETUPDS, which reports the Sound Blaster at 220h, IRQ 5, DMA 1, then DSDMA prints "Legacy Audio Emulation Program V1.00".](/img/x10sae-dsdma-loadtsr-before-reboot.jpg)
*The last thing on screen before the reboot: `DSDMA`'s banner.*

Every time. Straight after the banner, before anything else printed.

My first thought was the motherboard. Server boards like this one have a watchdog that resets the machine if it thinks it has hung. But the BIOS's Watch Dog Function was already disabled. Next I tried turning off WHEA, the board's hardware error reporting. Still a reboot.

<!-- TODO: optional photo 49 (the BIOS's Watch Dog Function setting). -->


### Too much memory!

It turns out this is a known `DSDMA` bug. Searching Vogons, I found [this tip from 2020](https://www.vogons.org/viewtopic.php?p=907658#p907658): "you'll either want to have himem limit visible memory to 512mb or less or DSDMA will reboot your machine."

So the cause was **too much memory**! `DSDMA` dates from 1999, and it falls over when there's too much [extended memory (XMS)]({% link _reference/technical-glossary.md %}#xms) available.

The X10SAE has 32GB, and DOS was offering about 3.5GB of it. Way too much!

The fix is to tell DOS's memory manager to hand out less. I use `HIMEMX`, which takes a `/MAX` setting. My first try was 64MB, to be safe.

That was too far the other way. `DSDMA` stopped rebooting, but now it wouldn't load at all:

![The X10SAE's screen. LOADTSR.BAT fails with "DOS/16M error: [40] not enough available extended memory (XMIN)", then DSDMA says it "requires an expanded memory manager such as EMM386.EXE with VCPI support".](/img/x10sae-dsdma-xmin-and-vcpi-errors.jpg)
*Two errors at once: not enough memory, and no VCPI.*

Two errors. The first says 64MB is below the minimum `DSDMA` needs. The second asks for an "expanded memory manager… with [VCPI]({% link _reference/technical-glossary.md %}#vcpi) support".

That second one makes sense once you know how `DSDMA` catches the game's writes. It uses the CPU's protected mode, through a memory manager like `EMM386`, to watch for accesses to the 8237's ports. My USB stick was booting `JEMMEX` with expanded memory turned off. So I swapped it for the full `JEMM386`.

512MB turned out to be the sweet spot. Here's the final `CONFIG.SYS`:

```
DOS=HIGH
DEVICE=\BIN\HIMEMX.EXE /MAX=524288   ; cap XMS at 512MB
DEVICE=\BIN\JEMM386.EXE              ; the full version, with VCPI
```

![MEM on the X10SAE after the fix: 3,553,200K of extended memory in total, with 523,963K free.](/img/x10sae-mem-after-512mb-xms-cap.jpg)
*After the fix: about 512MB of extended memory free.*
<!-- TODO: optional photo 52 (MEM before the fix) as an image-row pair. -->

And this time, `DSDMA` loaded cleanly:

![LOADTSR.BAT on the X10SAE. SETUPDS reports its settings, DSDMA prints its banner, and the DOS prompt comes back.](/img/x10sae-dsdma-loads-cleanly.jpg)
*No reboot. The prompt came back!*


### One more gap

There was one more catch. Games find the card through the [`BLASTER` variable]({% link _reference/technical-glossary.md %}#blaster-variable), and after `LOADTSR.BAT` it wasn't set.

Reading the batch file, I could see why. It only sets `BLASTER` when the chipset can do the DMA by itself. When it loads `DSDMA` instead, it skips that line:

```
@echo off
setupds /s
if errorlevel 2 goto loadtsr
set blaster=A220 I5 D1 T4
goto break

:loadtsr
DSDMA

:break
```

It looks like a plain mistake in Yamaha's file. I added the same `set blaster` line under `DSDMA`, so it's set either way.

<!-- TODO: optional photo 55 (SET showing no BLASTER, then TYPE LOADTSR.BAT). -->


### The real test: Doom

Yamaha's own test programs weren't much help. `FMMIDI` and `SBTEST` just gave me error codes (5, then 8) with no explanation.

So I went straight to the real test: Doom.

And it worked! FM music *and* digitised sound effects, from a real PCI sound card, in DOS, on a Haswell Xeon. That means the whole chain works: the game's DMA settings reach the card through `DSDMA`, and the card's interrupt reaches the game on IRQ 5.

<!-- TODO: James's reaction line here. -->
<!-- TODO: a Doom video or photo would land this moment. Nothing was captured in this session. -->


### Then Doom hung

Until the demo ended.

Doom plays a demo on its title screen. Sound and music were perfect throughout, but the moment the demo finished, the game hung. Pressing Esc to end the demo early made it hang earlier. So it wasn't a timer. It was something about the demo ending.

My first suspect was the interrupt. Maybe the card wasn't really on IRQ 5? Yamaha's package includes a tool called `YMFIRQ`, but it turned out to set the IRQ, not report it. And it failed whatever number I gave it:

![YMFIRQ on the X10SAE. With no arguments it prints "usage: ymfirq irq_number". With 7, it prints "YMF724F found." and then "error".](/img/x10sae-ymfirq-error.jpg)
*`YMFIRQ` finds the card, then gives up.*

Time for `DEBUG` again! Every PCI device records its interrupt number in register 3Ch of its configuration space. So I asked the PCI BIOS to find the card and read that register:

```nasm
A 100
MOV AX,B102        ; find a device...
MOV CX,000D        ;   ...with device ID 000Dh (the YMF724F)
MOV DX,1073        ;   ...from vendor 1073h (Yamaha)
XOR SI,SI          ;   ...the first one found
INT 1A
MOV AX,B108        ; read a byte...
MOV DI,003C        ;   ...from register 3Ch: the interrupt line
INT 1A             ; the byte lands in CL
INT 3
```
<!-- TODO: confirm this matches what was run. The vault records the method (DEBUG, 1073:000D, register 3Ch) and the result, but not the exact script. -->

`CL` came back 05. IRQ 5, exactly as configured. So that wasn't it.

The answer came by accident. I ran Duke Nukem 3D, which played perfectly, FM and sound effects both. Then I went back to Doom, without rebooting. And this time, Doom ran straight through the end of the demo, no hang.

My best guess is that `DSDMA`'s copy of the DMA controller starts out in a slightly confused state. Duke sets up the sound hardware more thoroughly than Doom does, and that leaves it in a good state for the rest of the session. I haven't proven that. But the workaround is easy: run something else that uses sound first, then Doom.


### Not everything works

Quake was another story. It refused to start its sound at all:

![Quake 1.06 starting on the X10SAE. Under "Sound Initialization" it says "Could not reset SBS_Init: SNDDMA_Init failed."](/img/x10sae-quake-snddma-init-failed.jpg)
*Quake couldn't get its sound going under `DSDMA`.*

The IRQ was fine, so that wasn't the problem. I didn't find the cause that night. <!-- TODO: decide how much of the later finding to tease here (a Jemm exception under DSDMA's own DPMI host). -->


### What's next

So the YMF724 works! Doom and Duke Nukem 3D both play with full sound, through a PCI card, on one of the fastest PCs that can still do this. Yamaha's 1999 software is doing a lot of the heavy lifting, though, and it has its quirks.

The YMF724 is the easy card, because Yamaha wrote `DSDMA` for it. Next, I tried a card with no such tool: the ESS Solo-1. That's the next post.


### Related on this site

- [Get PCI Sound Cards Working on a Modern PC]({% link _projects/get-pci-sound-cards-working-on-a-modern-pc.md %}) — the project this post is part of
- [Why Did My Keyboard Freeze?]({% post_url 2026-11-21-why-did-my-keyboard-freeze %})
- [Why Don't PCI Sound Cards Work on a Modern PC?]({% post_url 2026-10-26-why-pci-sound-cards-dont-work-in-dos-on-modern-pcs %})
- [Yamaha YMF724]({% link _hardware/yamaha-ymf724.md %})
- [Supermicro X10SAE]({% link _hardware/supermicro-x10sae.md %})
- [The Ugly Dell That Became My Dream Retro Gaming PC]({% post_url 2025-12-28-the-ugly-dell-optiplex-that-became-my-dream-retro-gaming-pc %})
- [Technical Glossary]({% link _reference/technical-glossary.md %})
