# Shopping List and Assembly Guide

Use this list to gather the parts for a Van Der Play Tracker. If you prefer a fully assembled unit, [contact Van Der Play](mailto:vanderplay0@gmail.com) to ask about ordering one.

## Required parts

| Item | What to choose |
| --- | --- |
| 2.8-inch ESP32-S3 board | Get the **LCDWIKI ES3C28P** capacitive-touch model. [AliExpress listing](https://pt.aliexpress.com/item/1005012382639412.html) |
| 3.7 V, 2,000 mAh lithium-polymer battery | The reference battery measures **54 mm long, 29 mm wide, and 9 mm thick**. To fit the case, choose a battery no larger in any dimension. Check the battery connector and polarity against the board specification before connecting it. [Mercado Livre listing](https://www.mercadolivre.com.br/bateria-p-drone-37v-2000mah-multilaser-syma-avioes-25c/p/MLB2083049859?pdp_filters=item_id:MLB5469535144) · [LCDWIKI board specification](https://www.lcdwiki.com/res/ES3C28P/ES3C28P_ES2N28P_Specification_V1.0.pdf#page=9) |
| microSD card | The build uses a **4 GB** card, which is more than enough for Tracker artwork. Choose **FAT32** and keep to **64 GB or less** for this build. A 4–32 GB microSDHC card is the simplest choice. If you use a 64 GB SDXC card, format it as FAT32 and verify that the Tracker reads it. [AliExpress listing](https://pt.aliexpress.com/item/1005012633181182.html) · [SD Association capacity guide](https://www.sdcard.org/developers/sd-standard-overview/capacity-sd-sdhc-sdxc-sduc/) |
| M3 × 18 mm screws | **4 screws** for the case. [AliExpress listing](https://pt.aliexpress.com/item/1005013661513989.html?spm=a2g0o.order_list.order_list_main.22.79b21802PCkCzM&gatewayAdapt=glo2bra) |
| 3D-printed case | [Van Der Play Tracker Case on MakerWorld](https://makerworld.com/pt/models/3722659-van-der-play-tracker-case#profileId-4279986) |
| Two-pin female battery connector | If you skip the **Two-pin JST 1.25 mm female to MX 2.00 mm male adapter harness**, buy this connector and solder it to the battery leads. Verify polarity before connecting the battery to the board. [AliExpress listing](https://pt.aliexpress.com/item/1005009732449641.html?spm=a2g0o.order_list.order_list_main.5.36e71802rNX4zN&gatewayAdapt=glo2bra) |

## Tools

You can skip these tools if you use the optional battery adapter harness with matching connectors and polarity.

- Soldering iron
- Solder
- Electrical insulating tape

## Optional parts

- **Fish paper** for battery insulation. [AliExpress listing](https://pt.aliexpress.com/item/1005012097918714.html)
- **Self-adhesive battery mounting tape** to secure the battery in the enclosure. [AliExpress listing](https://pt.aliexpress.com/item/1005011568473425.html)
- **Two-pin JST 1.25 mm female to MX 2.00 mm male adapter harness** for a solder-free connection. Verify polarity and connector fit before use.

## Assembly

- **Tracker assembly walkthrough** — [Van Der Play on YouTube](https://www.youtube.com/@VanDerPlay0).

Once the board is ready, follow the [Companion firmware installation guide](companion-manual.md#install-firmware-on-a-new-board).
