# Session save branch

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Save the exact state of a live generated world so it can be paused, moved to another GPU, or branched into many copies.

## Has anyone done it?
Taken. Yes, this is taken: Cedana's early-access CedanaRL copies a running world model exactly, Reactor's paid API already lets users save a live video world and branch from it within a session, and a paper from 24 December 2026 (Everett) gives exact rewind and branching on shared GPUs.

## What is still missing
A hosted service that saves the exact live moment, frees the GPU, and restores it days later or on a different type of GPU; I found none. Many parallel branches on one GPU as a finished product: Cedana's example uses one GPU per copy, Reactor's branches run one at a time, and Everett is a paper. No named paying customer for world-model branching was found. I did not reopen WorldMove or TurboServe, and I did not check whether Everett's code is public. Odyssey's docs could not be reached, and the PixVerse docs index I opened showed nothing on saving.

## The simplest thing people would do instead
A team that runs its own model saves the model's memory, recent frames and random-number state itself; anyone else restarts from the last few seconds of frames, or uses Cedana on the whole process.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
