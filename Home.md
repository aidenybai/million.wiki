> **🚧 WORK IN PROGRESS 🚧**

This document covers how Million works. It's intended to aid in understanding the code, and helping contributors work with it.

Note that there are some design decisions that make Million somewhat unorthodox. Keep in mind that this project is quite young and unstable, and some of the implementations are bound to change down the road.

## Design Principles

The Million is is designed to accomplish a balance between being **fast and compact**, by trying to execute as **composable and scalable** as it can. It achieves this by relying on directives created by the user.

- **Maximize composability and decouple modules**

  Million has a highly decoupled API, with modules for additional features opt-in. This allows you to explicitly define the amount of JavaScript you want to ship, while allowing your Virtual DOM to scale. 

- **Create many opportunities for optimization**

  Million's goal is to allow for many areas of possible optimization by a compiler through [Flags](https://millionjs.org/docs/api/advanced/flags), [Deltas](https://millionjs.org/docs/api/advanced/delta), and [Keys](https://millionjs.org/docs/api/basics/m#optimization-via-keys). This means that if one optimization approach doesn't work, another will. Optimization strategies can also be used in conjunction if beneficial, allowing for optimal performance.

- **Two-pass (diff + patch batching) strategy**

  Million uses a two-pass strategy for diffing and patch. Diffing is done in one pass and patches are collected in a `Effect` array. These patches can be executed in a batch at a scheduled time. This means that reflows and repaints are not calculated along with diffing in the event loop, allowing for segregation and scheduling to occur to improve UI smoothness.  

- **Immutable virtual nodes**

  Million assumes that all virtual nodes (**NOT** including entities) to be immutable and non-persistent. If virtual nodes are mutable, there will be an initialization cost and weird side effects and unnecessary complexity that Million attempts to avoid.

## Overview

<p align="center">
  <img width="750" src="https://raw.githubusercontent.com/aidenybai/million/main/.github/assets/process-diagram.svg" />
</p>

### Compile

### Diff

#### Node Driver

#### Props Driver

#### Children Driver

### Patch