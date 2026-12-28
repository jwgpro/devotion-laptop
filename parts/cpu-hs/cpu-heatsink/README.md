# CPU heatsink

Heatpipe heatsink for the CPU.

> [!IMPORTANT]
> Actual files pending release.

![Photo of the real thing](docs/cpu-heatsink-photo.jpg)

Heavily inspired by the Intel HTS1155LP, but angled with the assumption of a PCI-E dGPU being above the CPU.

The copper block over the CPU has x2 M2.5 threads which are used to affix a mounting bracket.

The extruded aluminium block with heatpipes incurs significant (4-figure USD) upfront tooling costs for manufacturing (NRE, non-recurring engineering), after which the unit cost should be low (~$15 USD). This violates the project goal of all parts being easily manufacturable down to 1 piece. I will consider an alternative design more amenable to 1-offs or DIY.

Soldering the heatpipes is probably better for thermal transfer than pressing.

> [!WARNING]
> As the mounting brackets are designed with no particular socket height in mind, it's possible to overtighten the heatsink while mounting, and over-flex the motherboard. So don't!

## Alternatives

### Off-the-shelf

The geometry of this heatsink is specialised enough that the concept of an alternative doesn't really make sense, but here are some anyway.

- [Intel HTS1155LP](https://cdrdv2-public.intel.com/840962/intelthermalsolutionhts1155lp.pdf) is probably the closest analogue. The KDB0712HB blower fan needs cutting at the back in order to fit into [lower-chassis](../../chassis/lower/lower-chassis/). A long duct would also be needed to channel exhaust out the back of the case.
- Low-profile heatsinks are discussed in [the main README](../../../README.md#heatsinks).

### DIY

This is probably going to be far more cost-effective for a 1-off than paying for manufacturing NRE. I haven't done it, but [this post](https://smallformfactor.net/forum/threads/itx-laptops-means-to-build-one.19810/post-294603) describes an approach combining off-the-shelf parts.

## Licence

CERN-OHL-S-2.0
