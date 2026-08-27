# ARCHMAC Modes

ARCHMAC has three operational profiles so the normal desktop can remain visually polished without sacrificing an easy path to lower overhead.

## Fancy

**Default polished workstation experience.**

Intent:

- full visual effects
- animations
- transparency/blur/shadows where configured
- balanced power behaviour
- normal desktop workflow

Use Fancy unless the machine is demonstrably constrained.

## Performance

**For gaming or sustained heavy workloads.**

Intent:

- reduce expensive compositor effects
- reduce non-essential background visual work
- keep the same workstation usable
- avoid permanent config degradation

Performance mode exists so optimisations are reversible.

## Battery

**For mobile operation.**

Intent:

- reduced compositor overhead
- power-saving profile
- preserve essential desktop usability
- minimise unnecessary background work

## Doctrine

Do not permanently strip effects from Fancy because the Intel HD 4000 is old.

Measure first.

If a workload needs fewer effects, switch profiles.

This keeps one known-good polished configuration while still providing controlled fallbacks.

## Verify current mode

Use the ARCHMAC helper scripts/configuration in the main repository as the canonical authority. Do not infer current mode from appearance alone.
