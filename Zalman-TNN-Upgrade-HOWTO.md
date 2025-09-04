### History and Motivation

Zalman released the fanless full tower case TNN-500A in 2003 and updated with TNN-500AF on [24 JUL 2004 according to FanlessTech](https://www.fanlesstech.com/2024/07/zalman-tnn-500af-anniversary.html). There was also a micro tower model TNN-300. Short for 'Totally No Noise', the TNNs were once considered the best fanless PC's. At least a couple thousand of them were manufactured, however now most likely no more than a thousand are still in use. TNNs have some design issues that prevented them to be easily upgraded to the latest motherboards and processors. Most of the TNNs on the used markets were not upgraded beyond ivy bridge, this is probably the main reason why they gradually disappeared from used markets with dwindling supply as the TNNs get recycled for scrap aluminum and copper.

![Zalman's celebrated TNN-500AF full tower case](https://www.quietpc.com/images/products/tnn500afopenline.jpg)

(TNN-500AF photo courtesy of [quietpc](https://www.quietpc.com/tnn500af))

To some degree, the appreciation of Zalman's TNN was also partly the reason that the idea of Primea came about in 2023.

### Extending the Legacy

To give kudos to Zalman TNN, Project Primea plans to design and manufacture parts to overcome the major hurdles of TNN upgrades and facilitate the refresh of TNNs to the latest of PC technologies. This should allow more TNNs stay in active use and extend their useful life. For more information, visit [Primecoin Discord](https://discord.gg/TnsbjyHnBs) for latest discussions.

### Zalman CPU Blocks

There were several sets of slightly different CPU blocks designed by Zalman. Each set consists of a lower block and an upper block. Lower block is made of gold plated copper, upper block blue anodized aluminum.

![58x58(?) hole pattern CPU blocks displayed in Computex 2004](https://web.archive.org/web/20240905232352im_/https://images.anandtech.com/reviews/cases/computex2004/tnn500af_small.jpg)

(CPU block photo courtesy of [AnandTech, 26 JUN 2004](https://web.archive.org/web/20240908094554/https://www.anandtech.com/show/1360/6))

There were at least three different sets, with different mounting hole patterns. We can differentiate them by their hole pattern dimensions (measured in millimeter w.r.t the centers of the holes), as 57x57, 58x58, 58x35. The one in the picture was likely the 58x58 version, on display at Computex Taipei on [26 JUN 2004](https://web.archive.org/web/20240908094554/https://www.anandtech.com/show/1360/6).

### Zalman TNN Upgrade HOWTO - CPU and Motherboard

![H2.3 CPU block for Intel LGA 1700](https://raw.githubusercontent.com/primecoin/primea/main/tnn/primea-h2.3-12.05.png)

(Primea H2.3 CPU block for Intel LGA 1700, Alder Lake and Raptor Lake)

Primea's initial debut of TNN upgrade support is the H2.3 CPU block for Intel socket V aka LGA 1700. Primea's CPU block is designed to be compatible with the upper CPU block of the 2 of the 3 sets of Zalman CPU blocks (57x57 and 58x35). The Z-height is raised to improve clearance thus compatibility with latest motherboards. At the new Z-height the heatpipes can easily clear RAM and most VRM heatsinks. Primea TNN CPU block can also be used with other fanless cases using 6mm round heatpipes like the TNNs.

![H2.3 in TNN-500AF](https://raw.githubusercontent.com/primecoin/primea/main/tnn/cwwk-Q670-4L.png)

(Primea H2.3 CPU block installed inside TNN-500AF with original Zalman upper block)

### Zalman TNN Upgrade HOWTO - Power Supply

TNNs have an unfortunate design decision to use proprietary form factor power supplies, designed by Zalman for TNN only. The original power supplies of TNN-500A and TNN-500AF had some quality issues that a majority of them failed through the years, with no direct replacement that can fit in the same proprietary form factor.

Power supply upgrade options for TNN:

* Standard ATX power supply, mounted in the location of 5.25" bays at the top of TNN-500A and TNN-500AF. As 5.25" bay is less and less used in recent years, this is no longer a significant compromise for many users.
* External AC adapter, thin Mini-ITX motherboard.
* External AC adapter with internal pico-PSU style power supply (maybe outdated with current CPUs which turbo to over 100 watts).
* Proprietary form factor power supplies smaller than ATX.

References:
* [silentpcreview forum topic 54002](https://silentpcreview.com/forums/viewtopic.php?f=14&t=54002)

![Fanless ATX power supply with front door open](https://raw.githubusercontent.com/primecoin/primea/main/tnn/seasonic-fanless.front.png)

(Fanless ATX power supply mounted inside TNN-500AF taking 5.25" bays, with front door open)

![Fanless ATX power supply with left side panel open](https://raw.githubusercontent.com/primecoin/primea/main/tnn/seasonic-fanless.back.png)

(Fanless ATX power supply braced and mounted inside TNN-500AF connected to the power switch, with left side panel open)