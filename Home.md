> **🚧 WORK IN PROGRESS 🚧**

This document covers how Million works. It's intended to aid in understanding the code, and helping contributors work with it.

Note that there are some design decisions that make Million somewhat unorthodox. Keep in mind that this project is quite young and unstable, and some of the implementations are bound to change down the road.

## Design Principles

The Million is is designed to accomplish a balance between being **fast and compact**, by trying to execute as **composable and scalable** as it can. It achieves this by relying on directives created by the user.

- **Maximize composability and decouple modules**

  Lucia only compiles the AST with only dynamic nodes, with static nodes being garbage collected. Lucia also optimizes the AST by making directives, dependencies, and the state's size immutable. This allows for straightforward dependency tracking and thereby making the least amount of DOM operations possible.

- **Create many opportunities for optimization**

  Many patterns in other libraries, such as the mutability of the view are often expensive on performance. Lucia attempts to resolve this through immutable directives (and thereby dependencies), allowing flexibility for the user while maintaining good performance. This way the runtime renderer does not need to check depedencies, interpretation, etc. every render cycle.

- **Keep the core as lightweight as possible**

  The goal of Lucia is to be as light as possible, meaning that to achieve this, less code needs to be written. The core should be as fundemental and simple as possible, with abstractions filling in the additional functionality.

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