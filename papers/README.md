# Papers

Research and position papers from OnChainMonkey.

## On Visual Reproducibility in Virtualizable Public-Chain Art Systems

*A Conditional Impossibility Result for Visual Scarcity*

**OnChainMonkey, April 27, 2026** — [PDF](visual-reproducibility-2026-04-27.pdf)

### Abstract

Public ledgers enforce positional scarcity: a particular inscription, token, mint transaction, or contract address can be unique. They do not, by themselves, enforce visual scarcity. This paper gives a formal version of that claim for a deliberately specified class of public-chain art systems: systems whose rendering substrate is public-input, fresh-commitment, and virtualizable. In such systems, for every covered artifact whose simulator fits within the target commitment budget, there exists a distinct artifact whose rendered frame trace is identical in every common valid protocol state and complete render-only viewing context. The theorem is constructive: the twin obtains the original bytes, supplies modeled origin-dependent observations for the source identity, and executes the original program through a profile emulator. To make the model concrete, we instantiate the abstract assumptions with FrameScript, a small render language with explicit public-oracle, identity, context, and frame-emission operations, and prove emulator completeness for that profile. We also state a pointwise pixel-dump fallback that requires almost no substrate structure but matches only a fixed viewing context. For cross-chain copying, we separate snapshot reproducibility, which matches a fixed source state and complete render-only viewing context, from lockstep reproducibility. For render-relevant future-state-dependent art, universal lockstep matching additionally requires target-substrate access to the source-chain oracle at viewing time. Finally, we prove a limited future-state obstruction: without such access, no snapshot-only construction can match all possible futures of render-relevant future-state-dependent art. The result clarifies the boundary between visual reproducibility and provenance: public chains can make positions and histories scarce, but under the stated virtualizability assumptions they cannot make covered rendered frame traces unique.

### Citation

```
OnChainMonkey. "On Visual Reproducibility in Virtualizable Public-Chain Art Systems:
A Conditional Impossibility Result for Visual Scarcity." April 27, 2026.
https://github.com/metagood/OnChainMonkey/blob/main/papers/visual-reproducibility-2026-04-27.pdf
```
