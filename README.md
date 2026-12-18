# MemForge

### Messing around with reinforcement learning for SRAM design.

So I've been looking into AlphaChip and how Google used reinforcement learning for chip floorplanning. It's a pretty interesting approach, and I started wondering how much of that idea I could use for memory design, especially SRAM.

I'm not trying to make another AlphaChip clone or a PCB layout tool. I want to see if I can get an ML model to help figure out better ways to arrange SRAM components, while still dealing with the physical constraints that come with actually designing a chip.

## What am I actually trying to build?

Roughly something like this:

```mermaid
flowchart TD
    A[SRAM Specifications] --> B[Generate a Design]
    B --> C[Placement Environment]
    C --> D[RL / ML Model]
    D --> E[New Placement]
    E --> F[Evaluate the Result]
    F --> G[Feedback]
    G -->|Try again| D
```

The important part is the feedback loop. I don't want the model to just spit out a placement and call it a day. I want to run it through an evaluation, see where it did well or messed up, then use that to improve the next attempt.

## Why SRAM?

Memory design has a lot going on under the hood. Where things are placed matters, and there are constraints around area, timing and connectivity that you can't just ignore.

I want to see how well ML can handle some of that, and whether it can find placements that are actually better than the usual methods. I'd also like to try different SRAM configurations and see if anything I train can work across more than one setup.

## What I want to experiment with

- First, get a conventional placement approach working so I have something to compare against.
- Try training an RL model specifically for SRAM placement.
- See whether parts of AlphaChip, including its existing training setup or checkpoints, are useful here.
- Try different optimisation approaches and compare the results.
- Find out what works, what doesn't, and why.

Some of the things I'll be looking at:

- Wirelength
- Area utilisation
- Placement density
- Routing congestion
- Timing
- Whether the placement is actually legal

## Current state

The repo is currently based on Google's AlphaChip / Circuit Training codebase. I'm starting from there and figuring out which parts I can reuse, which ones need changing, and what I'll have to build myself for SRAM.

There are still quite a few things I need to figure out, especially how to represent the SRAM design and connect it to the placement and evaluation side of things.

Anyway, that's the idea. I'll be experimenting with it as I go, so expect things to change.

**Work in progress.**
