# What was found: Session save branch

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Moderate. Reactor's billing docs say idle and recoverable sessions keep a GPU reserved and metered, and advise tearing them down (https://docs.reactor.inc/resources/billing). The Rollback paper branches a world model from past decision points and reports gains of about 11 percentage points on three real robot tasks (https://arxiv.org/abs/2610.36068). vLLM-Omni contributors asked for the feature (issue 4907). No named paying customer for world-model forking was found.

## Who might pay
Robot teams that train or test policies inside large video world models, and hosts of live generated worlds that pay for idle GPUs.

## What the second check changed
The status holds. Cedana's page does show 18 copies made from one frame of the world model Matrix-Game 2.0, and its docs describe the checkpoint-then-copy steps. But the first answer was wrong that hosted services offer no saving. Reactor's hosted Helios model has save_snapshot and rewind commands that restore the generated history and random-number state, keep up to 50 snapshots, and branch from a restored one. Reactor's HappyOyster lets a user reopen a world by its id in a later session, though as a new visit rather than the exact moment left. The Everett paper also covers part of what was listed as missing: exact rewind to any past chunk, with several branches sharing one restored state. The pause-for-later need looks weak today: Google's Genie 4 caps a session at 120 seconds, says visual stability may degrade after 60 to 90 seconds, and does not support resuming. A team running its own model can save the state itself for almost nothing (0.012 ms in paper 2607.21686). I lowered the promise from 2 to 1 for these reasons.

## Closest matches
- [Reactor: Helios save_snapshot and rewind](https://docs.reactor.inc/model-api-reference/helios/schema.md) (company, near): Lets a paying user save up to 50 snapshots of a live generated video, go back to any of them and branch from there; snapshots are lost when the session ends, branches run one at a time, and Helios is steered by text rather than movement controls.
- [Reactor: HappyOyster attach_world](https://docs.reactor.inc/model-api-reference/happy-oyster/schema.md) (company, near): Lets a user save a world's id and reopen that world in a later session, but it starts a new visit and does not restore the exact live moment.
- [Everett: Exact and Efficient State Restoration for Autoregressive World Models](https://arxiv.org/abs/2612.40198) (paper, same): Restores a video world model exactly to any past chunk and branches from it on shared GPUs, tested on games, driving safety and robot handling, with the first new frame arriving up to 11 times sooner than the methods it compares against.
- [Google Genie 4 API docs](https://ai.google.dev/gemini-api/docs/genie) (company, loose): States that Genie 4 does not support resuming a session and that sessions have a hard cap of 120 seconds, so there is little to save for later on this service.
- [Cedana docs: Fork any simulator](https://docs.cedana.ai/token-factory/train-physical-ai-models/fork-any-simulator.md) (company, same): Gives the steps to checkpoint a running simulator and start copies from it; in the example each copy asks for its own GPU, and copies should stay on the same machine as the original.
- [Cedana / CedanaRL](https://cedana.com/solutions/reinforcement-learning/) (company, same): Copies any running, unmodified simulator at any step, including GPU memory and random-number state; the page shows 18 forks from one Matrix-Game 2.0 frame scored against a target, and claims the same policy quality for 2.9 instead of 38.6 GPU-hours (Cedana's own runs).
- [Cedana Token Factory docs: Forks](https://docs.cedana.ai/token-factory/concepts/forks.md) (company, same): Documents an API that checkpoints a running GPU pod while it keeps running, then starts any number of exact copies from that checkpoint, on the customer's own Kubernetes cluster.
- [Persistent Computational State: A Session-Centric Runtime for Generative World Models](https://arxiv.org/abs/2607.21686) (paper, same): Defines checkpoint, restore and fork for world-model sessions, and reports byte-identical continuation on three types of model with checkpoint and restore costing 0.012 ms against a 1.85 s generation step.
- [WorldMove (Stateful Worlds, Stateless Elasticity)](https://arxiv.org/abs/2607.10389) (paper, same): Moves a live world-model session to another GPU bit for bit, in 18.8 ms on the same machine; exactness holds only within one GPU architecture.
- [vLLM-Omni copy-on-write session fork (issue 4907, pull request 4909)](https://github.com/vllm-project/vllm-omni/issues/4907) (open source, same): Proposes branching a world-model session by sharing its memory instead of copying it, citing 37 GiB per full copy; the issue and the pull request were both still open when read.
- [TurboServe](https://arxiv.org/abs/2606.19271) (paper, near): Parks idle streaming-video sessions in CPU memory and moves live ones between GPUs, tested on production traces from Shengshu Technology, with public code.

## Turned out not to match
- vLLM-Omni issue 4907 and pull request 4909: rated 'same', but this is a proposal nobody can use as a finished feature; both were still open when I read them.
- The first answer's claim that hosted world services do not offer 'save my world and come back tomorrow' is too strong: HappyOyster on Reactor reopens a saved world by id, though not at the exact moment left.

## World model companies whose pages mention it
- [HiDream.ai](https://github.com/HiDream-ai/API-World/blob/main/docs/harness.md) (does it in house, partly): The tool's documentation says a scene's exact state and speeds can be saved and restored to continue later, with branching into alternative outcomes; this applies to its game-engine scene, not to a live neural video session moved between GPUs.
- [TraceWeave](https://traceweave.net) (does it in house): The world's full neural state can be restored and continued, with the same commands giving the same result and different commands a different future, and the filmed session used live branches; moving a session between GPUs is not mentioned.
- [ShengShu Technology](https://arxiv.org/abs/2606.19271) (does it in house): The same system can park an idle session's state in ordinary memory, resume it later and move a live session to another GPU; branching one session into copies is not mentioned.

## LLM companies it came from
Velum Labs, Temporal, InstaBox, Ardent, Paradev (formerly Superset), machine0, Prized, Boat
