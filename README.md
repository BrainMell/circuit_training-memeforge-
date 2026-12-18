# MemForge 🧠⚙️

### Trying to use reinforcement learning to make memory chip design less of a manual process.

So basically, I've been interested in AlphaChip for a while now, specifically how Google used reinforcement learning to approach chip floorplanning. And I've been thinking about how I could take that general idea and apply it to memory design, particularly SRAM.

The idea isn't to just recreate AlphaChip or make another PCB layout tool. I want to explore whether I can use similar ML techniques to optimise how SRAM components are arranged, while taking into consideration the actual physical constraints that come with memory design.

## What am I actually trying to build?

Something along these lines:

```mermaid
flowchart TD
    A[SRAM Specifications] --> B[Generate a Design]
    B --> C[Placement Environment]
    C --> D[RL / ML Model]
    D --> E[Optimised Placement]
    E --> F[Run Evaluation]
    F --> G[Results + Feedback]
    G -->|Improve and repeat| D
```

The model shouldn't just produce an arrangement and call it a day. I want to be able to evaluate the result, measure how good or bad it is, and use that information to improve subsequent attempts.

## Why SRAM?

Because memory design has its own set of interesting constraints. You're dealing with things like area, timing, connectivity and the physical arrangement of components.

I want to see how much of this process can be optimised through ML instead of relying entirely on conventional approaches.

And eventually, I'd like to experiment with different memory configurations and see how well the models generalise between them.

## What I want to experiment with

- Using conventional placement methods as a baseline.
- Training an RL model for SRAM-specific placement.
- Investigating whether AlphaChip's existing approach or pretrained models can be adapted to this problem.
- Comparing different placements using actual physical design metrics.
- Experimenting with different optimisation strategies and seeing what actually produces better results.

## What I'll be measuring

- Wirelength
- Area utilisation
- Placement density
- Routing congestion
- Timing-related constraints
- Placement legality

## The general idea

I don't necessarily expect the first approach to work. There's a lot to figure out, especially how to represent SRAM designs in a way that an ML model can actually work with.

The point is to experiment, establish baselines, compare approaches and hopefully end up with something that produces measurable improvements.

## Current state

This repository is based on Google's AlphaChip / Circuit Training codebase. I'm using it as a starting point while I investigate what can be reused, what needs to be modified and what needs to be built specifically for SRAM.

**Very much a work in progress.**
