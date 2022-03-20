This document covers how Million works. It's intended to aid in understanding the code, and helping contributors work with it.

Note that there are some design decisions that make Lucia's core somewhat unorthodox. Keep in mind that this project is quite young and unstable, and some of the implementations are bound to change down the road.

## Design Principles

The Million is is designed to accomplish a balance between being **fast and compact**, by trying to execute as **composable and scalable** as it can. It achieves this by relying on directives created by the user.
