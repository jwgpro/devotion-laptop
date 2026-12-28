# Devotion: Thin-ITX Laptop

Devotion is a productionised, modular laptop based around the thin-ITX motherboard standard.​

> [!IMPORTANT]
>
> This project is still in prototype; expect rough edges, and there's nothing for sale yet. Discussion and feedback is still welcome here, or via any of the below.
>
> [SFF Network thread](https://smallformfactor.net/forum/threads/devotion-thin-itx-laptop.19135/) - dev blog style updates and discussion, including the most recent [End of 2026 update](https://smallformfactor.net/forum/threads/devotion-thin-itx-laptop.19135/post-297036)
>
> Email: jwgpro@jrfg-electronics.co.uk
>
> "Discord": jrfg_electronics

> [!IMPORTANT]
>
> Even the _first pass_ documentation in these git repos is still not complete. To be done:
>
> - Clean up _[Displays](#displays)_
> - _[Assembly](#assembly)_ drawings
> - Release files and release notes for `src`, `parts`, `cables` (they need cleaning up)
> - A photo album? Somewhere out of the way
> - The sections between _[Table of Motherboards](#table-of-motherboards)_ and _[Build parts list](#build-parts-list)_ are visually repetitive, so they're hard to navigate. Might need some banner images, or maybe I split them to another doc, dunno yet

![Overview of components](docs/components-overview.png)
![Photo of the real thing as it stands](docs/exterior-photo.jpg)

## Project structure and status

Each component has a README describing how to manufacture it, known issues, and sensible alternatives, including DIY, where relevant.

This README also serves as documentation for how to make a thin-ITX laptop generally. "Devotion" is just my implementation of that.

Component status is given by ⬜ (has release) and 🟨 (in progress). These will be used throughout the README when referring to the component.

- [devotion-laptop](https://github.com/jwgpro/devotion-laptop) (you are here)
  - All the mechanical chassis parts for the laptop, including the CPU heatsink.
  - [src](src/)
    - [cad-project](src/cad-project) - FreeCAD project files
  - [cables](cables/)
    - [display](cables/display/)
      - [edp-cable-aces](cables/display/edp-cable-aces) ⬜
  - [parts](parts/)
    - [chassis](parts/chassis/)
      - [display](parts/chassis/display/)
        - [edp](parts/chassis/display/edp/)
          - [display-chassis-edp](parts/chassis/display/edp/display-chassis-edp/) ⬜
          - [display-cover-edp](parts/chassis/display/edp/display-cover-edp/) ⬜
          - [display-filler-edp](parts/chassis/display/edp/display-filler-edp/) 🟨 Not a high priority
        - [lvds](parts/chassis/display/lvds/)
          - [display-chassis-lvds](parts/chassis/display/lvds/display-chassis-lvds/) 🟨 Give me a sec
          - [display-cover-lvds](parts/chassis/display/lvds/display-cover-lvds/) 🟨 Give me a sec
          - [display-filler-lvds](parts/chassis/display/lvds/display-filler-lvds/) 🟨 Not a high priority
      - [lower](parts/chassis/lower/)
        - [lower-chassis](parts/chassis/lower/lower-chassis/) ⬜
        - [lower-dgpu-vent-cover](parts/chassis/lower/lower-dgpu-vent-cover/) ⬜
        - [lower-filler](parts/chassis/lower/lower-filler/) 🟨 Not a high priority
      - [lower-plates](parts/chassis/lower-plates/)
        - [desktop-plate](parts/chassis/lower-plates/desktop-plate/) ⬜
        - [kb-plate-choc](parts/chassis/lower-plates/kb-plate-choc/) 🟨 Finalised after `devotion-kb-choc`
        - [kb-interface-choc](parts/chassis/lower-plates/kb-interface-choc) 🟨 Finalised after `devotion-kb-choc`
        - [kb-plate-dell](parts/chassis/lower-plates/kb-plate-dell) ⬜
    - [cpu-hs](parts/cpu-hs/)
      - [cpu-heatsink](parts/cpu-hs/cpu-heatsink) ⬜
      - [cpu-heatsink-bracket-lga1155](parts/cpu-hs/cpu-heatsink-bracket-lga1155) ⬜
      - [cpu-heatsink-bracket-lga1700](parts/cpu-hs/cpu-heatsink-bracket-lga1700) ⬜
      - [cpu-heatsink-bracket-lga1155-1700](parts/cpu-hs/cpu-heatsink-bracket-lga1155-1700) ⬜
    - [misc](parts/misc/)
      - [dgpu-io-bracket-rtx4060lp](parts/misc/dgpu-io-bracket-rtx4060lp) ⬜
- [devotion-ups](https://github.com/jwgpro/devotion-ups)
  - 200W DC-DC UPS, providing battery power and consistent power inputs.
  - **Status**: 🟨 PCBs in progress, via contractor
- [devotion-kb-choc](https://github.com/jwgpro/devotion-kb-choc)
  - "Mechanical" keyboard supporting Choc V1/V2 switches and [Procyon](https://github.com/george-norton/procyon) 57x80 touchpad.
  - **Status**: 🟨 PCB in progress, via contractor. Procyon working well
- [devotion-kb-controllers](https://github.com/jwgpro/devotion-kb-controllers)
  - USB keyboard controllers for thin OEM laptop keyboards (e.g. ThinkPad T420).
  - **Status**: 🟨 I made a basic variant for ThinkPad keyboards; more to come, including Dell Precision 7510
- [devotion-usb-a](https://github.com/jwgpro/devotion-usb-a)
  - Board exposing x2 USB-A 2.0 ports to the chassis' left exterior - or interior - from motherboard headers.
  - **Status**: 🟨 Evaluated. Looks easy enough. Depends on final UPS geometry
- [devotion-dp-edp](https://github.com/jwgpro/devotion-dp-edp)
  - DisplayPort-to-eDP driver board, for motherboards without native eDP output.
  - **Status**: 🟨 Evaluated. Looks easy enough
- [devotion-pcie-riser](https://github.com/jwgpro/devotion-pcie-riser)
  - 1U unpowered PCI-E riser board.
  - **Status**: 🟨 Evaluated. Looks easy enough

In scope for initial release, but needs evaluation: angled 4-pin power connector board or cable, to finalise after UPS; lid magnets; 1-off-manufacturable CPU heatsink alternative.

Not in scope right now: speakers, lid switch, dGPU single-slot heatsink mods (see also [n3rdware](https://n3rdware.com/)), powered PCI-E riser, webcam, microphone.

See also _[How do I use this to build a laptop?](#how-do-i-use-this-to-build-a-laptop)_, _[Build parts list](#build-parts-list)_.

## Project goals

![Message by me, Wednesday 12th June 2019 at 00:23:12: I've also been thinking about why there doesn't exist a "generic modular laptop form factor" like ATX for desktops. I wonder if that's really technical or just more political. Most laptops come out with very similar dimensions so you'd think there could be a standard implemented.](docs/conception.png)

Short version: a desktop-like computer in a laptop form factor.

- Desktop-level performance

- "Productionised": Minimal handworking or soldering, just buy parts and assemble them

- "Modularity" by interoperability: Stick to standard interfaces, _which are likely to be well-supported into the future_, instead of unicorn proprietary parts; reduce dependence on a single vendor. Use common off-the-shelf components where possible. Custom components should remain useful outside of the project.

- Manufacturable at scale for retail, and down to 1 piece, using common techniques available via accessible suppliers, to help individuals manufacture modified designs

- Cost-effective rather than "premium"

- My own requirements: 17.3" display, keyboard with numpad, touchpad with 3 physical mouse buttons

How well those goals have been achieved may vary by component.

Historical remarks can be found in the OP of the [SFF Network thread](https://smallformfactor.net/forum/threads/devotion-thin-itx-laptop.19135/).

See also _[Alternatives](#alternatives)_.

## Specifications

As a desktop-like machine in a laptop form factor, you can expect to use mid-range desktop CPUs around 65W TDP, and low-profile PCI-E graphics cards. See _[Suggested builds](#suggested-builds)_.

Chassis dimensions are based around 17.3" eDP displays: approximately 410 mm width, 280 mm depth, 44-53 mm height depending on keyboard configuration; thin for OEM laptop keyboards, or thick for mechanical Choc.

You can also run the chassis like a Small Form Factor thin-ITX desktop, with [desktop-plate](parts/chassis/lower-plates/desktop-plate/) ⬜ in place of a keyboard, and no display. This is portrayed in _[Assembly](#assembly)_.

The chassis allocates space for x6 18650 cells, managed by [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨.

## General manufacturing guidance

Precise manufacturing notes are given in the README for each part, but, the current chassis designs are mostly designed for _sheet metal_ aluminium alloys, ~1.2-1.3mm thickness. Required machine shop techniques include laser cutting, bending and hem bending, welding, inserts ("PEMserts"), powdercoating or anodising.

> [!NOTE]
>
> <details>
> <summary>Suppliers, alterations, metric and imperial (click to expand)</summary>
>
> Below are some manufacturing services that are accessible to individuals (non-business customers).
>
> Mechanical (sheet metal and other techniques):
>
> - [Fractory](https://fractory.com/) - accessible middleman to manufacturers
> - [Xometry](https://www.xometry.com/) - similar to the above, but global reach, more techniques; pricing may differ
> - [Protocase](https://www.protocase.com/) - expensive, but provides good design services and tips for prototyping
>
> PCBs:
>
> - [JLCPCB](https://jlcpcb.com/)
> - [PCBWay](https://www.pcbway.com/)
>
> Cables:
>
> - [LCSC](https://lcsccable.com/) (I haven't used them yet)
>
> Choosing another chassis material for the same technique, e.g. sheet metal stainless steel, may not require that many changes except for material thickness.
>
> Choosing another technique requires a different design tailored for it, e.g. CNC milling, 3D printing, injection moulding.
>
> The inserted standoffs, nuts and threaded studs use M3 metric threads, not UNC. Changing that is a case of specifying different threaded inserts during manufacture; for example for #4-40:
>
> - [DSOS-M3-7](https://www.pemnet.com/products/product-finder/dsos-m3-7/) ➤ [DSOS-440-275](https://www.pemnet.com/products/product-finder/dsos-440-275/)
> - [BSO-M3-6ZI](https://www.pemnet.com/products/product-finder/bso-m3-6zi/) ➤ [SO-440-8ZI](https://www.pemnet.com/products/product-finder/so-440-8zi/) - note this replacement is _through-hole, not blind_; may want to plug up the hole, or use it
> - [SO-M3-3ZI](https://www.pemnet.com/products/product-finder/so-m3-3zi/) ➤ [SO-440-4ZI](https://www.pemnet.com/products/product-finder/so-440-4zi/)
> - [CLS-M3-1](https://www.pemnet.com/products/product-finder/cls-m3-1/) ➤ [CLS-440-1](https://www.pemnet.com/products/product-finder/cls-440-1/)
> - [FH-M3-6ZI](https://www.pemnet.com/products/product-finder/fh-m3-6zi/) ➤ [FH-440-4ZI](https://www.pemnet.com/products/product-finder/fh-440-4zi/)
> </details>

## How do I use this to build a laptop?

> [!IMPORTANT]
> To reiterate: this project is still in prototype. Most notably, the battery (UPS) solution is not available yet - leaving you with these [alternatives](https://github.com/jwgpro/devotion-ups#alternatives) - and nothing is for sale yet, but the chassis parts can still be manufactured and assembled with an alternative for each in-progress component. Part manufacturing for 1-offs will cost more than most people would pay.

This project is aimed at DIY desktop PC builders, so hopefully you are familiar with that. Soldering is a useful skill, but it shouldn't be required for anything, except for the [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨 18650 cells to the BMS, as currently designed. It should mostly be a case of screwing parts together.

### Thin-ITX motherboards

The laptop is designed to integrate _thin_ mini-ITX ("thin-ITX") motherboards; this section describes them in detail, or you can just skip to _[Suggested builds](#suggested-builds)_. Standard mini-ITX boards won't fit.

![Standard vs thin mini-ITX dimensions](docs/thin-itx.png)

> [!NOTE]
>
> <details>
>
> <summary>More about Thin-ITX (click to expand)</summary>
>
> Thin-ITX is the thinnest motherboard standard I have found which still supports powerful, socketed hardware, and crucially, is alive and well-supported by vendors who are relatively quick to release boards for new chipsets. The classic overview can be found [here](https://roddines.blogspot.com/2015/12/thin-mini-itx-motherboard-overview.html).
>
> It was originally [specified by Intel](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/thin-mini-itx-based-pc-system-design-guide-rev-1-2.pdf) around 2011, and targeted at (DIY) AIOs. While that didn't take off, it's still popular, but targeted at industrial applications, which can make boards difficult for private individuals ("consumers") to procure via retail. Still, there are several traits which make thin-ITX suitable for a laptop.
>
> Positives:
>
> - About half the thickness of mini ITX
> - Many boards use socketed desktop CPUs and support PCI-E graphics cards. Other boards of similar size have much weaker hardware
> - Wide-voltage DC power via a jack; can use laptop power bricks rather than ATX power supplies (kind of like an integrated Pico PSU) - see [_Powering the board_](#powering-the-board)
> - Internal 4-pin ATX power connector; can use this to connect an internal battery or UPS. Sometimes a 2-pin connector is used, which is compatible
> - eDP/LVDS output for an internal display, like laptops - see [_Displays_](#displays)
> - Familiar laptop interfaces like SODIMM RAM, M.2 Wi-Fi and storage
> - Familiar desktop interfaces for modding, like headers for USB 2.0/3.0, audio, PCI-E (up to x16), and lots of I/O ports
>
> Negatives:
>
> - Typically weaker VRMs result in a limited max power draw of "65W TDP" (~100W actual), though this sits in a good efficiency region for laptop use anyway
> - Focus on industry can result in odd priorities, like dual ethernet, and primitive stock BIOSes with no overclocking or memory tuning, though this is no worse than most laptop BIOSes
> - Limited space makes it harder to integrate dGPUs. This soft requirement for iGPUs means that AMD doesn't make much of a showing here; AMD boards will even use the dominant Intel heatsink mounting holes to simplify compatibility
> - Boards may vary enough to even violate specifications. There is some degree of "know your motherboard", which usually involves having the right DC jack plug and display cable
>
> A small subset of boards have right-angled PCI-E slots, sometimes called "PIO" boards, with a -P suffix. They may also substitute the internal 4-pin power input for an additional dGPU power output. For example, the [JW H610i-P](https://www.directindustry.com/prod/jwipc-technology-co-ltd/product-4569355-2632957.html), or the [IMB-1244-WV](https://www.asrockind.com/en-gb/IMB-1244-WV), which retains the 4-pin power input, but has a non-standard socket position for some reason. They can be useful, but aren't that appropriate for this project.
>
> There are often board variants with Q chipsets and cheaper H chipsets. For example, the [PH12ARI](https://ipc.mitacmdt.com/en/ph12ari) has both [Q870](https://www.intel.com/content/www/us/en/products/sku/240125/intel-q870-chipset/specifications.html) and [H810](https://www.intel.com/content/www/us/en/products/sku/241150/intel-h810-chipset/specifications.html) variants.
>
> Some unfamiliar headers and jumpers are found on these boards. "ATX/AT mode" should probably be set to ATX mode, so that you need to press a power button as normal to start the system; AT mode means the system starts as soon as you plug in DC power.
>
> </details>

Manufacturers include [ASRock](https://www.asrockind.com/en-gb/mini-itx), [Mitac](https://ipc.mitacmdt.com/en/products/industrial-motherboard/thin-mini-itx), [Jetway](https://jetwayipc.com/list/industrial-and-embedded-motherboards-mini-itx-series-boards/), [Asus](https://www.asus.com/motherboards-components/motherboards/business/filter?Series=Business), [JWIPC](https://www.jwipc.com/product/24.html). Boards will often be referred to as "ITX" or "mini-ITX", omitting the critical "_thin_" part.

Retail sales: [CarTFT](https://cartft.com/)/[miniPC.de](https://www.minipc.de/), [Mouser](https://www.mouser.co.uk/), [AliExpress](https://www.aliexpress.com/), [Taobao](https://www.taobao.com/) (or their resellers).

B2B sales: [MITXPC](https://mitxpc.com/collections/motherboards), [BVM](https://www.bvm.co.uk/), [DirectIndustry](https://www.directindustry.com/), [Assured Systems](https://www.assured-systems.com/)...

### Table of Motherboards

Thin-ITX motherboards have peculiarities which can make them intimidating, so you can find a comparison table for some of them below, with recommended motherboards for _[Suggested builds](#suggested-builds)_ in **bold with an asterisk \***. While you could make anything work, only good candidates for integration into the laptop are listed; not listed are boards which lack internal 4-pin input power (e.g. [JW H610i-P](https://www.directindustry.com/prod/jwipc-technology-co-ltd/product-4569355-2632957.html)), or most boards with non-standard socket positions (e.g. [IMB-1215](https://www.asrockind.com/en-gb/IMB-1215)).

_Table updated 2026-12-20 (20th December 2026)_

| Motherboard                                                                                                        | Chipset                        | Approx. USD | DDR  | Heatsink | LVDS/eDP config | LVDS      | eDP       | DP?    | [PCI-E?](#graphics-cards-dgpus) | [DC jack](#powering-the-board) | [Input voltage](#powering-the-board) | Onboard audio  | Notes                                                                                                                      | Retail links                                                                         |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------ | ----------- | ---- | -------- | --------------- | --------- | --------- | ------ | ------------------------------- | ------------------------------ | ------------------------------------ | -------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [PH12CMI](https://ipc.mitacmdt.com/en/ph12cmi)                                                                     | Intel 10th Gen                 | $270        | DDR4 | LGA1155  | Option          | ACES +I   | ACES      | Yes    | x4                              | 12V: 5.5x2.5mm, 19V: 7.4x5.0mm | 12V _OR_ 19V variants                | ALC888S        | Nonstandard USB headers. Fixed fan RPM                                                                                     |                                                                                      |
| [PH12ADI](https://ipc.mitacmdt.com/en/ph12adi)                                                                     | Intel 14th/13th/12th Gen       | $300        | DDR5 | LGA1700  | Option          | ACES +I   | ACES      | Yes    | x4                              | 12V: 5.5x2.5mm, 19V: 7.4x5.0mm | 12V _OR_ 19V variants                | ALC888S        |                                                                                                                            |                                                                                      |
| [**PH12ARI \***](https://ipc.mitacmdt.com/en/ph12ari)                                                              | Intel Ultra Series 2           | $300        | DDR5 | LGA1700  | Option          | _?_       | _?_       | Yes    | x16                             | 12V: 5.5x2.5mm, 19V: 7.4x5.0mm | 12V _OR_ 19V variants                | ALC888S        | Taller standoff                                                                                                            | [CarTFT](https://cartft.com/catalog/search/?start=1&wm_group_id=0&wm_search=ph12ari) |
| [IMB-1222-WV](https://www.asrockind.com/en-gb/IMB-1222-WV)                                                         | Intel 10th Gen                 | $450        | DDR4 | LGA1155  | Both            | Hirose    | ACES      | Yes    | x16                             | 5.5x2.5mm                      | 12~28V                               | ALC897         | Startup buzzer                                                                                                             |                                                                                      |
| [IMB-1240-WV](https://www.asrockind.com/en-gb/IMB-1240-WV)                                                         | Intel 14th/13th/12th Gen       | $350        | DDR5 | LGA1700  | Both            | Hirose    | ACES      | Yes    | x16                             | 5.5x2.5mm                      | 12~28V                               | ALC897         | Startup buzzer                                                                                                             |                                                                                      |
| [IMB-1249-WV](https://www.asrockind.com/en-gb/IMB-1249-WV)                                                         | Intel Ultra Series 2           | $350        | DDR5 | LGA1700  | Colayout        | Hirose    | Hirose    | Yes    | x16                             | 5.5x2.5mm                      | 12~28V                               | ALC897         |                                                                                                                            |                                                                                      |
| [IMB-1251P-WV](https://www.asrockind.com/en-gb/IMB-1251P-WV)                                                       | Intel Ultra Series 3 (X7 358H) | _?_         | DDR5 | _?_      | Colayout        | Hirose    | Hirose    | No     | No                              | 5.5x2.5mm                      | 12~28V                               | ALC897         | BGA, not socketed                                                                                                          |                                                                                      |
| [MTX-ARS1](https://jetwayipc.com/products/mtx-ars1-q870/)                                                          | Intel Ultra Series 2           | _?_         | DDR5 | LGA1700  | Colayout        | Chufon +I | Chufon +I | Yes    | x16                             | 5.5x2.5mm                      | 12~36V                               | ALC897         |                                                                                                                            |                                                                                      |
| [Pro H410T/CSM](https://www.asus.com/motherboards-components/motherboards/business/pro-h410t-csm/techspec/)        | Intel 10th Gen                 | $100        | DDR4 | LGA1155  | LVDS            | ACES      | _N/A_     | Yes    | No                              | 7.4x5.0mm                      | 12V _AND_ 19V support                | ALC897         |                                                                                                                            |                                                                                      |
| [Pro H610T-CSM](https://www.asus.com/motherboards-components/motherboards/business/pro-h610t-csm/techspec/)        | Intel 14th/13th/12th Gen       | $100        | DDR5 | LGA1700  | LVDS            | ACES      | _N/A_     | Yes    | No                              | 5.5x2.5mm                      | 19V                                  | ALC897         | DDR4 variant: [Pro H610T D4-CSM](https://www.asus.com/motherboards-components/motherboards/csm/pro-h610t-d4-csm/techspec/) | [Amazon](https://www.amazon.co.uk/s?k=Pro+H610T-CSM)                                 |
| [**Pro H810T-CSM \***](https://www.asus.com/motherboards-components/motherboards/business/pro-h810t-csm/techspec/) | Intel Ultra Series 2           | $100        | DDR5 | LGA1700  | LVDS            | ACES      | _N/A_     | Yes    | No                              | 5.5x2.5mm                      | 19V                                  | ALC897         |                                                                                                                            | [Amazon](https://www.amazon.co.uk/s?k=Pro+H810T-CSM)                                 |
| [X300TM-ITX](https://www.asrock.com/mb/AMD/X300TM-ITX/)                                                            | AM4                            | $150        | DDR4 | LGA1155  | LVDS            | DuPont +I | _N/A_     | No     | No                              | 5.5x2.5mm                      | 19V                                  | ALC233 (_bad_) | Internal HDMI doesn’t output in BIOS                                                                                       | [AliExpress](https://www.aliexpress.com/w/wholesale-x300tm%2525252ditx.html)         |
| [**X600TM-ITX \***](https://www.asrock.com/mb/AMD/X600TM-ITX/)                                                     | AM5                            | $200        | DDR5 | LGA1700  | LVDS            | DuPont +I | _N/A_     | Yes    | No                              | 5.5x2.5mm                      | 19V                                  | ALC269         |                                                                                                                            | [AliExpress](https://www.aliexpress.com/w/wholesale-x600tm%2525252ditx.html)         |
| [STHT1](https://en.sixunited.com/ZB_deatail/334.html)                                                              | Strix Halo                     | _?_         | DDR5 | _?_      | _?_             | _?_       | _?_       | Option | No                              | 5.5x2.5mm                      | 19V                                  | _?_            |                                                                                                                            |                                                                                      |

> [!NOTE]
>
> <details>
> <summary>More on the table columns (click to expand)</summary>
>
> - _Heatsink_: The heatsink mounting hole pattern defined for a given CPU socket, and consequently the required mounting bracket; e.g. [cpu-heatsink-bracket-lga1155](parts/cpu-hs/cpu-heatsink-bracket-lga1155) ⬜ (75x75mm), [cpu-heatsink-bracket-lga1700](parts/cpu-hs/cpu-heatsink-bracket-lga1700) ⬜ (78x78mm). Note again that the AMD boards use the dominant Intel heatsink mounting holes to simplify compatibility.
>
> - _LVDS/eDP config_:
>   - Option: There are different SKUs for LVDS or eDP. Probably comes with LVDS by default, unless you place a large order (150+) for eDP.
>   - Both: The board contains both LVDS and eDP headers, separate from each other.
>   - Colayout: The board contains a single header used for LVDS or eDP. A BIOS setting or jumper may switch between them.
>   - LVDS: Only LVDS.
>
> - _LVDS_, _eDP_: The connectors used for LVDS and eDP on the motherboard. See also [_Displays_](#displays). When buying cables, the display connector depends on your chosen display, but should almost always be 40-pin IPEX (I-PEX 20453-040T).
>   - ACES: The standard [thin-ITX specification](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/thin-mini-itx-based-pc-system-design-guide-rev-1-2.pdf) 40-pin connector. Motherboard connector ACES 88341-40 / 50203-040. Mates with ACES 88441-40 cable connector.
>   - DuPont: Common 30-pin DuPont 2.0mm pitch connector.
>   - Chufon: 30-pin Chufon C151900-160, as named in the [MTX-ARS1](https://jetwayipc.com/products/mtx-ars1-q870/) manual. Mating cable connector unknown (to me).
>   - Hirose: 40-pin Hirose DF13EA-40DP-1.25V. Mates with Hirose DF13-40DS-1.25C cable connector.
>   - (+I): Requires a split cable, with a separate connector to an inverter power header, for the panel backlight. In the manual's pinout, you will see the BKLT_PWR (backlight power) pins are not wired as they should be in the thin-ITX spec, only LCD_VCC (panel power). The inverter connector is usually a common JST PH (2.0mm pitch), 6 or 8 pins, but the pinout varies. You can DIY this quite easily as you're not touching signal lanes.
>
> - _DP_: DisplayPort is useful because it means you can use [devotion-dp-edp](https://github.com/jwgpro/devotion-dp-edp) 🟨 as a driver board instead of needing a nonfree HDMI-eDP driver board.
>
> - _Notes_: Board-specific notes are expanded on below.
>
> [PH12CMI](https://ipc.mitacmdt.com/en/ph12cmi): The USB2.0 headers are not the standard 2.54mm pitch, but 2.0mm, which is annoying to work around. I hand-customised a cable for it.
>
> [**PH12ARI \***](https://ipc.mitacmdt.com/en/ph12ari): They put the M.2 2280 SSD slot underneath for some reason, which gives 8.5mm of standoff instead of the specification 6.35mm/0.25in. It seems to still fit inside the chassis, but your SSD better not have a heatsink on it, or it'll squeeze badly. (You could use the chassis floor as a heatsink instead.) Components like the CPU socket, PCI-E slot and internal power connector will be slightly elevated.
>
> IMB boards tend to have a buzzer which sounds during POST (start-up). If that's annoying, you can gently rip it off. The boards also draw a high wattage whilst off, around 5W.
>
> [IMB-1249-WV](https://www.asrockind.com/en-gb/IMB-1249-WV), [IMB-1251P-WV](https://www.asrockind.com/en-gb/IMB-1251P-WV): The thin-ITX standard eDP connector, ACES 50203-040, is not used on this board. Presumably it simplifies their BOM to merge their LVDS and eDP connectors, but it means a different eDP cable is needed.
>
> [IMB-1251P-WV](https://www.asrockind.com/en-gb/IMB-1251P-WV): This board integrates a BGA (soldered) mobile processor, which you cannot replace. The CPU position is non-standard, and the mounting holes are unusual, so it wouldn't work well with [cpu-heatsink](parts/cpu-hs/cpu-heatsink) ⬜, but if it comes with its own suitable heatsink, that may suffice.
>
> [X300TM-ITX](https://www.asrock.com/mb/AMD/X300TM-ITX/): The internal-facing HDMI port doesn't output while in the BIOS, so it's not a very good port to use as a daily driver for an internal display; better as a second screen. The port isn't really accessible with the Devotion chassis geometry anyway though.
>
> [STHT1](https://en.sixunited.com/ZB_deatail/334.html): It mentions x1 LVDS/eDP, but not whether they are different options, or combined in a colayout. Probably doesn't offer both.
>
> </details>

### Heatsinks

To minimise the thickness of the laptop chassis, the project designs for a heatsink with heatpipes, which move heat away from the CPU to exhaust it out the back in a controlled way. This was the approach of the original thin-ITX specification heatsink, the Intel HTS1155LP. See [cpu-heatsink](parts/cpu-hs/cpu-heatsink) ⬜.

> [!NOTE]
>
> <details>
> <summary>Low-profile heatsinks (click to expand)</summary>
>
> Low-profile heatsinks sitting on the CPU are probably harder to make work. There are only 20mm of space between the top of the motherboard and the bottom of a keyboard plate like [kb-plate-dell](parts/chassis/lower-plates/kb-plate-dell/) ⬜. So a 23mm tall heatsink like the [Silverstone NT07-115X](https://www.silverstonetek.com/en/product/info/coolers/NT07-115X/) won't fit straightforwardly. A solid copper unit like [this (Alibaba)](https://www.alibaba.com/product-detail/New-LGA1700-1U-19MM-Height-CPU_1600831263787.html) may fit. In any case, the airflow is not well-controlled, with the keyboard obstructing the intake, and exhaust going everywhere.
>
> With 23mm to the bottom of [desktop-plate](parts/chassis/lower-plates/desktop-plate/) ⬜, the desktop configuration has more flexibility with low-profile heatsinks, and less concern for surface temperature.
>
> </details>

### Powering the board

Back to _[Table of Motherboards](#table-of-motherboards)_

#### DC jack

Affects power adapter compatibility. 5.5x2.5mm is the most common, but 7.4x5.0mm is also used (and sometimes called 7.4x5.1mm). This isn't an issue if you use [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨, which provides a consistent jack, and then plug up and ignore the board's own jack.

#### Input voltage

> [!WARNING]
> Affects power adapter compatibility. Using a 19V adapter on a 12V board will probably destroy it, while a 12V adapter will probably not drive a 19V board properly. This is true regardless of whether the DC jack or internal 4-pin power connector is used; a [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨 would still have to be configured to output the right voltage for the board.
>
> The short version is that **you should probably stick to 19V boards**, or higher, wide-voltage (WV) boards like IMB-xxxx-WV, where possible.

If the board can handle it, running at higher voltage reduces the current required to drive the board. This reduces power losses, but moreover, reduces the strain on the board's DC jack (which can probably only handle around 10A) and any battery/UPS solution. This relates to power budgeting.

> [!NOTE]
>
> <details>
> <summary>Power budgeting (click to expand)</summary>
>
> For desktop PCs, you base your power supply (PSU) wattage around your peak draws, mostly CPU and dGPU. It's a similar story here: the max CPU draw will be somewhere around 65-100W, and if present, the dGPU draw will be up to around 120W. You may want to disable frequency boosting on the CPU, and you may want to throttle a dGPU with [MSI Afterburner](https://www.msi.com/Landing/afterburner) (Windows) or [LACT](https://github.com/ilya-zlobintsev/LACT) (GNU/Linux). With some overhead for everything else, a 240W power adapter should be enough for just about anything (see _[Suggested power adapters](#suggested-power-adapters)_).
>
> However, when a battery/UPS is added to the system, it needs to be treated as another power supply, and most likely the limiting one. See [UPS power budgeting](https://github.com/jwgpro/devotion-ups#power-budgeting).
>
> </details>

#### Suggested power adapters

> [!TIP]
> A good power adapter configuration is 20V 12A (240W). 20V is close enough to 19V, 240W provides about as much as a system could ever pull, and 12A is around the limit of what most DC jacks can handle anyway. If available, GaN means the adapter should be smaller and run cooler.
>
> - 5.5x2.5mm jack examples: [MSI GS66 Stealth charger](https://www.amazon.com/s?k=MSI+GS66+Stealth+charger), [SlimQ 240W GaN](https://slimq.life/products/240w-dc-usb-c-gan-charger)
> - 7.4x5.0mm jack examples: [Dell LA240PM190](https://www.amazon.com/s?k=LA240PM190)
>
> I'd avoid DC jack adapters. They may not fit that well, which could be dangerous.

### Displays

Back to _[Table of Motherboards](#table-of-motherboards)_

_TODO: This section needs some work, talking more about compatible pinouts and DIY cables, differential pairs, twisted pairs, shielding, maximum length..._

The project is primarily designed for 17.3" 40-pin eDP displays, max depth 4mm. LVDS displays have support too, but they're larger, so fitting them is clunkier.

> [!NOTE]
>
> <details>
> <summary>Detail: eDP, driver boards, LVDS, motherboard jumpers (click to expand)</summary>
>
> ACES eDP boards can use [edp-cable-aces](cables/display/edp-cable-aces/) ⬜, in which case the panel brightness can be controlled from within the operating system (Windows or GNU/Linux).
>
> Most retail-available boards do not support eDP natively, so as an individual (non-business user) unable to acquire one that does, but still trying to use an eDP display, you're likely to need an eDP driver board like [devotion-dp-edp](https://github.com/jwgpro/devotion-dp-edp) 🟨 or [alternatives](https://github.com/jwgpro/devotion-dp-edp#alternatives). This is clunky, as you're plugging a display cable (DisplayPort or HDMI) into the side of the laptop - optionally with a right-angle adapter - and then channelling that cable into the chassis, e.g. through an empty PCI-E slot. The eDP driver board also needs its own power, usually 5V and up to 2A (10W). This can work with a USB-C power cable via an internal USB3 header, although the USB3 spec only delivers up to 0.9A (4.5W) per port, so you may need to use both ports exposed by the header, or reduce the panel brightness, which linearly scales the power draw between 3-10W. Without DDC/CI on the driver board, the panel brightness cannot be controlled remotely. As this setup exposes a video input to the display, it can be handy to use it as a second screen.
>
> The most appropriate LVDS display I know, [N173HGE L21](https://www.panelook.com/N173HGE-L21_Innolux_17.3_LCM_overview_12344.html), has a bad colour depth (262K) which causes ugly banding. The maximum resolution and refresh rate of LVDS is naturally worse than eDP, capping around 1080p@60Hz. One advantage of LVDS over eDP, though, is that it probably is easier to build a DIY cable, and the tolerances on differential pair length matching are probably not as tight as the 0.1mm they are for eDP, due to the much lower bandwidth.
>
> When using either native LVDS or eDP, you'll want to double-check that the motherboard jumpers for panel power and backlight power are set to the right voltages for your display, though they may be already (3V and 5V respectively are common safe defaults). You'll also have to ensure LVDS/eDP output is enabled in the BIOS, with the right resolution for your display, so you may have to bootstrap your system at first by connecting it to an external monitor.
>
> </details>

> [!WARNING]
>
> By reference to _[Table of Motherboards](#table-of-motherboards)_, LVDS and eDP connectors vary. ACES LVDS boards tend to share compatible pinouts. ACES eDP boards tend to share compatible pinouts. But ACES LVDS and ACES eDP are not compatible with each other; they are entirely different protocols. Using an LVDS-wired cable in eDP-wired equipment will destroy them. Though some (generally LVDS) cables can be found at retail, with some examples given under _[Build parts list](#build-parts-list)_, they'll have no guarantee of correct wiring, so you should verify it (e.g. with a continuity meter). A connector that fits may still be wired wrong for your equipment.
>
> Displays may also have different pinouts. Most eDP driver boards and cables are made with an assumption of LCD pinout. OLED pinout is different. [Panelook](https://www.panelook.com) is a good reference.

#### Suggested eDP displays

All 40-pin IPEX connector (I-PEX 20453-040T cable) with the same eDP LCD pinout.

> [!TIP]
>
> | Display                                                                                | Panel voltage | Backlight voltage |
> | -------------------------------------------------------------------------------------- | ------------- | ----------------- |
> | [NV173FHM-N44](https://www.panelook.com/NV173FHM-N44_BOE_17.3_LCM_overview_36366.html) | 3.6           | 5-21              |

#### Suggested LVDS displays

All 40-pin IPEX connector (I-PEX 20453-040T cable) with the same LVDS LCD pinout.

> [!TIP]
>
> | Display                                                                                  | Panel voltage | Backlight voltage |
> | ---------------------------------------------------------------------------------------- | ------------- | ----------------- |
> | [N173HGE L21](https://www.panelook.com/N173HGE-L21_Innolux_17.3_LCM_overview_12344.html) | 3.3           | 7.5-21            |

### Hinges

The 360-degree hinges integrated here are fairly generic and available from several sources, e.g. [Alibaba](https://www.alibaba.com/product-detail/Stainless-Steel-360-Degree-Damping-Rotation_1600531579257.html) example (AliExpress listings come and go too). Many sources do not specify the torque on each hinge, which should be 0.15 Nm.

**Be aware** that pairs of hinges have left/right-handedness (they are non-superposable); you can't use a left-handed hinge where a right-handed hinge is expected.

> [!NOTE]
>
> <details>
> <summary>Hinge specifications and detail (click to expand)</summary>
>
> ![Dimensioned drawing of the hinges](docs/hinges.jpg)
>
> The hinges can be mounted for a "thin" height (_Keyboard Option 1, OEM_) and a "thick" height (_Keyboard Option 2, Mechanical Choc_). Here you can see the two configurations superimposed on each other to give an idea of the difference.
>
> ![Hinge configurations](docs/hinges-configs.png)
>
> I originally designed for the [Southco E6-10-301-20](https://southco.com/en_gb_int/e6-10-301-20) screw-adjustable torque hinge. It's a simple and venerable design that has been widely copied, copies are available for cheap from several sources, and you don't need left/right-handed versions. However, they are larger, the rotation is rougher and scratchier, and there is less freedom of rotation. The chassis could probably accept them again anyway if you removed the hinge studs.
>
> </details>

### Graphics cards (dGPUs)

Back to _[Table of Motherboards](#table-of-motherboards)_

dGPU support for this project focuses on the PCI-E slot of the motherboard, if present. I'll disregard eGPU options, like M.2 NVMe to PCI-E adapters, or a Thunderbolt header.

> [!NOTE]
>
> <details>
> <summary>x4 and x16 PCI-E slots (click to expand)</summary>
>
> The difference between a x4 and x16 PCI-E slot is significant, less because of the performance impact, and more because a x4 slot can only provide 25W, while a x16 slot can provide 75W. For reference, an RX 6400 draws ~50W, meaning it can and must be powered entirely from a x16 slot. An RTX 4060 LP draws ~115W, so it requires an additional PCI-E power cable as well as the slot. x4 slots may benefit from a powered riser card, like [this](https://smallformfactor.net/forum/threads/thin-mini-itx-powered-pcie-riser-4x-to-16x.5852/), which provides the same power as a x16 slot. But this project does not expose such a powered riser yet. Better stick with x16 if possible.
>
> </details>

The double-slot [RTX 5060](https://www.youtube.com/watch?v=Z0jjxWRcp_0) LP is the strongest dGPU you can get here. Other options are listed [here](https://microsounds.github.io/notes/low-profile-gpus-for-sff-pcs.htm) by [microsounds](https://github.com/microsounds).

> [!WARNING]
> The strongest cards, like the RTX 5060 LP / 4060 LP, need an additional 6/8-pin PCI-E power cable, powered via e.g. [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨.

Double-slot cards poke out of the bottom of the chassis, by removing [lower-dgpu-vent-cover](parts/chassis/lower/lower-dgpu-vent-cover/) ⬜, so the chassis rear needs to be elevated with keyboard "tenting" feet or similar (examples are given in _[Build parts list](#build-parts-list)_). Since the chassis only has space for a single-slot bracket, you also need such a modified bracket, like [dgpu-io-bracket-rtx4060lp](parts/misc/dgpu-io-bracket-rtx4060lp/) ⬜, or by cutting your own.

Single-slot cards fit snugly inside the case. You can get single-slot heatsink mods for double-slot cards from [n3rdware](https://n3rdware.com/). The strongest actual single-slot card is an [RTX 3050 6GB](https://www.youtube.com/watch?v=eRVYK9LtHLc) LP, or RX 6400 LP, which are both a major step down in performance. There are [other single-slot options](https://n3rdware.com/best-low-profile-single-slot-graphics-cards-2026) too.

### Suggested builds

Back to _[Table of Motherboards](#table-of-motherboards)_

These should all be easy enough to buy retail.

> [!TIP]
>
> #### [**PH12ARI**](https://ipc.mitacmdt.com/en/ph12ari) (19V) + Intel Ultra 225/235/245/265/285 + NVIDIA RTX 5060 LP
>
> - High-power dGPU - see _[Graphics cards (dGPUs)](#graphics-cards-dgpus)_
> - Native eDP unlikely
>
> #### [**X600TM-ITX**](https://www.asrock.com/mb/AMD/X600TM-ITX/index.asp) + AMD 8700G - [CPU support list](https://www.asrock.com/mb/AMD/X600TM-ITX/index.asp#CPU)
>
> - Cheap, low-power gaming
> - No PCI-E
> - [8700G](https://www.youtube.com/watch?v=MFzegmwHxPM) has a good iGPU, but is outdone in processing by later Intel CPUs
> - Bad onboard audio; suggest USB or Bluetooth audio
> - No native eDP
>
> #### [**Pro H810T-CSM**](https://www.asus.com/motherboards-components/motherboards/business/pro-h810t-csm/) + Intel Ultra 225/235/245/265/285 - [CPU support list](https://www.asus.com/motherboards-components/motherboards/business/pro-h810t-csm/helpdesk_qvl_cpu?model2Name=Pro-H810T-CSM)
>
> - Cheap, low-power
> - No PCI-E
> - No native eDP

The Strix Halo-based [STHT1](https://en.sixunited.com/ZB_deatail/334.html) would be a good solution if it ever becomes available.

### Build parts list

As mentioned in _[Project structure and status](#project-structure-and-status)_, the project basically exposes a case, heatsink, battery (UPS), keyboard PCBs and plates, and other miscellanea. Referring to the _[components overview image at the top](#devotion-thin-itx-laptop)_ (which doesn't show everything), you will have to buy - or manufacture and assemble - the relevant Devotion project parts, or their alternatives, and bring your own external parts, depending on your build.

Dependent parts are nested, as are options. Some parts have both [free](https://www.gnu.org/philosophy/free-hardware-designs.en.html) Devotion options and nonfree/proprietary alternatives.

- Devotion project lower chassis
  - [lower-chassis](parts/chassis/lower/lower-chassis/) ⬜
  - [lower-dgpu-vent-cover](parts/chassis/lower/lower-dgpu-vent-cover/) ⬜
  - [lower-filler](parts/chassis/lower/lower-filler/) 🟨

- Thin-ITX motherboard (see _[suggestions](#suggested-builds)_)

- Motherboard-compatible parts:
  - CPU **with iGPU**
  - **Low-Profile (LP)** dGPU, for motherboards with PCI-E slots
    - PCI-E riser: [devotion-pcie-riser](https://github.com/jwgpro/devotion-pcie-riser) 🟨 or [alternatives](https://github.com/jwgpro/devotion-pcie-riser#alternatives)
  - **SODIMM RAM**, as usually seen in laptops; _not_ desktop DIMMs
  - M.2 2280 SSD, e.g. Crucial P310 (anything normal is fine)
  - **M.2 2230 Wi-Fi card**, e.g. AX210
    - MHF4 antennas. To RP-SMA is possible by drilling the I/O shield, as seen in the photo at the top.

- CPU heatsink
  - [cpu-heatsink](parts/cpu-hs/cpu-heatsink) ⬜ or [alternatives](parts/cpu-hs/cpu-heatsink/README.md#alternatives)
    - [cpu-heatsink-bracket-lga1700](parts/cpu-hs/cpu-heatsink-bracket-lga1700/) ⬜ or [cpu-heatsink-bracket-lga1155](parts/cpu-hs/cpu-heatsink-bracket-lga1155/) ⬜, depending on motherboard. [cpu-heatsink-bracket-lga1155-1700](parts/cpu-hs/cpu-heatsink-bracket-lga1155-1700/) ⬜ may fit either.
    - Blower fan (80x80x19mm), e.g. [KDB0712HB](https://www.aliexpress.com/w/wholesale-KDB0712HB.html)

- CPU heatsink backplate
  - **Option 1**: Noctua-style backplate with threaded studs, e.g. [NM-i17xx-MP83](https://www.noctua.at/en/products/nm-i17xx-mp83)
  - **Option 2**: Generic backplate with M3 threads, e.g. [LGA1700 (AliExpress)](https://www.aliexpress.com/w/wholesale-lga1700-backplate.html)

- Display
  - **Option 1**: eDP, 40-pin, 17.3", LCD pinout, max depth 4mm (see _[suggestions](#suggested-edp-displays)_)
    - Devotion project display chassis (eDP)
      - [display-chassis-edp](parts/chassis/display/edp/display-chassis-edp/) ⬜
      - [display-cover-edp](parts/chassis/display/edp/display-cover-edp/) ⬜
      - [display-filler-edp](parts/chassis/display/edp/display-filler-edp/) 🟨
    - Display connection
      - **Option 1**: [edp-cable-aces](cables/display/edp-cable-aces/) ⬜ for motherboards with ACES eDP
      - **Option 2**: [devotion-dp-edp](https://github.com/jwgpro/devotion-dp-edp) 🟨 or [alternatives](https://github.com/jwgpro/devotion-dp-edp#alternatives) for motherboards without eDP
        - IPEX-IPEX eDP cable
        - DisplayPort cable, optionally with right-angle adapter
        - USB-C power cable, 5V **2A** (10W); can work over USB3 header
  - **Option 2**: LVDS, 40-pin, 17.3", LCD pinout, depth ~6mm (see _[suggestions](#suggested-lvds-displays)_)
    - Devotion project display chassis (LVDS)
      - [display-chassis-lvds](parts/chassis/display/lvds/display-chassis-lvds/) 🟨
      - [display-cover-lvds](parts/chassis/display/lvds/display-cover-lvds/) 🟨
      - [display-filler-lvds](parts/chassis/display/lvds/display-filler-lvds/) 🟨
    - Display connection
      - Example cable, ACES: [LVDS (AliExpress)](https://www.aliexpress.com/item/4000311452724.html), [Bespoke (Alibaba)](https://www.alibaba.com/product-detail/40-Pin-88441-LVDS-Connector-Cable_1601997711294.html)
      - Example cable, DuPont: [LVDS (Amazon)](https://www.amazon.co.uk/40-pin-2-channel-panels-connection-transfer/dp/B0HPXQFBRD), [Bespoke (Alibaba)](https://www.alibaba.com/product-detail/15-6-Inch-LCD-Monitor-40_62244053309.html)
      - Example cable, Hirose: [Bespoke (Alibaba)](https://www.alibaba.com/product-detail/Custom-LVDS-Cable-Assembly-EDP-LCD_1601881448352.html)

- Keyboard
  - **Option 1**: OEM laptop keyboard
    - The keyboard itself, e.g. for ThinkPad T420, Dell Precision 7510
    - [devotion-kb-controllers](https://github.com/jwgpro/devotion-kb-controllers) 🟨 or [alternatives](https://github.com/jwgpro/devotion-kb-controllers#alternatives)
    - Keyboard plate, e.g. [kb-plate-dell](parts/chassis/lower-plates/kb-plate-dell/) ⬜
    - USB-C to USB-A cable
  - **Option 2**: Mechanical Choc V1/V2 switches and keycaps
    - [devotion-kb-choc](https://github.com/jwgpro/devotion-kb-choc) 🟨, or bring your own Choc keyboard with an adapter plate
    - [kb-plate-choc](parts/chassis/lower-plates/kb-plate-choc/) 🟨
    - [kb-interface-choc](parts/chassis/lower-plates/kb-interface-choc) 🟨
    - [Procyon](https://github.com/george-norton/procyon) 57x80 [with mounting holes (release)](https://github.com/jwgpro/procyon/releases/tag/proto4-1)
      - Surface: [BROTECT AirGlass Matte](https://www.protectionfilms24.com/massanfertigungen.html?category2=62&category0=2&category1=12), 57.2mm x 80.0mm, radius 2.0mm
      - Adhesive: 3M 93420 ([DigiKey](https://www.digikey.co.uk/en/products/detail/3m-tc/93420-8-5-11-X5/20415300)), on a cutting machine
    - USB-C to USB-A cable

- Power adapter (see _[suggestions](#suggested-power-adapters)_)

- Optional: Battery (UPS)
  - [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨 or [alternatives](https://github.com/jwgpro/devotion-ups#alternatives)
    - DC jack cap, to plug up the motherboard's own jack
    - ATX 4-pin power cable
    - Optional: PCI-E 8-pin cable
    - USB-C to USB-A cable
    - x6 18650 cells, with tabs for soldering, minimum 15A CDR for 200W

- Side USB
  - x2 [devotion-usb-a](https://github.com/jwgpro/devotion-usb-a) 🟨 or [alternatives](https://github.com/jwgpro/devotion-usb-a#alternatives); one exterior, and one interior for connecting the keyboard and UPS

- Power button, panel-mount, 16mm cutout, <2mm above sheet, <14mm below sheet
  - [Alibaba](https://www.alibaba.com/product-detail/LANBOO-Metal-Momentary-Push-Button-Switch_62028600774.html) example (AliExpress listings come and go too). Needs separate wires, below, soldered or twisted around contacts.
    - Bare wires to 2.54mm 2-pin DuPont cable, or modified front panel header cable, 20-35cm depending on position of motherboard front panel header

- Optional: 3V LED, panel-mount, 6mm cutout, <2mm above sheet, <22mm below sheet (for whatever; drive activity, UPS status...)
  - [Alibaba](https://www.alibaba.com/product-detail/6mm-Metal-Panel-Mount-Indicator-Light_1601934951305.html) example (AliExpress listings come and go too). Needs separate wires, below, soldered or twisted around contacts.
    - Bare wires to 2.54mm 2-pin DuPont cable, or modified front panel header cable, 20-35cm depending on position of LED header

- Optional: PWM fan controller, e.g. [Noctua NA-FC1](https://www.noctua.at/en/products/na-fc1) (see also _[Usage notes](#usage-notes)_)

- Optional: Lid magnets (I haven't got a good implementation of this yet)

- x4 Feet
  - **Option 1**: Keyboard tenting feet; required when using double-slot dGPUs
    - [Example 1 (Amazon)](https://www.amazon.co.uk/dp/B0H1HWKD6S)
    - [Example 2 (Alibaba)](https://www.alibaba.com/product-detail/2PCS-Portable-Keyboard-Riser-Self-Adhesive_10000042875894.html)
    - [Example 3 (Keebd)](https://keebd.com/en-gb/products/tenting-feet). I found these bent under strain at a specific weak point.
  - **Option 2**: 3M bumpon-style feet or whatever, e.g. [[RS]](https://uk.rs-online.com/web/p/anti-slip-pads/0236486). Still haven't found any that stay on forever.

- x4 (two pairs) Hinges (see _[Hinges](#hinges)_). You can use x2 (one pair), it's just less stable.

- Fasteners, assuming Devotion parts and not alternatives
  - M3 countersunk machine screws, 6mm including head, hex suggested
    - x7: `display-cover-edp` to `display-chassis-edp`
    - x4: Keyboard/upper plate (any) to `lower-chassis`
  - M3 pan machine screws, 5mm excluding head, hex suggested
    - x4: Motherboard to `lower-chassis`
    - x1: dGPU to `lower-chassis`
    - x4: [devotion-usb-a](https://github.com/jwgpro/devotion-usb-a) 🟨 to `lower-chassis`
    - x8: [devotion-ups](https://github.com/jwgpro/devotion-ups) 🟨 to `lower-chassis`
  - If _CPU heatsink backplate Option 2_: M3 pan machine screws, 10mm excluding head, hex suggested
    - x4: `cpu-heatsink-bracket-lga1700`/`1155` to heatsink backplate, through motherboard
  - M2.5 socket cap screws, 6mm excluding head. Has the same hex head as M3 countersunk/pan
    - x2: `cpu-heatsink-bracket-lga1700` to `cpu-heatsink`
  - M3 standoffs, 16mm
    - x4: For stacking [devotion-usb-a](https://github.com/jwgpro/devotion-usb-a) 🟨
  - M3 half nuts (and/or lock nuts, for strength)
    - x4: `lower-dgpu-vent-cover`
    - x16: For x4 hinges
    - x4: For _CPU heatsink backplate Option 1_ if the provided nuts are too tall
  - Fasteners for the keyboard itself (see e.g. [kb-plate-dell](parts/chassis/lower-plates/kb-plate-dell/) ⬜)

- Hex key (Allen wrench), 2mm, for the above screws, if hex head. You can keep it in [display-filler-edp](parts/chassis/display/edp/display-filler-edp/) 🟨 for example

- Nut spinner, 5.5mm, for the above M3 nuts

- Duct tape for affixing the blower fan

- Blu tack-style putty for mounting the display, lid magnets, and maybe other things

- Optional: Cable ties, 3.5mm width (to fit through the [TDS-40-4](https://www.pemnet.com/products/product-finder/tds-40-4/) inserts)

### Assembly

_TODO: There will be fun drawings here_

### Usage notes

Usage considerations differ across Windows and GNU/Linux.

Displays connected via native eDP or LVDS can be brightness-controlled with the normal OS controls. They can be turned off and on using [xrandr](https://wiki.archlinux.org/title/Xrandr) on Linux, and you may want to bind keyboard shortcuts for this.

CPU fan control depends on the motherboard. The PH12CMI doesn't support any dynamic fan RPM, and IMB boards do, but don't do it very smoothly. Using a PWM fan controller like [Noctua NA-FC1](https://www.noctua.at/en/products/na-fc1) is one option for manual RPM control, or you can use fan control software like [`fancontrol`/`coolercontrol`](https://wiki.archlinux.org/title/Fan_speed_control) on Linux.

## Should I?

No

## Alternatives

### [Framework Laptop 16](https://frame.work/laptop16)

Much like a "normal" thin-and-light laptop, but more modular, including a replaceable motherboard and graphics module. As a Framework invention (rather than a standard), these motherboards are dependent on Framework for upgrades. Unlike thin-ITX motherboards, they have soldered instead of socketed CPUs, which restrict upgrade flexibility. Like any (x86) thin-and-light design, thermals and noise may also be compromised.

### [MNT Reform](https://shop.mntre.com/products/mnt-reform)

In many ways similar to this project, with its thick and customisable design, mechanical Choc keyboard and replaceable 18650 cells. It has a greater focus on an entirely free/libre and open-source stack, hence the motherboard and processor modules are MNT’s own invention (not a standard), which similarly may imply dependence on MNT for upgrades. Despite the relatively high cost, their system is designed around low-power computing, which is great for battery life, but not competitive in performance with the mid-range desktop parts integrated in this "Conform" project.

### [anyon_e](https://github.com/byrantech/laptop)

Similar hardware to an MNT Reform (RK3588), but more tightly integrated; it's a smaller thin-and-light design, but uses specialised or custom parts instead of integrating more standard ones, e.g. for the battery and keyboard. You can't buy one yet, and it may be difficult to make one yourself. The project [video](https://www.youtube.com/watch?v=fks3PBodyiE) and [blog](https://www.byran.ee/posts/creation) definitely give you an idea of the monumental effort that may be involved in creating something like this.

### ThinkPads, Clevo laptops...

Proprietary laptops which are in some ways repairable, upgradeable, or otherwise hackable. Used machines, and their parts, may be plentiful and cheap. The most-loved models, like the T420, tend to be older, and their performance running "modern" software is likely to be lacking, after considering all your options for hacking them.

### DIY

It’s possible for a user without electronics knowledge to create a similar system around retail-available thin-ITX or mini-ITX motherboards, as a one-off for personal use. For battery power, an advanced user can [hack together a battery pack](https://github.com/jwgpro/devotion-ups#diy), or a casual user can use a solution called [OpenUPS2](https://github.com/jwgpro/devotion-ups#openups2); it is lower power (120W), proprietary (despite the name), and not sufficiently optimised for casual laptop use. Assembling a [DIY heatpipe heatsink](parts/cpu-hs/cpu-heatsink/README.md#diy) is doable by modifying off-the-shelf parts. Integrating an eDP display can be done with [proprietary eDP driver boards](https://github.com/jwgpro/devotion-dp-edp#alternatives), some better than others. Keyboard options include [DIY USB laptop keyboard controllers](https://github.com/jwgpro/devotion-kb-controllers#diy). Chassis manufacturing has a few options at 1-off scale, including 3D printing and handworked aluminium, and for a one-off, it can be optimised around the geometry of a specific motherboard (which can itself be mutilated), like e.g. [the Socket Science laptop](https://www.youtube.com/watch?v=Wgudm1ZVIOs). Or you could offload a lot of the heavy lifting by building around a Framework motherboard, like [DIY Perks' triple-screen laptop](https://www.youtube.com/watch?v=aUKpY0o5tMo).

See also _[Project goals](#project-goals)_.

## Special thanks to

- [Rod Dines](https://www.blogger.com/profile/01189989933124387430) - for the [Thin Mini-ITX Motherboard Overview](https://roddines.blogspot.com/2015/12/thin-mini-itx-motherboard-overview.html), which I consulted often
- [Frank Adams](https://www.instructables.com/member/Frank_Adams) - for the DIY [USB laptop keyboard controller](https://www.instructables.com/How-to-Make-a-USB-Laptop-Keyboard-Controller/) guides, which I made heavy use of
- [Sorin - DIY Electrical Nerd](https://www.youtube.com/channel/UCqLL06sAeFyE9Py28m7o21Q) - for the DIY UPS designs and [XH-M604 review](https://www.youtube.com/watch?v=1kth4iqaHP4)
- [Electronics Repair School](https://www.youtube.com/@electronicsrepairschool) - for the laptop repair videos, which helped me understand typical power circuits during my _DIY Battery - MOSFET Circuit_ arc
- [DIY Perks](https://www.youtube.com/@DIYPerks) - for several videos that gave me high-level overviews and DIY techniques, including [the power station](https://www.youtube.com/watch?v=adY-S8AH_Jc)
- [Battery University](https://www.batteryuniversity.com/articles) - for several articles on smart batteries, chemistry, charging...
- [Gamers Nexus](https://gamersnexus.net/) - for the benchmarks, especially the power consumption ones
- [Linus Tech Tips](https://www.youtube.com/user/LinusTechTips) - for showing me how [a dGPU can pass video through the motherboard's outputs](https://www.youtube.com/watch?v=TY4s35uULg4&t=257s)
- [George Norton](https://github.com/george-norton) - for the [Procyon touchpad](https://github.com/george-norton/procyon) integrated in this project

<details>
<summary>You're not allowed to open this until you've read this page (click to expand)</summary>
...and YOU!
</details>

## Licence

CERN-OHL-S-2.0
