# openpilot/etc. on Toyota/Lexus/Subaru with TSK/ECU SECURITY KEY/SecOC

> [!TIP]
> **This doc is long. Ask your 🤖 AI if your car is supported, or about any other issues or questions:**
>
> * [ChatGPT](https://chatgpt.com/?q=Read%20https%3A%2F%2Fgithub.com%2Foptskug%2Fdocs%20and%20ask%20me%20for%20my%20car%27s%20year%2C%20model%2C%20trim%2C%20and%20country.%20Then%20tell%20me%20if%20it%27s%20supported%2C%20and%20help%20with%20any%20other%20issues%20or%20questions%20I%20have.)
> * [Claude](https://claude.ai/new?q=Read%20https%3A%2F%2Fgithub.com%2Foptskug%2Fdocs%20and%20ask%20me%20for%20my%20car%27s%20year%2C%20model%2C%20trim%2C%20and%20country.%20Then%20tell%20me%20if%20it%27s%20supported%2C%20and%20help%20with%20any%20other%20issues%20or%20questions%20I%20have.)
>
> Using another AI? Copy and paste this:
>
> ```text
> Read https://github.com/optskug/docs and ask me for my car's year, model, trim, and country. Then tell me if it's supported, and help with any other issues or questions I have.
> ```
>
> * Use the strongest AI model you have. Weaker ones can miss details.
> * AI makes mistakes. Check the [Cars](#cars) list yourself before you buy or flash anything.
> * Still unsure? Share your AI chat link in #toyota-security on the [comma Discord](https://discord.comma.ai).

![](https://user-images.githubusercontent.com/5363/91650158-ed5f5880-ea30-11ea-9b07-6e3dca7f8f83.gif)[^1]

[*Toyota's Sword in Rock situation*](https://store.steampowered.com/app/1865370/The_one_who_pulls_out_the_sword_will_be_crowned_king/) (that has been pulled out [quite a bit by Willem and Greg](https://icanhack.nl/blog/secoc-key-extraction/)!)

The [comma.ai Discord](https://discord.comma.ai) isn't really a good place to store _answers_ or guidance to questions about the situation with Toyota's TSK/ECU Security Key/SecOC and openpilot.
Discord's search is terrible, and the content inside of it iffily accessible to search engines.
This is an attempt to document some of the discussion and information about the situation with Toyota's TSK/ECU Security Key/SecOC and openpilot in a more accessible way.

---

## Table of Contents

* [openpilot/etc. on Toyota/Lexus/Subaru with TSK/ECU SECURITY KEY/SecOC](#openpilotetc-on-toyotalexussubaru-with-tskecu-security-keysecoc)
   * [Background](#background)
   * [Cars](#cars)
      * [Status at a glance](#status-at-a-glance)
      * [🟢 Successfully running openpilot](#-successfully-running-openpilot)
      * [🟠 Tried but no key extracted yet](#-tried-but-no-key-extracted-yet)
      * [🔴 Not hacked and can't run openpilot](#-not-hacked-and-cant-run-openpilot)
      * [🔵 Vehicles not in comma's supported vehicles list](#-vehicles-not-in-commas-supported-vehicles-list)
      * [Unknown](#unknown)
* [Setup Guide](#setup-guide)
   * [Key Extraction](#key-extraction)
   * [Advanced Topics](#advanced-topics)
* [FAQ](#faq)
* [Forks](#forks)
* [Discords of Note](#discords-of-note)
* [Current History](#current-history)

---

## Background

tl;dr: Toyota started to use cryptographical signatures to block openpilot (and other hacks). Some smart people in the industry hacked the signatures for _some_ cars, but not all cars. Community research is active again: firmware-specific EPS patches have demonstrated lateral control on newer HSM-equipped Toyota variants, but the work still has integration rough edges and can leave an EPS difficult to recover.

openpilot, in order to control the latitude (aka. steering), needs to be able to man-in-the-middle the steering control messages used by the lane keep assist system. It blocks the original steering control messages and replaces them with its own. Latitude-controlling messages originally come from the forward-facing camera, which is also known as the "Forward Recognition Camera" or "Object Recognition Camera" in Toyota vehicles. The camera is responsible for the lane keep assist in Toyota vehicles.

There is a `STEERING_LKA`-ish message and more in some new Toyotas that currently has an "authentication code" scheme appended to the end. The algorithm and security system for this "authentication code" is somewhat known for certain vehicles but requires a key that is unique to each vehicle to be extracted or smuggled out of the vehicle (https://icanhack.nl/blog/secoc-key-extraction/). Not all vehicles are able to have their keys extracted with what is currently known. Without the key for each vehicle, third parties like comma and users cannot control the vehicle. While vehicles that have had their keys smuggled out are currently working with openpilot.

Most work on the issue still builds on what Willem and Greg accomplished. Beginning in July 2026, 3b1b.eth dumped and analyzed the firmware from a purchased `8965B4512000` Sienna EPS, then published a firmware-specific patch in August that bypasses SecOC verification on the EPS receive path. The existing key-extraction exploits discovered and built by Willem and Greg still are not known to work generally on newer HSM-equipped vehicles.

Firmware modification to bypass EPS-side SecOC verification has now produced experimental lateral-control results on a 2024 RAV4 Prime and a 2026 PRC-made Sienna. Early Sienna testing included LKAS deactivation, but a later follow-up reported stable operation and attributed the remaining minor issue to openpilot's handling of a mixed state in which EPS frames no longer require SecOC while other frames still do. These remain firmware- and vehicle-specific demonstrations rather than general support, and separate live EPS experiments have shown that failed patches can leave recovery difficult or impossible without replacing the EPS.

> [!NOTE]
> Toyota is not alone in implementing encrypted CAN bus systems to block ADAS additions. For example, Ford has been rolling out their Trusted Realtime Operating Network (TRON) on CANFD vehicles starting with the 2023 Superduty. GM has likewise rolled out its Global B architecture, also known as the Vehicle Intelligence Platform (VIP), on newer vehicles; affected Global B vehicles are currently incompatible with openpilot. You can check the [Confirmed TRON Status List](https://bluepilot.dev/2025/08/13/confirmed-tron-status-list/) on Blue Pilot for more details on affected Ford vehicles that are likewise currently incompatible with openpilot.

### Unresolved Mysteries

The following is not comprehensive.

* The exact details of how the process of how Toyota's tools communicate with the vehicle and their servers, and how the key is updated for multiple ECUs is still not fully known or experimented with. A high level overview of the process is known, but not the exact details.
  * Could a simulation of an extraneous "blank" vulnerable ECU into the system be tacked onto the communication with Toyota to extract the key?
  * There's something with Master ECUs and Slave ECUs here.
* The 2023 US made ICE Corolla (VIN starts with `5`) is a TSS 3.0 vehicle that does not appear to have ECU Security Key or SecOC steps when replacing the forward camera. However, the first known CAN logs from one of these cars show key-like count and authentication fields on `STEERING_LKA`, `STEERING_LTA`, and `BRAKE_2`. It remains unclear whether this is TSK/SecOC, a hardcoded key, or another authentication scheme.
* Can the demonstrated EPS firmware-patch approach be made stable, safely recoverable, and portable across other firmware and vehicle variants?

---

## Cars

### Status at a glance

[Calvin's rule of thumb: being able to run code on the EPS matters most](https://discord.com/channels/469524606043160576/905950538816978974/1582964688088473742), and [once the code runs, "it's open season"](https://discord.com/channels/469524606043160576/905950538816978974/1582964744476827702). From there, a car can run openpilot in one of three ways. [Try them in order of risk](https://discord.com/channels/469524606043160576/905950538816978974/1584635478370558043): key extraction first, then a RAM signer, and firmware flashing only as a last resort.

| Method | How it works | Permanent change? | Risk | Who can use it today |
| --- | --- | --- | --- | --- |
| **Key extraction** | TSK Manager dumps the EPS memory and reads the car's SecOC key, so openpilot signs its own messages. | No | Lowest. [Unplugging the comma mid-run just leaves a dash light until you restart the car.](https://discord.com/channels/469524606043160576/905950538816978974/1584628397420847137) | Anyone with a 🟢 car, using the [Setup Guide](#setup-guide). Watch the 12V battery warning there. [It only works when the key sits in readable memory or DataFlash.](https://discord.com/channels/469524606043160576/905950538816978974/1584823749822128280) |
| **RAM signer** | A small program is loaded into EPS RAM with a boot race at each start, and the EPS signs openpilot's messages for it. | No. It's gone at power-off. | Medium. A mistimed install can leave the EPS in programming mode, with no power steering until a restart, and dual-CPU racks can latch faults. | Developers. Each EPS calibration needs its own port, and some cars need harness changes. |
| **EPS firmware patch** | The EPS is reflashed so it stops checking SecOC on steering messages. | Yes | Highest. A bad flash can brick the EPS, and recovery may mean replacing the rack. | Developers. Patches are firmware-specific, and some aren't published. |

A blank cell means no report, not that it was ruled out. The Crown and bZ4X details are in the 🔴 list below, since each has only one tester.

| Car | Code execution | Key extracted | RAM signer | Firmware patch | openpilot today |
| --- | --- | --- | --- | --- | --- |
| 2021–2023 RAV4 Prime | Yes | ✅ | | | 🟢 Setup Guide |
| 2021–2026 Sienna Hybrid (US), 2021–2022 (PRC) | Yes | ✅ | | | 🟢 Setup Guide |
| 2020–2022 Yaris Hybrid, 2021 GR Yaris (outside the US) | Yes | ✅ | | | 🟢 Setup Guide (GR Yaris is WIP) |
| 2024+ RAV4 Prime | Yes | ❌ Key is in the HSM | ✅ raptor3x: lateral + longitudinal | ✅ yc: lateral | 🟡 Experimental |
| 2025+ Camry | Yes | ❌ | ✅ kai: lateral + longitudinal ([opendbc #3811](https://github.com/commaai/opendbc/pull/3811)) | ⚠️ A persistent-flash attempt needed a new EPS | 🟡 Experimental |
| 2025 Corolla Hybrid | Yes | ❌ | ✅ Spanconstant5: lateral + longitudinal, with earlier CAN conflicts mostly worked out | ⚠️ An early patch gave limited control | 🟡 Experimental |
| 2023+ Sienna (PRC) | Yes | ❌ | | ✅ 3B1B.eth: lateral | 🟡 Experimental |
| 2025 bZ4X | Yes | ❌ | | ✅ yc: lateral (not published) | 🟡 Experimental |
| 2022+ Tundra | Yes | ❌ Key is in the HSM | ⚠️ Signs, but latches a C15E3 fault | ✅ LS6Taco: lateral (public tools) | 🟡 Lateral only |
| 2023+ Crown | Yes | ❌ | ⚠️ Self-test passes, no engaged drive yet | | 🟠 In progress |
| 2023 Corolla Cross Hybrid, 2024 Highlander, 2021+ Venza | Yes | ❌ Not in readable memory | | | 🟠 Needs a developer |
| 2023 US-made Corolla (ICE) | Yes | ❌ | | ⚠️ Result retracted | 🟠 Needs a developer |
| Other cars in [🔴](#-not-hacked-and-cant-run-openpilot) | Mostly untested. [Code did run on a 2023 Lexus RX](https://discord.com/channels/469524606043160576/905950538816978974/1367923937723289742) | ❌ | | | 🔴 Nothing running |

* 🟢 **Works today:** extract the key with the [Setup Guide](#setup-guide).
* 🟡 **Running without a key on at least one car:** experimental and developer-only, with the risks above. One working car doesn't mean yours will work.
* 🟠 **Code runs, but nothing works yet:** a good candidate if you're willing to help develop.
* 🔴 **Nothing running:** code execution is mostly untested on these cars. If you own one, ask in #toyota-security before trying anything.

The lists below have the details and sources for each car.

### 🟢 Successfully running openpilot

These cars can run openpilot but are not listed on https://comma.ai/vehicles#toyota or [CARS.md](https://github.com/commaai/openpilot/blob/master/docs/CARS.md) because comma.ai (the company) understandably doesn't want to own the security key hacking process.

If it is on https://comma.ai/vehicles#toyota, then it's supported by comma.ai for openpilot. At the moment, all harnesses for pre-existing and non-TSK/SecOC supported Toyota vehicles are Toyota Harness A and can be used with TSK/SecOC supported vehicles.

Follow the [Setup Guide](#setup-guide) below and you'll have it working.

* 2021-2023 RAV4 Prime/PHEV aka. Plug-in Hybrid
  * All Trims supported
  * Toyota Harness A
  * Early 2024 MY situation unknown. See [🟠 2024+ RAV4 Prime/PHEV](#-tried-but-no-key-extracted-yet).
  * The compatibility status of the RAV4 Hybrid or RAV4 ICE is not relevant to the Prime/PHEV. They're different vehicles. See [comma's supported vehicle list](https://comma.ai/vehicles#toyota).
* 2021-2026 Sienna Hybrid (US-made), 2021-2022 Sienna Hybrid (Mainland China-made)
  * All Trims supported
  * VINs starting with `5` are US-made. VINs starting with `L` are Mainland China-made. We are not aware of Siennas made in any other regions.
  * Toyota Harness A
  * 2023+ Mainland China-made Sienna does not work. See [🟠 2023+ Sienna (Mainland China-made)](#-tried-but-no-key-extracted-yet).
  * The 2024+ cars are TSS 2.0-ish / Toyota Security / SecOC. Some public notes and tooling previously called this "TSS3", but Discord discussion and later repo cleanup suggest the 4th gen Sienna is better described as TSS2.5-ish / TSS 2.0-ish rather than true TSS3. TSS generation is not a reliable proxy for Toyota TSK / ECU Security Key / SecOC behavior.
  * New 02 ~~bootloader~~[^4] seen.
  * Reports are dated by the build month and year from the driver door jamb sticker. It's Month/Year.
    * ![20250316_201239](https://github.com/user-attachments/assets/1ebd4643-5774-409f-9c15-0e170864b480)
  * Reports:
    * US-made
      * Gako - 10/23
      * [luke_chen01 - 11/23](https://discord.com/channels/469524606043160576/905950538816978974/1482268326259327098)
      * samueljsg - 12/23
      * VanceLiu/Vance425 - 01/24
      * chipmunk/aidashu - 01/24, EPS `8965B4514000`
      * [Chaim - 04/24](https://discord.com/channels/469524606043160576/905950538816978974/1518307440029077625)
      * (thehui)/bkai201 - 06/24
      * [grb5 - 09/24](https://discord.com/channels/469524606043160576/905950538816978974/1540236854333546526)
      * josh_schmitt_60596 - N/A , was a 21 but had its EPS swapped to something with the 0x02 identifier, so unknown effective build date.
      * [zimm3rmann - 02/25](https://discordapp.com/channels/469524606043160576/905950538816978974/1542288053131804712)
      * [@AA - 03/25](https://discord.com/channels/469524606043160576/905950538816978974/1532403518739185924)
      * [TheGreatRangerOne - 04/25](https://discord.com/channels/469524606043160576/905950538816978974/1530394707463639310)
      * [robocow1 - 09/25, MY2025, used Codex to drive the process, also first C3 with these vehicles](https://discord.com/channels/469524606043160576/905950538816978974/1524238336741474394)
      * [Toshi - 06/26, MY2026 - First 2026 working](https://discord.com/channels/469524606043160576/905950538816978974/1528218323047940267)
      * [BOOTYJUICE - 06/26](https://discord.com/channels/469524606043160576/905950538816978974/1528655930227425340)
    * Mainland China-made
      * [aivordin's acquaintance - 03/22](https://discord.com/channels/469524606043160576/905950538816978974/1395329561297817731)
* 2020-2022 Yaris Hybrid (EUDM/JDM/MXDM)
  * All Trims supported
  * Toyota Harness A
  * Dataflash dump hack works as the key is not in the same address as RAV4 Prime in program memory
  * Brute force efforts to find key location successful on both European and Japanese Yaris Hybrid. European user eventually gave up full installation due to unrelated C3 malfunction.
  * https://github.com/I-CAN-hack/secoc/pull/4 - brute force dataflash dump approach used to locate and extract the SecOC key
  * First Continental Radar + Camera setup going and thus first radar controlled ACC vehicle done with. This does not mean longitudinal is controlled by openpilot though.
    * Experimental work in disabling the radar has shown this does is not enough to let openpilot control longitudinal.
  * Not sold in the USA, but is in Australia, Japan, and Europe
  * Only one guy using it in Japan and one guy in Poland, unfortunately. Help increase the population!
    * Another vehicle, not a daily driver, but an academic study specimen, has their key dumped in France.
    * ggajoch has dumped their key in Poland and is using it.
    * [Some issue with going over lane lines at the moment causing LKAS errors. Needs more investigation. EU only?](https://github.com/sunnypilot/opendbc/issues/364)
    * [Some issue with Traction Control](https://discord.com/channels/469524606043160576/905950538816978974/1438655571082477569)
* 2021 GR Yaris (EUDM/JDM/MXDM)
  * All Trims supported
  * Toyota Harness A
  * Memory dump hack works but the key is not in the same address as RAV4 Prime.
  * Same hardware as Hybrid Yaris with Continental Radar + Camera
  * Manual Transmission
  * One user in Poland at the moment. lx93.
  * WIP

#### Notes

* These vehicles have TSS 2.0 ~ 2.5.
* These vehicles do not use the HSM.
* ~~These all seem to share the commonality of a version 1 bootloader on the EPS~~[^4]. On 24+ Siennas we're seeing 02 bootloader. This means 02 bootloader is no longer a mark of unhackability.

### 🟠 Tried but no key extracted yet

Code execution works and we can dump the memory/dataflash, but no keys found in the dumps yet.

If you have one of these cars, please stop by the [comma Discord](https://discord.comma.ai)'s #toyota-security channel - we need more information from people like you. Please bring build date, VIN origin, EPS part number and identifiers, CAN logs, dump behavior, and both successful and failed attempts.

* 2023 Corolla Cross Hybrid
  * TSS 2.0
  * Code execution: yes. Memory can be dumped but the key is not in visible memory.
  * Mentioned in Willem's blog post.
* 2025+ Camry
  * TSS 3.0. Experimental control has been demonstrated on one 2026 Camry XLE AWD; compatibility with other years, trims, or EPS revisions remains unconfirmed.
  * Code execution: yes on the tested 2026 Hybrid. [A 1 MiB codeflash dump was publicly shared in August 2026.](https://discord.com/channels/469524606043160576/905950538816978974/1542290111654268938) The owner reports that Calvin's codeflash payload and the known bootloader SecurityAccess and payload crypto/auth secrets worked on its EPS. No SecOC key extraction has been reported.
  * [kai's opendbc PR #3811](https://github.com/commaai/opendbc/pull/3811) documents lateral and openpilot longitudinal control using an EPS RAM signer, a comma four, and a Toyota B harness with its CAN pairs swapped. The PR remains open as of October 14, 2026; this is an experimental port with separate signer-startup requirements, not general Camry support.
  * A persistent-flash experiment required replacing the EPS. The later RAM approach avoids CodeFlash writes but is still experimental and must be reloaded after each full EPS power cycle. See the September and October history below.
* 2023 US-made Corolla (VIN starts with `5`)
  * TSS 3.0.
  * Code execution: yes. A codeflash/RAM/DataFlash dump package from one 2023 Corolla ICE was publicly shared for offline firmware analysis in August 2026.
  * The first known CAN logs show changing count and authentication fields on `STEERING_LKA`, `STEERING_LTA`, and `BRAKE_2`, indicating some kind of key or authentication is present.
  * An [EPS firmware patch was later reported](https://discord.com/channels/469524606043160576/905950538816978974/1546057914261839973), but no key extraction or working openpilot port has been established. [The owner later attributed the apparent control to Toyota’s system](https://discord.com/channels/469524606043160576/905950538816978974/1551781447826808933); see the September follow-up.
  * This is not the same as the 2023 TMC/JP-made Corolla or the 2024+ Corolla.
* 2025 Corolla Hybrid (Spanconstant5's test vehicle)
  * TSS 3.0. [Spanconstant5 reports limited steering and acceleration through a StarPilot build with a patched EPS](https://discord.com/channels/469524606043160576/905950538816978974/1562348003585691712), only while stock TSS was also running. Braking remained unavailable, which they attribute to SecOC; they stopped pursuing this path without testing greater steering authority.
  * This earlier firmware-patch experiment is separate from albinoelephant's retracted 2023 US-made Corolla result and from the later RAM-signer port.
  * [Spanconstant5 reports openpilot running on this car using the separate RAM-signer port](https://discord.com/channels/469524606043160576/905950538816978974/1571576696451240088), progressing beyond the earlier installation failure. [kai's later log and wiring-diagram review points to interception of the FRC's downstream continuation pair](https://discord.com/channels/469524606043160576/905950538816978974/1572377667406274682), refining the earlier reversed-harness diagnosis. [Stock steering requests still reach the arbitration layer and compete with openpilot, with repeated lateral dropouts observed in a curve](https://discord.com/channels/469524606043160576/905950538816978974/1574110739344654367); a corrected physical setup has not been confirmed. This is an experimental one-car result, with no SecOC-key extraction or general Corolla support established. [The research handoff](https://github.com/spanconstant5/tss3-corolla-research) collects context for the `8965F1208000` target.
  * [The owner also reports a startup without power steering that recovered on restart.](https://discord.com/channels/469524606043160576/905950538816978974/1573492057786548406) [Their posted AI log analysis attributes it to a race in automatic signer bringup leaving the EPS in programming mode](https://discord.com/channels/469524606043160576/905950538816978974/1574646469041066015). No confirmed fix is reported in this exchange.
  * [The owner first traces their harness trouble to a bad connection on one of two repinned wires](https://discord.com/channels/469524606043160576/905950538816978974/1577876736270536877). [A later log review instead points to `0x08A` collisions, because the repin leaves the camera on the same bus as the vehicle network; custom panda firmware works around it for now](https://discord.com/channels/469524606043160576/905950538816978974/1581079599817818133). Separately, [automatic signer bringup is now disabled](https://discord.com/channels/469524606043160576/905950538816978974/1580126022450421841) after that startup race. They plan [a 1,000-mile, 50-power-cycle winter test](https://discord.com/channels/469524606043160576/905950538816978974/1578345669301903501) before calling the port stable, and [report blind-spot monitoring working via `0x3F6` on bus 0](https://discord.com/channels/469524606043160576/905950538816978974/1582588966966661211).
* 2024 Highlander ICE and Hybrid
  * TSS 2.0
  * Code execution: yes. Memory can be dumped but the key is not in visible memory.
  * 02 ~~bootloader~~[^4]
* 2024+ RAV4 Prime/PHEV aka. Plug-in Hybrid
  * TSS 2.0
  * Code execution: yes. At least code is executed. Unknown what might have changed.
  * Key at least not at the same location as other RAV4 Prime.
  * New 02 ~~bootloader~~[^4] seen.
  * Reports:
    * Not Working
      * JP-made
          * [yc - 10/23](https://discord.com/channels/469524606043160576/1524987019087052820/1525024279547220028)
    * Experimental firmware-patch report
      * [yc - 2024 RAV4 Prime](https://discord.com/channels/469524606043160576/905950538816978974/1538345008271196231) reports lateral openpilot control working on a Comma 4 after patching the EPS to bypass a SecOC validation check, forcing the 2021–2023 RAV4 Prime profile, and installing a dummy `SecOCKey`. yc later [reported four or five driving sessions without an issue](https://discord.com/channels/469524606043160576/905950538816978974/1539340170099302531), but still gave no guarantee that the procedure could not brick the EPS. This remains a single-car experiment, not a general compatibility result. [yc later confirms that this car reads `8965B4241000` over UDS.](https://discord.com/channels/469524606043160576/905950538816978974/1577132563410194555)
    * Experimental RAM-signer report
      * [raptor3x - 2024 RAV4 Prime](https://discord.com/channels/469524606043160576/905950538816978974/1580821570698477619) reports openpilot lateral control, and later longitudinal, using a RAM-resident signer with no permanent EPS modification. [Their deployment guide](https://discord.com/channels/469524606043160576/905950538816978974/1581044922751000669) requires a matching EPS calibration, and the resident has to be reloaded each start. [Their trace places the `8965B4247000` SecOC key in the ICU/HSM](https://discord.com/channels/469524606043160576/905950538816978974/1579885945870749749), so key extraction doesn't apply. This is an early single-car result.
* 2023+ Sequoia (Speculated from being a Tundra with an SUV Body)
* 2023+ Sienna (Mainland China-made)
  * Separate from the US-made Sienna in [🟢 Successfully running openpilot](#-successfully-running-openpilot). ⚠️ General support remains unconfirmed: one owner reports lateral openpilot working on a 2026 PRC-made Sienna after an EPS firmware patch, but this is not evidence for other vehicles or EPS revisions.
  * Toyota Safety Sense generation does not map cleanly to Toyota TSK / ECU Security Key / SecOC behavior.
  * Code execution: yes on the reported `8965B4512000` EPS.
  * ⚠️ The reported result is lateral-only; factory longitudinal control remains enabled. Firmware modification is a high-risk experiment with possible EPS bricking and difficult recovery.
  * Existing data points are mixed and confusing: a Mainland China-made 2022 Sienna owner in Frogpilot Discord reportedly extracted a key but got stuck writing params, while later 2023+ Mainland China-made examples failed or showed changed identifiers.
  * calvinspark later noticed an August 2023 Mainland China-made Sienna that did not dump had an `0x01` app identifier and `0x02` ~~bootloader~~[^4] identifier.
  * Reports:
    * Not Working
      * hl.elias_44035 - 12/22
      * [aivordin's acquaintance 2 - 08/23](https://discord.com/channels/469524606043160576/905950538816978974/1399314022829920286)
      * [sadmenmen - 04/24](https://discord.com/channels/469524606043160576/905950538816978974/1362613104206151932)
      * pandus_lee - 09/25
      * [3b1b.eth - 09/25](https://discord.com/channels/469524606043160576/905950538816978974/1524242481200365753)
    * Experimental firmware-patch report
      * [3B1B.eth - 2026 PRC-made Sienna](https://discord.com/channels/469524606043160576/905950538816978974/1538932718111424633) reports lateral openpilot control working on their own vehicle after patching EPS `8965B4512000`. A later follow-up [reports stable operation on both the PRC Sienna and a 2024 RAV4 Prime](https://discord.com/channels/469524606043160576/905950538816978974/1539157356569567263) and describes the remaining Sienna issue as [openpilot mishandling a mixed SecOC/non-SecOC state](https://discord.com/channels/469524606043160576/905950538816978974/1539191333493805088). ⚠️ These are still firmware-specific results from a very small test set and should not be treated as general support or a safe user procedure. The [published patch repository](https://github.com/lochuan/8965B4512000-FW-PATCH) warns that its workflow is for a reviewed EPS on a stationary private bench.
* 2022+ Tundra (Confirmed in https://github.com/commaai/openpilot/issues/27869#issuecomment-1504046497)
  * TSS 2.0
  * Code execution: yes. Willem reported getting the exploit to run on a 2022 Tundra EPS, but said the EPS uses an HSM.
  * Tim tried the Sienna-style DataFlash candidate verifier and [reported no luck](https://discord.com/channels/469524606043160576/905950538816978974/1515703348060487681).
  * Relevant source links: [Willem's 2022 Tundra EPS / HSM update](https://discord.com/channels/469524606043160576/905950538816978974/1394067422566416405), [Tim's June 2026 Tundra test thread](https://discord.com/channels/469524606043160576/905950538816978974/1515703348060487681), and the public [I-CAN-hack/secoc `tundra` branch](https://github.com/I-CAN-hack/secoc/tree/tundra).
  * User ThisGuy has an extra rack on the bench. Sent to Willem for further analysis. Uses HSM, possible firmware mod approach to disable SecOC in planning. See July 2025 update below.
  * ⚠️ Tim's later live firmware-mod attempt produced random DTCs and could not restore the stock EPS firmware in that attempt. [A later update says only CPU1 could be flashed, openpilot control remained intermittent, and the UDS session handler prevented restoring stock](https://discord.com/channels/469524606043160576/905950538816978974/1540382855715360829); treat firmware modification as a high-risk recovery problem, not ordinary vehicle experimentation.
  * [LS6Taco's RAM-signer port gets a 2025 Tundra EPS accepting signed steering](https://discord.com/channels/469524606043160576/905950538816978974/1580030993916764211), but a C15E3 System 2 fault latched during the boot-race install keeps the amber EPS lamp on. [They consider it structural for the RAM approach](https://discord.com/channels/469524606043160576/905950538816978974/1581610453526908948) and are moving to a persistent CPU1 resident tested on a spare rack. This is not a usable port yet. [LS6Taco later gets lateral working on the truck by flashing the one-byte RAV4 Prime patch onto both EPS CPUs](https://discord.com/channels/469524606043160576/905950538816978974/1584043285603684605), documented in [`davispitts/openpilot-tundra-secoc`](https://github.com/davispitts/openpilot-tundra-secoc). Longitudinal is still stock, and a failed flash can leave the rack unrecoverable.
  * 04 ~~bootloader~~[^4]
* 2021+ Venza
  * Code execution: yes. Key at least not at the same location as the RAV4 Prime.
  * Has a 02 ~~bootloader~~[^4] though from two 2021 samples.
  * [A 2021 Venza airbag-sensor dump reportedly routes both SecOC and seed-key verification through its HSM.](https://discord.com/channels/469524606043160576/905950538816978974/1542605308457656490) This is evidence that Toyota/Denso had the HSM-backed path in another ECU by 2020–2021, but it is not an EPS key-extraction result.
  * Reports:
    * Not Working
      * [purpleterrier - xx/21?](https://discord.com/channels/469524606043160576/905950538816978974/1525572192950292520)

### 🔴 Not hacked and can't run openpilot

These fall into a few categories:

* Introduced in 2022+ with TSK/SecOC but it's strongly suspected that they have an updated chip that precludes the existing exploits from dumping the key. (Most)
  * See [Willem's blog post about dumping the keys, specifically the section "Notes on Newer Vehicles"](https://icanhack.nl/blog/secoc-key-extraction/#notes-on-newer-vehicles)
  * We've only been able to dump keys from vehicles models that were introduced with TSK/SecOC in 2020-2021. Presumably Toyota was going through their existing stock of ECU hardware and phased in TSK/SecOC over time for existing models but new models starting in 2022+ all have an evolved or uncracked TSK/SecOC from day one.
* CAN Bus captures from these vehicles are unlikely to be of use for any research until someone figures out how to get _into_ the ECUs themselves. In other words, you can't tell much from ciphertext.

The List:

* 2022+ Aygo X (EUDM)[^3]
* 2023+ Aygo X (Euro tech info Lookup)
* 2023+ bz4x[^3] (Probably the same for sister rebranded Subaru Solterra)
  * [yc now reports openpilot lateral working on a 2025 bZ4X through an EPS firmware patch](https://discord.com/channels/469524606043160576/905950538816978974/1570898391985291377), followed by [250+ miles and confirmation that the patch persists across restarts](https://discord.com/channels/469524606043160576/905950538816978974/1571955462214131823). Stock TSS 3 handles longitudinal control. The patch is not being released; this one-car experiment does not establish general bZ4X or Solterra support or key extraction. [yc later reports 700 miles without issues.](https://discord.com/channels/469524606043160576/905950538816978974/1576764305876062328)
* 2023 TMC/JP-made Corolla[^3]
* 2022+ Corolla Cross (USDM, not applicable to Thailand, Brazil, or Taiwan)[^3]
* Other 2024+ Corolla / Corolla Hybrid variants, all origins. See the orange section above for Spanconstant5’s experimental RAM-signer port on one 2025 Hybrid; that report does not establish support across these models.
* 2023+ Crown
  * [mruno's Rev B harness repin fingerprints the Crown and passes the RAM-signer self-test](https://discord.com/channels/469524606043160576/1548501144840441977/1581466943712403557); no engaged drive has been reported yet.
* 2024+ Grand Highlander ICE and Hybrid[^3], 2024 Crown Kluger ICE and Hybrid (PRC, elsewhere?)
* 2022+ GR Yaris (EUDM/JDM/MXDM)
* 2025+ Highlander ICE and Hybrid[^3]
* 2024+ Mirai[^3]
* 2023+ Prius and Prius Prime/PHEV[^3]
* 2024+ RAV4 in Europe (techinfo)
* 2024+ Tacoma[^3]
* 2021+ Yaris Cross Hybrid (EUDM/JDM/MXDM)
  * Emna tried `optskug/secoc` key extraction and reached programming session / seed generation, but the computed key was rejected with `SECURITY_ACCESS - invalid key`.
  * This now has a concrete negative datapoint rather than only "hasn't been tried" speculation.
  * The likely next step is not merely rebuilding `payload.bin`; someone probably needs to figure out the correct security key / `SEED_KEY_SECRET`, possibly by following Willem's sacrificial EPS reverse-engineering path.
* 2024+ Lexus GX[^3]
* 2022+ Lexus LX, NX[^3]
* 2023+ Lexus LS[^3]
* 2023+ Lexus RX, RZ[^3]
* 2024+ Lexus TX[^3]
* 2025 Lexus ES Hybrid (Korean import)
  * Reported on April 19, 2026 on the sunnypilot forum as showing `dashcam mode, unrecognized car` before manual selection and `unknown vehicle variant` after manual selection.
  * Reported VIN starts with `J`.
  * sunnyhaibin's follow-up log review found `PCM_CRUISE` only when using the SecOC DBC along with `0x0F` / `SECOC_SYNCHONIZATION`.
  * This strongly suggests that this market-specific variant is affected by TSK/SecOC.
  * Do not generalize this finding to all 2025 Lexus ES vehicles.
* 2025 Lexus ES (China-market / PRC)
  * Long (`long047829`) reports TSK/SecOC-style checksum failures on a China-market ES2025 while using openpilot.
  * This is a separate market-specific report from the Korean-import ES Hybrid and should not be generalized to all 2025 Lexus ES vehicles.
* 2025+ Lexus UX[^3]

### 🔵 Vehicles not in comma's supported vehicles list

The following vehicles aren't in comma's supported vehicles list but are known to not have SecOC/TSK.

They may not have been added due to:

* Bugs in the automated process of adding vehicles to the supported vehicle list such as in the case of the 2025 Lexus ES.
* No one has tried it!
* Sometimes no one has tried that specific *year* and sent in evidential data that comma will accept to put it on the list. This sometimes results in weird year gaps on comma's list even if its other years in the same generation/facelift are supported.
* No development has been done on it.

However, they are confirmed on Toyota Techinfo to not have SecOC/TSK.

These vehicles are not TSK vehicles and might just be a fingerprint away from being supported by openpilot.

Vehicle status notes in this section are for the US market unless otherwise specified.

* Taiwan-market Corolla Cross
  * TSS 2.0
  * No TSK/SecOC.
  * Locally built / Taiwan domestic-market model.
  * Saber422 reports that the 2026 Taiwan Corolla Cross is still TSS2.
  * This is not a hardware hack or bypass situation. The Taiwan Corolla Cross simply appears to be a market-specific non-TSK case, similar to the Thailand-market Corolla Cross situation.
  * Not known to be openpilot-supported yet. It likely needs normal route/fingerprint work rather than key extraction.
* 2021 Lexus RC
  * TSS2
  * No TSK
* 2022, 2024-2025 Lexus RC
  * TSS2.5
  * No TSK
  * No one has tried
* 2020 Lexus IS
  * TSS+
  * No one has tried
* 2021 Lexus IS
  * TSS2.5
  * No one has tried
* 2025 Lexus ES Non-Hybrid
  * In the US market, this seems to have issues being auto-added to comma's supported vehicle list for some reason.
  * This should not be read as covering non-US variants such as the Korean-import 2025 Lexus ES Hybrid noted above.
* 2024 Lexus UX
  * Last year without security key according to TechInfo.

### Unknown

If your car is not listed above, then there has been no documented information or attempts. Please talk to us at the [comma Discord](https://discord.comma.ai)'s #toyota-security channel.

---

# Setup Guide

> [!TIP]
> Buying a comma four? [Use this referral link to save $50](https://refer.comma.ai/GEA4PYX).

## Key Extraction

Your car has a security key that Toyota doesn't want you to have. \
Follow this guide to run a [hardware exploit](https://icanhack.nl/blog/secoc-key-extraction/) to extract the key.

### Step 1. Install `TSK Manager`

44-second overview.<br>
<a href="https://www.youtube.com/shorts/bYqBKtZDiA4"><img src="img/v6.1.software-shorts.jpg" width="300"></a>

18-minute real-time demonstration. Turn on the captions.<br>
<a href="https://www.youtube.com/watch?v=Jo9SRp4VjMs&list=PLDDq90qjoCsk"><img src="img/v6.1.software.jpg" width="500"></a>

#### If you have a C3

1. Install openpilot.
1. Uninstall openpilot.
1. On your computer, do one of these.
   * Yes, a computer is required.
   * `192.168.x.x` is comma's IP.

>Mac Apple Silicon
>```
>curl -fL https://github.com/ophwug/agnos-waiting-for-internet-debug/releases/latest/download/agnos-waiting-for-internet-debug-darwin-arm64 -o agnos-waiting-for-internet-debug
>
>chmod +x agnos-waiting-for-internet-debug
>
>./agnos-waiting-for-internet-debug --ip 192.168.x.x --custom-software-url https://installer.comma.ai/optskug/tskm-c3
>```

>Mac Intel
>```
>curl -fL https://github.com/ophwug/agnos-waiting-for-internet-debug/releases/latest/download/agnos-waiting-for-internet-debug-darwin-amd64 -o agnos-waiting-for-internet-debug
>
>chmod +x agnos-waiting-for-internet-debug
>
>./agnos-waiting-for-internet-debug --ip 192.168.x.x --custom-software-url https://installer.comma.ai/optskug/tskm-c3
>```

>Linux
>```
>curl -fL https://github.com/ophwug/agnos-waiting-for-internet-debug/releases/latest/download/agnos-waiting-for-internet-debug-linux -o agnos-waiting-for-internet-debug
>
>chmod +x agnos-waiting-for-internet-debug
>
>./agnos-waiting-for-internet-debug --ip 192.168.x.x --custom-software-url https://installer.comma.ai/optskug/tskm-c3
>```

>Windows
>```
>curl.exe -fL https://github.com/ophwug/agnos-waiting-for-internet-debug/releases/latest/download/agnos-waiting-for-internet-debug.exe -o agnos-waiting-for-internet-debug.exe
>
>.\agnos-waiting-for-internet-debug.exe --ip 192.168.x.x --custom-software-url https://installer.comma.ai/optskug/tskm-c3
>```

### Step 2. Install the hardware

> [!CAUTION]
> Your phone charging cable will not work here. For connecting a comma device to the harness, always use the official OBD-C cable that came with the comma device. comma.ai sells it if you need more: https://comma.ai/shop/obd-c-cable. If you must buy your own, USB-C 3.1 Gen 2 is required.

Turn on the captions.<br>
<a href="https://www.youtube.com/watch?v=jwalKl9AsR8&list=PLDDq90qjoCsk"><img src="img/v6.2.hardware.jpg" width="500"></a>

### Step 3. Extract the key

> [!CAUTION]
> The 12V battery will die in 10 minutes when you're in `Not Ready to Drive` mode.
>
> Turn off the A/C and never stay on this mode for more than 5 minutes at a time. After 5 minutes, start the engine and leave it running for 5 minutes before trying again.
>
> The 12V battery is not your hybrid driving battery. It doesn't matter that your car is charged to 100%.
>
> THIS IS IMPORTANT! Many people had to jump the car, so I'm telling you. Please listen. Do not stay on this mode for more than 5 minutes.

Turn on the captions.<br>
<a href="https://www.youtube.com/watch?v=qRibDOLg4f4&list=PLDDq90qjoCsk"><img src="img/v6.3.extraction.jpg" width="500"></a>

### Step 4. Install openpilot or sunnypilot

Turn on the captions.<br>
<a href="https://www.youtube.com/watch?v=Ndfnhri2JGU&list=PLDDq90qjoCsk"><img src="img/v6.4.openpilot.jpg" width="500"></a>

If sunnypilot goes into Dashcam Mode, check `Settings` > `Toggles` > `Enable sunnypilot`.

### Step 5. Tell us how it went

Did everything go smoothly? Was something not clear? Did you get into a state that's not described in the videos?

Please let us know! We've put in lots of effort into this, so even a simple "It worked out well" comment is appreciated.

We're in [comma Discord](https://discord.comma.ai) in #toyota-security channel.

## Advanced Topics

### Install a known key

In some cases it's possible to [type in a key that you already know](https://github.com/optskug/docs/blob/f582e47020c0aff210cbdf9d452c0f19e67bcad7/README.md#key-installation). This was made when the key extraction was just getting started.

If you're comfortable with SSH, do this with your key.
```
sudo mkdir -p /cache/params
sudo chown comma:comma /cache/params
echo -n 0123456789abcdef0123456789abcdef > /cache/params/SecOCKey
sudo reboot
```

### Run the 21-23 exploit using SSH manually

Is a GUI button too easy for your engineering spirit? Here is how to [extract the key manually](https://github.com/optskug/docs/blob/19c61098eac496ded2fb1cacb732be6671c38c69/README.md#step-4b-run-the-exploit-using-ssh-manually).

### Run the 24+ exploit using SSH manually

VanceLiu/Vance425 and thehui/bkai201 built the same 2024+ hack in a different packaging. See https://github.com/Bk2ol/tsk_extraction_by_can_log.

---
# FAQ

## Q: Can I use one comma device with both a SecOC/TSK vehicle and a non-SecOC vehicle?

A: Yes, this should be fine. The SecOC key can remain installed; openpilot should simply not use it on the non-SecOC vehicle.

Switching between two SecOC/TSK vehicles is where it gets annoying. The key is vehicle-specific, so the correct key needs to be present for whichever SecOC/TSK vehicle is being driven.

Changing forks is still a reinstall/flash process, not a built-in dual-boot or per-car preset switcher. Pick a branch or fork that supports the vehicles you plan to use.

Source: [comma.ai Discord #toyota-security](https://discord.com/channels/469524606043160576/905950538816978974/1513075043800977478)

---
# Forks

> [!CAUTION]
> Using forks presents a real danger. Do your research!
>
> Begin your research in [comma.ai Discord's #custom-forks](https://discord.com/channels/469524606043160576/538741329799413760).<br/>
> Please do not ask about forks outside of that channel.


> [!NOTE]
> All forks support lat, MADS/AOL, and long, unless noted otherwise.
> * `Lat` is lateral support which means openpilot can use the steering wheel.
> * `MADS/AOL` are features in sunnypilot and FrogPilot that keep the steering wheel control engaged even after applying brakes.
> * `Long` is longitudinal support which means openpilot can use the gas and brake pedals.

## openpilot

URL
* C4: `commaai/nightly-dev`
* C3X: `commaai/nightly-dev`
* C3: Not supported. Product support ended so use a fork instead.

Notes
* Not a fork but an alternate branch from comma.ai with TSK support.
* Install this if you need support from [comma.ai's support](https://comma.ai/support). They won't talk to you if you're on a fork.
* Pre-compiled, so quick to install.
* It has the most up-to-date changes, which is cool, but it could get unstable.
* Supports lat and long, but no MADS/AOL.

## sunnypilot

URL [(Source)](https://community.sunnypilot.ai/t/recommended-branch-installations/235)
* C4: `install.sunnypilot.ai/release-mici`
* C3X: `release.sunnypilot.ai`
* C3: `install.sunnypilot.ai/staging-tici`

Notes
* Release branch of sunnypilot is extensively tested by the Toyota SecOC community.
* Model switcher to easily switch between various AI models.
* NNLC: Big steering improvements for '21-23 RAV4 Prime and Sienna.
* sunnypilot complies with comma.ai's safety rules as accurately as possible.
* C3 branch (`staging-tici`) is slightly older than release but similarly capable at the moment.
* Forum: https://community.sunnypilot.ai

## FrogPilot

URL
* C4: Not yet supported
* C3X: `frogpilot.download`
* C3: `frogpilot.download`

Notes
* Uses an old AGNOS version. When downgrading, OP may get stuck in a registration loop. In this case, tap-tap-tap on the boot logo and reset the device to recover and then install again.</li>
* ‼️ DO NOT RUN FROGPILOT DEEP STORAGE DELETE. It deletes your security key, and you have to run TSK Manager again. Run it only when you're selling the device.
* Discord: https://discord.com/invite/frogpilot

## SatoPilot

URL
* C4: Not yet supported
* C3X: `alexandresato/personal3`
* C3: `alexandresato/personal3`

Notes
* First fork to get long!
* Very quick stop-and-go response.
* `alexandresato/extract_secoc_key_btn` includes a TSK key extract button and is rebased with <code>personal3</code> often. The button is only for C3 & C3X, not for C4.

## Others

If you are installing a fork not included in the list above, find the fork author and ask the following.

1. Does it meet the [safety standards from comma](https://github.com/commaai/openpilot/blob/master/docs/SAFETY.md#forks-of-openpilot)? Using a fork that doesn't meet the safety standards will get you banned from comma.ai servers.
1. Is it for the latest C3X or C4? A fork for an older comma device may [brick your C3X/C4](https://discord.com/channels/771493367246094347/834826173795139584/1315136040020742185).
1. Does it support SecOC/TSK?
1. Does it contain banned code? Using a fork with banned code may get you [banned from comma.ai servers](https://discord.com/channels/469524606043160576/954493346250887168/1297991602710511728).
1. Is there [anything](https://discord.com/channels/469524606043160576/616456819027607567/1166547952836300870) to [watch out](https://github.com/FrogAi/FrogPilot/blob/9751e9b03364fab843accf00b62af85adfef4feb/selfdrive/ui/soundd.py#L98) for?

If you can't find the author, don't install the fork!

---

## Discords of Note

Most if not all Discord links are to the comma.ai Discord accessible with an invite from https://discord.comma.ai unless otherwise noted. These other Discords include:

* Retropilot (RP): https://discord.gg/GzWegVa.
* sunnypilot's Openpilot Server (SP): https://discord.gg/TCTvFTKrAV.
  * [#dev-toyota-security (Sienna)](https://discord.com/channels/880416502577266699/1371352826625785907)
  * [#dev-toyota-security (RAV4 Prime)](https://discord.com/channels/880416502577266699/1385812275285327945)
* Openpilot Enthusiasts (Formerly "Openpilot community") (OPC): https://discord.gg/rRB7eDKccy
* MoreTorque (MT): https://discord.gg/439DM9KJ4r
* Frogpilot (FP): https://github.com/FrogAi/FrogPilot?tab=readme-ov-file#discord
* Konik.ai (KA): Discord Link on https://konik.ai/
* Car Hacking Village (CHV): https://www.carhackingvillage.com/

The activities, actions, and discussions on non-comma.ai Discords are/may not supported by or affiliated with comma.ai (this may even apply even to the comma.ai Discord too). In the case of MoreTorque, comma.ai is strongly opposed to that community/Discord. That said, the ECU Security Key issues affects all and relevant events and information may be there as well.

---

## Bounty Statuses

### 🗳️ comma.ai Vote for Toyota Security

In June 2022, comma.ai created a paid vote/crowdfund for making openpilot support Toyota Security. Once they get 500 votes at $100 a vote, they have 6 months to figure it out and open source a solution; Otherwise, a refund will happen and all the money is returned. The current status of that was: [![Latest Comma Vote Count for Toyota Security ($100 ea.)](https://shields.io/endpoint?url=https%3A%2F%2Fcellshield.info%2Fgs%3FspreadSheetId%3D1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM%26cellRange%3DB1&label=Latest%20Comma%20Vote%20Count%20for%20Toyota%20Security%20(%24100%20ea.))](https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=0&range=B1)[^2] .

Vote counts were reported every week or similar and are recorded in this spreadsheet by the community:
https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=0

The result of this vote, even though it has not met its target cost, is [a pull request was produced for the RAV4 Prime to be supported in openpilot](https://github.com/commaai/openpilot/pull/31179). It was eventually merged in.

In January, the vote page was taken down. Below is a snapshot.

![image](https://github.com/user-attachments/assets/fa1b25b5-f8c5-4f03-b5a7-c80912d17b8f)

The last known vote count from community observations:

[![](https://shields.io/endpoint?url=https%3A%2F%2Fcellshield.info%2Fgs%3FspreadSheetId%3D1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM%26cellRange%3DBulkVoteCount)](https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=0&range=BulkVoteCount)[^2]

115/500 votes.

In addition to their vote system, comma also has/had specific bounties up:

* ["$5k if someone cracks it and upstreams RAV4 prime support -geohot (link currently broken)](https://discord.com/channels/469524606043160576/524328425415245827/839289683489062952)
  * Currently locked to Willem for Willem's PR for the RAV4 Prime to merge in completely: https://github.com/commaai/openpilot/pull/32661#issuecomment-2156220468
  * Likely paid out.
* [We're announcing a bounty for the 2023 Corolla, 2023 Corolla Hybrid, and 2023 Prius. $500 for a working port merged.](https://discord.com/channels/469524606043160576/954493346250887168/1082390596544639086)

### 👥 Communities Bounty

The overall community bounty has been canceled for numerous reasons:

https://www.reddit.com/r/Comma_ai/comments/1d5r7xr/comment/l6vjf9e/

Original Sheet: https://docs.google.com/spreadsheets/d/1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw/edit#gid=0

#### Specific Community Bounties

In its place are more specific community bounties:

* Tundra Interest Group
  * [~~"I’ll put up 2k for Tundra alone" - bgill66~~](https://discord.com/channels/469524606043160576/905950538816978974/1243275998745722911)
    * Scrubbed / User had bumped to $5k but there was no interest. https://discord.com/channels/469524606043160576/905950538816978974/1259282479257485383
* heitikender for RX 2023
  * ~~1000~~ ~~2000EUR~~ 3000EUR
  * "I can buy techinfo access and whatever else is needed. Have pics of connectors."
  * Konik.ai Discord link: https://discord.com/channels/1110987393990922322/1355531073353678950/1355531309333614782
  * Raised to 2000 EUR
    * https://discord.com/channels/469524606043160576/1310778132478955540/1367854050103529524
  * Raised to 3000 EUR
    * https://discord.com/channels/469524606043160576/905950538816978974/1368164880489775185
* ecman. for some Lexus RX
  * 1000 USD
  * https://discord.com/channels/469524606043160576/905950538816978974/1374020440711762042
* yja5020. for Land Cruiser 250
  * 1000 USD
  * https://discord.com/channels/469524606043160576/905950538816978974/1473790899942326363
  * "My offer is serious but conditional to have comma properly working on the LC 250"

## Pictures of TSK'd and non-TSK'd Camera ECUs

FWIW the outside of the ECU Security Key camera of a Rav4 Prime looks the same as a non-ECU Security Camera of a Corolla or Corolla Hatchback.

2021 Rav4 Prime:

![image](https://user-images.githubusercontent.com/5363/132140741-662d7c6c-f15d-4e25-a480-233ee11467a7.png)

Security Key'd Denso innards: https://discord.com/channels/469524606043160576/905950538816978974/939203494152372274

2020 Corolla/Corolla Hatchback:

![IMG_20200831_164627](https://user-images.githubusercontent.com/5363/132140777-a9a9153d-622f-4640-b338-89871c24a706.jpg)

A photo teardown of the 2020 Corolla camera (NON ECU SECURITY KEY) innards: https://photos.app.goo.gl/qsBaMFT6PSEs7BFXA

# Current History

Here's a brief to get anybody going into this ECU Security Key issue up to speed. I'll keep updating this with links to the relevant Discord messages and other stuff as I find them.

Discord links may be linking to the middle of the conversation. Scroll up and down for context.

Many of these Discord links are to the `#toyota-security` channel in the comma.ai Discord. For a list of other relevant Discord servers, please see the [Discords of Note](#discords-of-note) section.

## Background

For Toyota openpilot enthusiasts, the community was very excited for the RAV4 Prime, a high performance Toyota that was going to have "Toyota Safety Sense 2" (TSS2), other awesome Toyota traits such as reliability, utility, and economy, and, new for a Toyota SUV, speed. It is the fastest accelerating real Toyota excluding Lexuses as the Supra, a BMW badged as a Toyota, does not count.

Previously seen TSS2 vehicles have had an architecture where both latitude and longitudinal are both controlled by the front-facing camera. openpilot was able to intercept and control latitude and longitudinal all at the front-facing camera of TSS2 vehicles, promising full openpilot capabilities. No other taps in the CAN of the vehicle were needed to control or block messages for this capability.

The typical process for adding a new TSS2 vehicle is simply creating a fingerprint with reference to the closest similar vehicle and trying it out.

## Timeline

### 2013

* [IOActive experiments with injecting packets to steer a Prius in a widely disseminated and seminal security assessment. Their research around this time also led to them being able to **remotely** inject through the radio with a FCA vehicle and cause it to steer. In an unwise move, they demonstrated this in the middle of a busy highway. Anyways, not great.](https://www.youtube.com/watch?v=qX0rRRUdOKU)
  * This is way in the past, but it's important to note that even large slow dinosaurs or turtles _move_ and it's been a few years.

### August 2020

matty#8553 came on Discord as the first user with a RAV4 Prime and a new Comma 2. crazysim#7797 / @nelsonjchen offered to get the RAV4 Prime supported. [Some worrying observations were immediately made in a GitHub issue after validating that the hardware was sound and working on another non-Prime TSS2 RAV4 ](https://github.com/commaai/openpilot/issues/2103):

* The `STEERING_LKA` CAN message is now 8 bytes in size. Existing TSS2 vehicles had a 5 byte `STEERING_LKA` CAN message.
  * There is a 4 byte authentication code on the CAN message instead of the simple 1 byte checksum of past Toyotas.
* [@nelsonjchen implemented and tried many checksum algorithms to try and create an identical `STEERING_LKA` message to what was seen in Cabana](https://github.com/nelsonjchen/toyota_checksum_2020_scratch/blob/8422bd3b4b7770391e940d31202b8129fdebcb02/src/lib.rs#L97-L108). None of them worked.
* @nelsonjchen asked around on many Discords and other well-known users for help. No one was able to help.
* @nelsonjchen notices that the "checksum" is the not the same for messages with the same data. It doesn't seem like a checksum. Maybe some other state is kept somewhere?
* The authentication code messages change between ignitions.
* The messages are different between vehicles.
* The same inputs result in different "checksum"/authentication code outputs.
* [@nelsonjchen notices that Toyota filed a patent about message authentication on the CAN bus.](https://discord.com/channels/469524606043160576/524327905937850394/749576060110241824)
* [matty#8553 eventually returned the Comma 2 within the trial period.](https://discord.com/channels/469524606043160576/524327905937850394/793525907763363901)

### October 2020

* [geohot offers to take a look at a RAV4 Prime in-person if someone makes the drive to San Diego](https://www.youtube.com/watch?v=JQxAGhhflDc&t=37m23s)
* [aka#2674 starts trying to look at the issue on their own RAV4 Prime. aka#2674 is able to capture some traffic of some sort from Toyota's Techstream diagnostic tool of both the CAN bus kind and the server traffic.](https://discord.com/channels/469524606043160576/524327905937850394/763998197507948564)

### November 2020

* [aka#2674 bought another RAV4 Prime camera ($800!) to take a look at and to see how the reprogramming works.](https://discord.com/channels/469524606043160576/524327905937850394/772718083798335521)
* aka#2674 moved to San Diego area

### December 2020

* [James-T1 takes a look at ECU Security in Toyota's TechInfo site. The Sienna and Venza are discovered to be additionally affected vehicles.](https://discord.com/channels/469524606043160576/524327905937850394/793229962869604382)
* Support for the Camry with TSS 2.5 was added around this time. It did not have ECU Security Key. TSS versioning does not appear to be correlated with ECU Security Key presence.

### January 2021

* [@nelsonjchen makes the bounty spreadsheet in Discord inspired by the recent success of the Honda 10th Gen Accord Bounty.](https://discord.com/channels/469524606043160576/524327905937850394/803436044028215316)

### February 2021

* [Willem Melching of comma.ai took a deeper interest and posted on Discord](https://discord.com/channels/469524606043160576/524327905937850394/808639016266235975). He is waiting for parts from  affected vehicles to show up on part or junkyard sites for bench analysis.
* [The NHTSA had posted a PDF from Toyota about ECU Security Key and how to reconnect an ECU replacement such as a camera and so on using ECU Security Key to a vehicle. In summary, Techstream users must connect to the Techstream backend for keys.](https://static.nhtsa.gov/odi/tsbs/2020/MC-10184541-9999.pdf)

### March 2021

* [TheReaper#0283 posts about looking at the issue as part of his day job. TheReaper#0283's day job appears to be reverse engineering and creating an alternative Yaris GR ECU for racing purposes. A diagram and hint that the ECU Security Key implementation is likely an AUTOSAR implementation is provided along with some guidance as to the architecture of the implementation.](https://discord.com/channels/469524606043160576/524327905937850394/826016337142480906)
  * ![autosar diagram](https://media.discordapp.net/attachments/524327905937850394/826016334873624586/unknown.png)
  * The relevant AUTOSAR documentation the diagram was pulled from is here: https://www.autosar.org/fileadmin/user_upload/standards/classic/4-3/AUTOSAR_SWS_SecureOnboardCommunication.pdf
* [@nelsonjchen and many others in the #toyota-lexus community decide to create an additional Firmware Dump milestone bounty as it is generally something that appears to be required. We simply do not know the exact details of the authentication system such that even if we capture the key programming commands, we do not know how to use the values.](https://discord.com/channels/469524606043160576/524327905937850394/826013930493050891)
  * Also known as SecOC.

### April 2021

* [Mutley#1114 takes an interest in the issue. Mutley#1114 is able to record a CAN log and observe that Toyota Techstream writes a local XML file to the disk with part of the keys before contacting the backend.](https://discord.com/channels/469524606043160576/524327905937850394/834765270840770561)
* [Daniel Farley#9948 brings in a Yaris GR from New Zealand. It has ECU Security Key. Possible offer of some parts from another rally converted Yaris GR for reverse engineering.](https://discord.com/channels/469524606043160576/524327905937850394/834576493325713408)

### May 2021

* [ayau#2654 and MD1000#7505 work together to take a look at MD1000#7505's 2021 Sienna. It definitely has ECU Security Key.](https://discord.com/channels/469524606043160576/524327905937850394/842903140030611466)
* [geohot, CEO of comma.ai, adds $5000 to the ECU Security Key bounty with some important clean-room stipulations.](https://discord.com/channels/469524606043160576/524328425415245827/847528122793590784) The [bounty](https://docs.google.com/spreadsheets/d/1MKS78_utvbAe74Xv7zszgEnn6JrtBgpgYlVOfoIvLEw/edit#gid=0) at this point is now about $8000 with $3000 from the non-comma.ai portion of the community.

### June 2021

* [ayau#2654 discovers a video about an alternative ECU for the Yaris GR. It discusses that the camera doesn't work in this setup. @nelsonjchen suspects it's TheReaper#0283 in the video.](https://discord.com/channels/469524606043160576/524327905937850394/850804871127891968)

### July 2021

* [wocsor#0313 takes an interest in the issue and @nelsonjchen briefs him on the situation and current public observations. wocsor#0313 puts out an open offer to affected owners in the ATL area to spend some time to make some observations with his hardware but unfortunately, no one on the spreadsheet is from around the ATL area.](https://discord.com/channels/469524606043160576/524327905937850394/870149096894255144)
  * We'll message him if and when someone in ATL does appear. Of course, if you have an affected vehicle and are in ATL, please get in contact with us!

### August 2021

* Comma 3 is released at comma Con.
  * [At the Comma Team Group Chat, Erich, a prominent Toyota community contributor and community Discord moderator, asked about ECU Security Key:](https://youtu.be/qTaPD0l_8PM?t=23390)
    * Adeeb: I think we'll just look into it a bit and just kind of understand what the scope of the issue was and we just decided this isn't affecting too many cars yet that's not where we're choosing. We've aggressively chosen in the last year or so to not spend time on specific cars

       We've spent almost all of our time doing things that improve everybody's experience with openpilot.
       Now the comma three's out, maybe we can get back to doing stuff that helps some subset of the users but we've we've really been pushing on the experience that every user sees

       Hotz: I'm counting on the community for that one of you out there we put five thousand dollars of commas hard-earned money up.

* @nelsonjchen writes this timeline: https://github.com/commaai/openpilot/discussions/19932#discussioncomment-1123629

* [Tatsuya#9505 discovers an article from a reputable japanese technical publication discussing the use of AES and CMAC to secure ECUs by Toyota in response to attacks as seen on the Prius in 2013. (Archived Link)](https://web.archive.org/web/20210805040317/https://xtech.nikkei.com/atcl/nxt/column/18/00001/00161/)

* [Achilles308#2230 brings up PASTA, a security testbed that was produced by Toyota and a discussion happens over it.](https://discord.com/channels/469524606043160576/524327905937850394/872673279733800990)

* [cferra#1932 points out that the radar module is the same. Some discussion happens on if the radar communication may be authenticated and/or has modes to be in authentication mode. ](https://discord.com/channels/469524606043160576/524327905937850394/872750852358688778)

* [Mutley#1114, a leading hunter, elaborates on their attempts and believes that a firmware dump of an involved ECU such as the EPS is the only way to really determine what is going on. Mutley#1114 tried spoofing firmware versions. Unfortunately, Toyota only distributes firmware if there's another public firmware and no firmware is available to download from Toyota. This appeared to still be the case as of August 2021.](https://discord.com/channels/469524606043160576/524327905937850394/873993271574143056)

* [deagle50#5014 asks how a firmware dump might be done. crazysim#7797 gives the best answer he could but he isn't a hunter.](https://discord.com/channels/469524606043160576/524327905937850394/881940297108578344)

### September 2021

* [@nelsonjchen asks if aka#2674 may be willing to take pictures of the insides of their spare Rav4 Prime front camera for comparison to a non-ECU Security camera as the exteriors look the same. No immediate response so far.](https://discord.com/channels/469524606043160576/524327905937850394/883632739784478731)
* [EpiJunkie#1220 looked up TechInfo and confirms that the North American Corolla Cross has ECU Security Key](https://discord.com/channels/469524606043160576/524327905937850394/886733789353635871)
  * [In contrast, the Thailand Corolla Cross posts from tape#7233 posted in January 2021 do not mention ECU Security Key and AFAIK, tape#7233's Thai Corolla Cross is working.](https://discord.com/channels/469524606043160576/524327905937850394/804016804175282267)
* [EpiJunkie#1220 lists parts in a Rav4 Prime that are covered underneath ECU Security Key. Theoretically, dumping the firmware for some of these parts would help shed light on how the system works. **Bolded** are parts involved with OP latitude.](https://discord.com/channels/469524606043160576/524327905937850394/887755778012880926)
  - ECM
  - Hybrid vehicle control ECU
  - **Forward recognition camera**
  - No. 2 skid control ECU (brake actuator assembly)
  - **Rack and pinion power steering gear assembly**
  - Clearance warning ECU assembly
  - Steering sensor
  - Central gateway ECU (network gateway ECU)
  - Combination meter assembly
  - Airbag sensor assembly
* ["toyota encryption is a small segment right now. when it comes to corolla or prius we will prioritize" - geohot](https://discord.com/channels/469524606043160576/524328425415245827/889659628655345684)
* [After a small bit of confusion with some jank in Cabana, belm0#9067 determines that the CH-R Hybrid doesn't have ECU Security Key. However, the 2021 Yaris Cross Hybrid does.](https://discord.com/channels/469524606043160576/524327905937850394/892723021066944512)
* [(OPC Discord) kumar#2021
 mentions having dumped the Prius EPS firmware with the aid of a local friend in PHX. If the friend were to go for it, @nelsonjchen would have tried to arrange for a affected vehicle to travel to PHX. Unfortunately, the friend declined to help with dumping EPS Firmware from an ECU Security Key vehicle.](https://discord.com/channels/771493367246094347/771495215570747403/888052591504789584)

### October 2021

* [EpiJunkie#1220 lists the steps to get first-hand information on if a model has ECU Security Key on the forward recognition camera from TechInfo.](https://discord.com/channels/469524606043160576/524327905937850394/894262224552624228)
* Regarding offers by comma to take a look at owners of ECU Security Key vehicles in the SoCal area:
  * ["it’s been a while, but I believe all the people interested in coming down [to San Diego] weren’t comfortable with something experimental" - adeeb](https://discord.com/channels/469524606043160576/524327905937850394/896842676278800434)
  * [Rez (∩｀-´)⊃━☆ﾟ.*･｡ﾟ#2896
 replied interest with some times in SD but no replies were received from comma. ](https://discord.com/channels/469524606043160576/524327905937850394/900899681272496178)
* [eggs#7709 looks up the "yaris 2020 hybrid euro model" and it requires an ECU Security Key update when replacing the camera. It is believed that this also applies to the Australian model.](https://discord.com/channels/469524606043160576/524327905937850394/896984387344801843)
* [Ale Sato Brazil SP#5717 tries out OP on a Brazilian Corolla Cross and it works. That model from that region does not have ECU Security Key.](https://discord.com/channels/469524606043160576/524327905937850394/897182609371717652)
* [(OPC Discord) kumar#2021 sees a rather curious message on his head unit. There's an update to improve the Pre-Collision system on his TSS2 Prius?! In TSS2, the camera is very important to PCS. Up to this point, there has not been evidence of a camera update ever happening. If this does involve a camera update, maybe the firmware from the camera can be intercepted. Maybe this issue might affect firmware from an ECU Security Key vehicle as well. Very curious. ](https://discord.com/channels/771493367246094347/771495215570747403/900570141417426965)
  *  ![IMG_0112](https://user-images.githubusercontent.com/5363/138372057-debf2192-e846-4e94-9c2f-ede854c09014.png)
  *  [(Comma.ai Discord) X-Post to comma.ai Discord. Mutley#1114 acknowledges this curiosity. ](https://discord.com/channels/469524606043160576/524327905937850394/900834516166389813)
* [Added @nelsonjchen's firmware dump milestone criteria](https://github.com/commaai/openpilot/discussions/19932#discussioncomment-1554882)

### November 2021

* [geohot creates a `#toyota-security `channel on Discord and makes a rough plan sketch to try to help the community (this channel is under the Development section of Discord, checkout `#join-development` if you don't see it):](https://discord.com/channels/469524606043160576/905950538816978974/905950733558513674)
  1. list all the ECUs that have the security
  2. find out what chips are in those ECUs. ideally we find a dumpable one without any hw security features
  3. dump the firmware!
  4. understand the algorithm/keys doing the encryption. at this point, openpilot will work if it's rekeyed.
  5. if possible, break the crypto. at this point, openpilot will just work
* [the comma team does have logs of the pairing process and is able to see some xml stuff with some unknown values labeled M1, M2, M3, and so on](https://canary.discord.com/channels/469524606043160576/905950538816978974/906082176305610812)
* Somebody on RP Discord claims a friend of theirs has used their OP hardware to crack the system with OP working on their 2021 Venza. They wish to stay anonymous/low at this time. They are not interested in releasing their work but could be interested in releasing it for the bounty amounts to be paid to a charity.
  * "Alright, here is what I understood from our convo. He said the ecu key is really important at lest the way he is doing. Without that ecu cannot community at all so op has no chance of working obviously. So he overwrite the original key with the new key that he generated in online portal. While the key is being sent to the car he does mitm to grab the handshake and duplicate and use that every time he wants to use op(he said something about hash being encrypted not sure what that was all about) . He also said he using using two panda and arduino. Asked him if he is interested in handing over his progress to comma so they can improve and make it better but he said no for now."
  * Added as "Mysterious Stranger" in bounty/interested user spreadsheet.

### December 2021

* [Somebody cross posts from RP Discord to comma.ai Discord what the RP Discord user and his mysterious friend claims. Lots of doubt as to veracity as other than the small explanation above, previously known info and not much new info or proof of working was shared. ](https://discord.com/channels/469524606043160576/905950538816978974/915068210481618944)
* The RP Discord user with the mysterious friend  leaves all OP communities due to harassment.
* [MBrownies#7412 orders a 2021 Sienna ECM ECU to try and dump. Seems to have some history in the past of some electronics repair knowledge](https://discord.com/channels/469524606043160576/905950538816978974/915643239141363732)
  * [Pictures](https://discord.com/channels/469524606043160576/905950538816978974/920412000234917908)
* [@nelsonjchen borrowing jokes#4106's TechInfo account sees that the 2022 Toyota Tundra has ECU Security Key on the Forward Recognition Camera](https://discord.com/channels/469524606043160576/524327905937850394/916155760352837692)
* [@nelsonjchen had a talk with wocsor. wocsor has since moved to Colorado. wocsor is still open for taking a look at a ECU Security Key Toyota especially on a weekend. Please hit us up if you're in Colorado.](https://canary.discord.com/channels/469524606043160576/524327905937850394/916901731282079764)
* [MBrownies#7412 starts an attempt to dump the firmware from a 2021 Sienna ECM ECU in #toyota-security.](https://discord.com/channels/469524606043160576/905950538816978974/918688294081003520)
* [MBrownies#7412 says there may be a firmware update for the 2021 Sienna ECM that may be interceptable. IceyJ#0001, the son of a 2021 Sienna owner, appears to be interested in intercepting the firmware with MBrownies#7412's assistance.](https://discord.com/channels/469524606043160576/905950538816978974/918768906183798844)
* [(RP Discord) eRock970#1675 mentions they go through Colorado in their Rav4 Prime to wocsor. wocsor's MITM idea was debunked but he's still game to try something.](https://discord.com/channels/660951518014341124/801610171641364500/922592221067345921)

### January 2022

* [Willem Melching from comma.ai posts a 4 part blog post about his own adventures in hacking a VW golf ECU including dumping and reverse engineering it on his own time.](https://blog.willemmelching.nl/carhacking/2022/01/02/vw-part1/)
* [IceyJ#0001 is planning to work with MBrownies#7412 on dumping something next month. IceyJ#0001 was delayed a bit by sickness and other issues.](https://discord.com/channels/469524606043160576/905950538816978974/932763692762800218)
* [#toyota-security discusses dumping the flash as seen on the LKAS forward camera](https://discord.com/channels/469524606043160576/905950538816978974/932839231406088252)
* [The Rav4 Hybrid 2022 doesn't work out of the box with fingerprinting. At first glance it looks like the radar changed and security key wasn't added.](https://discord.com/channels/469524606043160576/934541955818467379/936126765137555527)
* [(MT Discord) ryleymcc#4808 creates a #toyota channel in MT Discord and posts a request with offer of help/partnership to skilled hardware developers to develop a Toyota Torque Interceptor. When asked if this was a possible alternative to CAN MITM on Security Key Toyotas and referencing this discussion, ryleymcc#4808 claims it would circumvent all the Security Key issues.](https://discord.com/channels/839295599928934430/936051750639665172/936099944518025217)
  * NOTE: comma.ai strongly disapproves of ryleymcc#4808's work and operations, citing serious safety concerns.
  * This approach would likely not fulfill much of the bounty as it is currently specified as it is unlikely to make it into a release branch.

### February 2022

* [The Continental Radar on the 2022 Rav4 may indicate a return to Continental for Radars and Cameras. It's possible that some of these ECU Security Key vehicles have Continental Setups and not Denso setups. Further research might need to be done. ](https://discord.com/channels/469524606043160576/934541955818467379/937772568822317076)
* [VagueAscent#4842 posts pictures of the internals of a Denso Toyota Security Key Camera. It looks the same as a non-Toyota Security Key camera. This may mean the learnings from practicing dumping of a much cheaper and plentiful non-Security Key Camera may be helpful. ](https://discord.com/channels/469524606043160576/905950538816978974/939203494152372274)
* [wocsor#0313 says he heard the Dragonpilot people have cracked ECU Security Key. However, it'll require more hardware and Dragonpilot will be keeping their implentations closed-source.](https://youtu.be/OXlEKoCRmwk?t=1360)
  * [Discussion in #toyota-security. Rumor is two pandas and an arduino.](https://canary.discord.com/channels/469524606043160576/905950538816978974/939331758124593193)
* [zorrobyte#5330 discovers that the Rav4 Prime has the same steering rack as the Rav4 Hybrid. This may mean that the authentication is implemented at the gateway. zorrobyte#5330 suspects the rumored dragonpilot approach may be taking advantage of this and bypassing the gateway.](https://discord.com/channels/469524606043160576/905950538816978974/939392177144999967)
* [MBrownies#7412 says IceyJ#0001, who was going to help try to capture a relevant firmware dump together, has gone MIA.](https://discord.com/channels/469524606043160576/905950538816978974/942146323908550687)
* [wocsor#0313 says that a rack replacement on a Rav4 Prime requires re-keying anyway so maybe the communication here is authenticated anyway. Nevermind.](https://discord.com/channels/469524606043160576/905950538816978974/943268332436590602)
* [IceyJ#0001 returns. He's just been busy with life. Time may be found next weekend.](https://discord.com/channels/469524606043160576/905950538816978974/943733084552044625)
* [zorrobyte#5330 mentions that the key may be able to be force written. This probably means capture without having to swap cameras or something.](https://discord.com/channels/469524606043160576/905950538816978974/943519475129520128)
* [Mutley#1114 re-appears. Will post all info they gathered like key updating, xml, and so on. Asks IceyJ#0001
 and MBrownies#7412 to do some logging. Asks if there are FW updates. ](https://discord.com/channels/469524606043160576/905950538816978974/944004532491395082)
* [An update is available for "back over protection" and it may be worth capturing.](https://discord.com/channels/469524606043160576/905950538816978974/944015246828371998)
* Massive Updates on 2022-02-02. Lots of progress all on one day.
* [zorrobyte#5330 work on LTA for existing TSS2 vehicles merited a look again at LTA as used on the Rav4 Prime. It doesn't look like it's secured with ECU Security Key! There's no crazy high-entropy checksum. How interesting. This may be a pathway to getting working Latitude or Steering. No work was done for long though.](https://discord.com/channels/469524606043160576/905950538816978974/945800149819621416)
* [In parallel, Mutley#1114 discovered and was able to download the CUW file for a camera update of the 2022 Tundra as the Tundra currently has a recall for the camera due to some issue with the camera causing the parking brake to come on. Unfortunately, the CUW file appears to be obfuscated, at least the binary part. De-obfuscation may still be needed to discover how the signing is done though among other interesting reverse-engineered information. The CUW firmware update for the camera itself is about 34MB.](https://discord.com/channels/469524606043160576/905950538816978974/945892489074712596)
* [Unfortunately, it looks like the obfuscation also applies to the firmware when intercepted over the CAN as well. The camera firmware even though it may be downloaded, may be a dead end.](https://discord.com/channels/469524606043160576/905950538816978974/946165610226790441)
* [MBrownies#7412 doesn't think the LTA command that checks out is at 0x191 on the Prime though. ](https://discord.com/channels/469524606043160576/905950538816978974/947239543839539250)
* [@nelsonjchen meets up with matty#8553 to try some stuff. They were not able to disable enough checks in OP to the point that LTA steering mode was attempted. Maybe they'll meet up again. Stock long passthrough appears to work though if we wanted. That means we can probably just focus on lateral and not worry too much about long for now.](https://discord.com/channels/469524606043160576/905950538816978974/947324116275453983)

### March 2022

* [aka#2674 reappears again with an offer to Willem of Comma.ai if he visits San Diego sometime to look at his Rav4 Prime.](https://discord.com/channels/469524606043160576/905950538816978974/958039139884859432)
* [share-and-enjoy#7186 confirms that the 2022 Rav4 Prime still has a Denso camera. Note that is not to say a Continental Camera may not have Security Key but a security key version of a Continental Camera was seen on a New Zealand Yaris GR.](https://discord.com/channels/469524606043160576/905950538816978974/958121480401588284)
* [@nelsonjchen is too busy with work to try the LTA thing and doesn't believe Toyota would leave a gaping hole like that open.](https://discord.com/channels/469524606043160576/905950538816978974/958192169900978266)

### April 2022

* "[new project ... Rav4 prime EPS](https://twitter.com/gregjhogan/status/1511038040101195779/photo/1)" - Greg J Hogan of comma.ai who is experienced with firmware analysis
* ["Still alive after surgery :)"](https://twitter.com/gregjhogan/status/1512171907608576013) - Greg J Hogan of comma.ai takes apart an EPS.
* ["[ryleymcc#4808] would ship a free TI to anyone who can use it to work around this ECU security [key] problem."](https://github.com/commaai/openpilot/discussions/19932#discussioncomment-2577462)
  * note: it looks like comma deleted this post, see above's "NOTE: comma.ai strongly disapproves of ryleymcc#4808's work and operations, citing serious safety concerns."
* [(RP Discord) wocsor#0313 notes that the MCU on the Rav4 Prime EPS Greg posted appears to be off the shelf and purchasable on DigiKey. However, there may be on-chip security that may need to be defeated and he was unable to locate a datasheet for it so far.](https://discord.com/channels/660951518014341124/744908622013661204/964894619831795805)
* Huge news. [TheReaper#0283 has dumped a Yaris Engine ECU as part of their tuning effort.](https://discord.com/channels/469524606043160576/905950538816978974/966235887417573447). @nelsonjchen reached out to a few technical fellows on the spreadsheet. If you're a technical fellow, and are interested, please reach out.

### May 2022

* No progress on looking at the Yaris Engine ECU.
* [geohot has mentioned that if a Lexus with the system were bought for comma.ai, it would be cracked or given back to the community if it isn't cracked in 12 weeks.](https://discord.com/channels/469524606043160576/954493346250887168/973743822787993640)

### June 2022

* [The 2023 Corolla has been announced with TSS 3.0 support which may also include adding security key. This may or may not add security key to the Corolla. This might be visible in TechInfo later this summer as 2023 Corollas arrive.](https://pressroom.toyota.com/toyota-boosts-2023-corolla-with-four-new-hybrid-models-awd-new-multimedia-and-safety-tech-and-freshened-styling/)
* [(RP Discord) The Toyota Sienna Auto-MAAS self driving platform has ECU Security Key on the front camera as well. Of course, no one is going to run OP on that but it's funny to know. It also appears to have a Continental Camera and Radar for PCS.](https://discord.com/channels/660951518014341124/744908622013661204/982781901276340314)
* [The bz4x (and likely its sister the Subaru Solterra) are looked up to have ECU Security Key as well](https://discord.com/channels/469524606043160576/524327905937850394/982801080893198387)
* [geohot produces/announces "Vote for Toyota Security", a more direct way to vote for comma to do Toyota Security. 500 votes of $100 each. Once it reaches the goal and if comma can't accomplish the crack, the money will be refunded.](https://discord.com/channels/469524606043160576/524572601826410498/984592766757658635)
  * https://www.reddit.com/r/Comma_ai/comments/v8v4jf/vote_for_toyota_security_comma_shop/
  * https://comma.ai/shop/products/vote
  * ![image](https://user-images.githubusercontent.com/5363/173100637-34fc20a3-c3fe-435c-931b-e1830ae5a00e.png)
* [Le_potato#1107 tries their hand at looking at the key stuff after some success cracking VW checksums. Seems to be somewhat in tune with car hacking and some of the firmware dumps out there. Le_potato#1107 Looking for a firmware dump file.](https://discord.com/channels/469524606043160576/905950538816978974/989654788230742016)
* Le_potato#1107 has shared the other half of the Yaris GR ECU out there. If you're a technical fellow, and are interested, please reach out.

### July 2022

* [Comma Vote reaches 42 votes, also known as the answer to life, the universe, and everything.](https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=0)
* [Erich#4634 discovers that bulk votes are discounted. Comma/Geohot are amused and replies they will honor the unintentional bulk vote discount. ](https://discord.com/channels/469524606043160576/905950538816978974/997269767742308432)
  * ![unknown](https://user-images.githubusercontent.com/5363/179237984-50137dd3-030e-4085-a396-5e2383348b41.png)
* The bulk vote party spreadsheet is launched for bulk votes contingent on some criteria: https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=1958149470
  * A new counter/badge is produced along-side as well
  * [![](https://shields.io/endpoint?url=https%3A%2F%2Fcellshield.info%2Fgs%3FspreadSheetId%3D1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM%26cellRange%3DBulkVoteCount)](https://docs.google.com/spreadsheets/d/1GOeN2ph9JLvOlwStZso988YPT-lILl7yZqFW8UPCFZM/edit#gid=0&range=BulkVoteCount)[^2]
* [geohot: Bulk votes can be bought in blocks of 10.](https://discord.com/channels/469524606043160576/905950538816978974/998719121644601394)
* [`CARS.md`](https://github.com/commaai/openpilot/blob/a009723513329921aafa6902ce320c3cc537729b/docs/CARS.md#toyota-security), an intermediate source file behind https://comma.ai/vehicles or the vehicle compatibility list on comma's site, is updated with a list of Toyota Security Key vehicles. It has not been pushed to comma's site yet as of July 27, but eventually will.
* Toyota posts a [video](https://www.youtube.com/watch?v=8pNwnX6hpE8) about TSS 3.0. The video description mentions "23 Corolla, 23 Corolla Hatch, 23 Corolla Cross, 23 GR Corolla, 23 Crown, 23 bZ4X". The bZ4X and the Corolla Cross are known released vehicles with Security Key. The others are unknown and as of July 27, 2022, not on TechInfo yet for confirmation.
* [Some discussion about how the system works along with a description from AUTOSAR about how a system would work](https://discord.com/channels/469524606043160576/905950538816978974/1002125130035642418)

### August 2022

* [Thinkpad4by3#7568 has a great explanation of why TSK is not encryption.](https://discord.com/channels/469524606043160576/905950538816978974/1012390757832855553)
* [stevenkoh08#8535 in Singapore asks about the 2022 Toyota Noah. It is likely TSS3 and wonders how to check. stevenkoh08#8535 was a Toyota tech in the past. Looking up repair manuals in a non-NA, non-EU vehicle seems to be a bit of a pain and info might be JP only.](https://discord.com/channels/469524606043160576/524327905937850394/1012963545564069888)
* ["no one knows! 😦. without any real teardown of the architecture or setup, there's no telling what a TSK OP setup would need to look like."](https://discord.com/channels/469524606043160576/524327905937850394/1013241055434518619)
* [The 2023 Camry Hybrid with TSS2.5 does not appear to have Toyota Security Key. Still unknown for 2023 Corolla with TSS3 though.](https://discord.com/channels/469524606043160576/905950538816978974/1013928544319066173)
* ["as soon as we hit 500, we'll buy a rav4 prime
thinking it'll actually be pretty easy to crack, apparently some of the ECU tuning people already have" "if the base model corolla has toyota security, we'll buy one"
" - geohot . a note is also dropped by adeeb about the popularity of the Corolla Cross](https://discord.com/channels/469524606043160576/905950538816978974/1014944026484547706)
* ["oh fine. if we get 300 votes by the end of next week, we'll buy a corolla cross." - geohot](https://discord.com/channels/469524606043160576/905950538816978974/1014962017645371542)
  * Probably unrealistic by next week, but just noting this here.

### September 2022

* [u/Raskinulas posts on the /r/comma_ai subreddit about wanting to support a T/LSS3 vehicle with a Torque Interceptor. Replies are doubts about u/Raskinulas's capabilities but u/Raskinulas claims to have resources and is referred to the torque-interceptor channel in Discord.](https://www.reddit.com/r/Comma_ai/comments/x3926l/does_stock_emergency_evasive_steering_assist_work/)
* ["we will buy a toyota security car when either: a) we get the 500 votes b) security comes to the corolla, prius, or RAV4 " -geohot](https://discord.com/channels/469524606043160576/954493346250887168/1017201649284022334)
* ["there's only one way they are refunded: if we hit vote target and can't crack it.
btw i'd bet against toyota security coming to the 3 cheap cars, the chips to do it are expensive and rare" -geohot](https://discord.com/channels/469524606043160576/954493346250887168/1017207178081337414)
* [The 2023 Corolla is now on Techinfo. No one has seen behind the paywall yet. 🔒 or 🔓 ? 😓 ](https://discord.com/channels/469524606043160576/905950538816978974/1020428115194941470)
* [The 2023 TMC-made/Japan-made Corollas appears to have Security Key. However the TMMMS/US-made ones do not.](https://discord.com/channels/469524606043160576/905950538816978974/1020529259191738479)
* [Examples of pre refresh Corollas show Corolla ICE/gas-only sedans of any trim may be made in the US. Some gas-only sedans, hatchback, and hybrids are made in JP.](https://discord.com/channels/469524606043160576/905950538816978974/1020874972803125268)
* [gregjhogan praises Ghidra for something related to "security access seed/key functions!" Unknown if this is specifically related to Toyota or another manufacturer. What is known though? Comma is tackling "security access seed/key functions!".](https://twitter.com/gregjhogan/status/1571628060310646784?s=20&t=wFK5M5B4RMpEO2hqEJ_LKw)

### October 2022

* [gsmdev posts about their experience with RE'ing Toyota ECUs](https://discord.com/channels/469524606043160576/905950538816978974/1025836706194268210)
  * Me have experience with Toyota reverse engineering and CUW files.
  * On fresh firmwares Toyota have fully change algorithm. On firmwares with SeedKey ; Nonce. They use AES CBC for encryption. And AES CMAC for final check. Inside PC software they convert SeedKey to 128 bit Array. This seed used for encrypt firmware. AES_ECB(BL_KEY, SeedKey, SessionKey)  - Take from bootloader BL_KEY 0x10 bytes inside firmware bootloader region and encrypt via AES_ECB with this key and input data SeedKey. Out from AES will be SessionKey. And this SessionKey used to encryption data with AES_CBC.
  * About NONCE - it used On final stady after writing firmware. Is AES-CMAC of whole firmware update. After checking AES-CMAC bootloader write signature inside firmware region like it correct. If this will be not maked. Firmware will never run after reboot. Module will be allways in bootloader mode.
  * About Compression i have never seen before CUW with compression. If some one have readed fullflash from module with support compressed update. I can help with reversing.
  Also can help with reversing other parts.
* [Remote starters with no key do exist on Toyota Security vehicles.](https://discord.com/channels/469524606043160576/905950538816978974/1029816408491692112)
* [(RP Discord) In which a crew of people work through RE'ing some firmware on an EPS for their VWs.](https://discord.com/channels/660951518014341124/1026931406590447617/1034646246125735987)

### November 2022

* [Willem Melching formerly of comma posts a picture with "Will it Glitch?" with what appears to be a RAV4 Prime EPS board with many probes on Twitter.](https://twitter.com/PD0WM/status/1588553011638374401)
  * [Rav4 Prime EPS board previously seen on Greg Hogan's Twitter](https://twitter.com/gregjhogan/status/1512171907608576013?s=20&t=4UVu_pAgsyNq2wRkg-gh0Q)
* ["Yes! Turns out the Renesas RH850/P1M-E is vulnerable to a similar attack as the RX65... ", cont.](https://twitter.com/PD0WM/status/1588981771974373376)
  * Cite: https://www.collshade.fr/articles/reneshack/rx_glitch_article.html
  * It appears a firmware dump of a relevant Toyota Security Key ECU has been accomplished. It does not meet my criteria for a firmware dump milestone yet as instructions for reproduction are not all present, but the dump does seem to have been accomplished.
* [Willem Melching posts a writeup of how to and what to do to get the firmware dumped.](https://blog.willemmelching.nl/carhacking/2022/11/08/rh850-glitch/)
  * This meets all my criteria for the firmware dump milestone and I am working on collecting and closing the bounty.
* [Greg Hogan posts a screenshot of Ghidra presumably looking at the Rav4 Prime EPS Firmware with some already work done and named functions/fields.](https://twitter.com/gregjhogan/status/1590423198705016832)
* [Sent out "Toyota Security Key Firmware Dump Bounty Gathering Letter"](https://docs.google.com/document/d/15n3A66MxJENAEJtEfhZT34KHWkgmA8-_fM9-FI5jjB8/edit)
* [The new SecOC/Security Key LTA message is discovered to be at `0x131`.](https://discord.com/channels/469524606043160576/905950538816978974/1043144835147767818)
* ["SecOC message parsing, MAC truncated to 28 bits looks like AUTOSAR SecOC profile 3 (JASPAR)"](https://twitter.com/gregjhogan/status/1594607138004815872)
* [/u/imgeohot (geohot, presumably?) "Literally the only "locked out" car is a small minority of Toyota's. We offered votes for sale, but we didn't sell many. It's not a OMG they are locked out, it's why would we care it's like 5 obscure cars. Will solve when it comes to Corolla or Prius.". (not sure if geohot knows or acknowledges TSK has arrived to Japanese-made Corollas yet.) ](https://www.reddit.com/r/Comma_ai/comments/z262yk/comment/ixfb4t3/?utm_source=share&utm_medium=web2x&context=3)
* [vybhavab#6727 puts down the $20 to look up a batch of cars for 2023. The "Toyota Sequoia" is only offered in Hybrid and it has TSK. ](https://discord.com/channels/469524606043160576/1041146821705207818/1046649221467611186)

### December 2022
* ["The SecOC implementation is purely software based and the keys are sitting in RAM. Just need to find a convenient way to get them out." - Melching](https://twitter.com/PD0WM/status/1599776675423666176)
  * [This is in contrast to geohot claiming that the implementation requires rare chips. All to say, to quote geohot too, if you want to know the truth, you have to hack on it.](https://discord.com/channels/469524606043160576/954493346250887168/1017207178081337414)
* [Geohot asked about producing a Flexray Harness: **Yea, same as Toyota Security, but harder**. If a major car platform switches to flexray that’s probably the only way we’ll do it, but afaik flexray is dying. we support CAN-FD](https://twitter.com/realGeorgeHotz/status/1608638713067892736)
* [adeeb: "23 corolla has secoc?"](https://discord.com/channels/469524606043160576/954493346250887168/1060285053273391164)

### January 2023

* ["So is looking in there now and unfortunately the procedure for mounting the front camera includes a step 5 that instructs you to update the ecu security key 😒 [for Toyota Aygo X]"](https://discord.com/channels/469524606043160576/524327905937850394/1060727691344629790)
* [A comma_ai Twitter Space occured](https://tweetdeck.twitter.com/i/spaces/1gqGvyBPQkaKB/peek) where Comma's Greg talked about TSK for ~10 minutes. Unfortunately, there are no recordings but some [recollections](https://discord.com/channels/469524606043160576/905950538816978974/1060769430864400415).
  * "i think greg said reflashing the ecu to disable security might happen first less desirable and clean"
  * "i asked if secured corolla/prius would mean comma would take action before the vote quota was met. george didn't seem to care too much and that the votes mattered more."
  * "oh, greg mentioned the eps they bought didnt look like it was ever installed in a car lol"
* [$480 of the FW Dumping Bounty sent to Willem Melching. Unfortunately, this was less than half of the promised bounty for a firmware dump.](https://discord.com/channels/469524606043160576/905950538816978974/1061400929531863110). [Ko-Fi Link](https://ko-fi.com/home/coffeeshop?txid=e84e7aa3-f643-4f75-a83e-81331aeba142&mode=public&img=ogiboughtsomeone)
* ["Replace your EPS with one that has never been in a car and the key used for SecOC MAC generation will be 0x11111111111111111111111111111111 openpilot could work as long as you don't re-key, but stock system will not 🤣" -gregjhogan](https://twitter.com/gregjhogan/status/1613011165189410816)
* [2023 Prius (Standard) has Security Key](https://discord.com/channels/469524606043160576/905950538816978974/1062756940524040202)
* [Someone(s) volunteers to try to replace their EPS with a out of the box un-unkey'd EPS to get OP going. Of course, talk is cheap on Twitter and no one can blame that someone if they backout due to cold feet but if it's serious.....](https://twitter.com/sheldonroth22/status/1613032236386848769?s=20&t=rKv-kcR_tb5Vod_5X7pR4w)
  * The message counterpart for that offer on Discord seems to not be there now.
* [The 2023 Corolla Hybrid sold in Brazil still seems to be using Denso and does not have Security Key](https://github.com/commaai/openpilot/pull/26943)

### February 2023

* [ salem#4009: Sienna 2021, geohot: "i hear this" ](https://discord.com/channels/469524606043160576/954493346250887168/1079946460466008095)
* [2023 Lexus RX Has Security Key](https://discord.com/channels/469524606043160576/524327905937850394/1080298999954800682)
* [2022+ Lexus LX Has Security Key](https://discord.com/channels/469524606043160576/524327905937850394/1080929136429781032)

### March 2023

* [Shane from comma announces a $500 bounty for the 2023 Corolla, 2023 Corolla Hybrid, and 2023 Prius. $500 for a working port merged.](https://discord.com/channels/469524606043160576/954493346250887168/1082390596544639086)
* [A discussion about security key with comma comes up](https://discord.com/channels/469524606043160576/954493346250887168/1085045409396826112)
  * [comma believes there are many supportable cars still](https://discord.com/channels/469524606043160576/954493346250887168/1084934027326275694)
  * [comma understanding, Rav4 ICE/Hybrid LTA but no TSK, Corolla may be like Rav4 (no ack of JP-made corollas having TSK), Prius: secOC](https://discord.com/channels/469524606043160576/954493346250887168/1084949761683095713)
* [The 2023 Lexus ES has security key from looking at the CAN traffic (Retropilot Discord)](https://discord.com/channels/660951518014341124/744908622013661204/1090685795230290013)
* [zorrobyte thinks that it's possible to intercept the camera and control things like Ford. It's very late, I doubt he remembers the Toyota architecture and may be projecting. (OP Community Discord)](https://discord.com/channels/771493367246094347/771493367779295304/1092702824313409536)
* [An "emergency start" tool is being sold that organized theft rings can use to hijack and steal Toyota Smart Key system cars such as a Rav4 with just prying access to the headlights. ECU Security Key is described as a recommended response to this.](https://kentindell.github.io/2023/04/03/can-injection/ )
  * Posted in #toyota-security here https://discord.com/channels/469524606043160576/905950538816978974/1092978466720325672
  * Posted in #toyota on RP Discord: https://discord.com/channels/660951518014341124/744908622013661204/1092883580365062297
  * A discussion on Hacker news (some curmudgeon, but interesting nevertheless): https://news.ycombinator.com/item?id=35452963#35458481
* [kylekulhanek#2725 offers up their new 2023 JP-built Corolla Hybrid for testing if it has ECU Security Key or not. However, it seems Toyota has changed the connectors. This one has 16 "pins" (not all populated), compared to the older 12 "pin" connector.](https://discord.com/channels/469524606043160576/524327905937850394/1093327458050244676)
  * ![image](https://user-images.githubusercontent.com/5363/230242077-d103e98c-8aea-4523-a3a5-1b98070f1978.png)
* [Hamoud#4585 range-tested the shop and discovered comma actually set a quantity of 500 .
trick is, do 1000 quantity for vote, and just subtract the max quantity from 500.](https://discord.com/channels/469524606043160576/905950538816978974/1094047733951770674)
* [oremaxis#0107 notes the connector is noted to be physically identical to the harness plug used for Subaru vehicles. oremaxis#0107 physically tests it, but does not start up the (JP?) "Prius MXWH65-AHXHB" (roughly equivalent to a non-PHEV Prius w/e AWD in USDM)  since the pinout is different with a Mr. One Subaru harness. ](https://discord.com/channels/469524606043160576/905950538816978974/1094577635784413286)
  * ![image6](https://user-images.githubusercontent.com/5363/230780056-f050bf8b-aafa-41eb-9e8f-ee3e5f540895.png)
* [A 2023 Tundra was hooked up to a C2 and confirmed to have TSK/SecOC.](https://github.com/commaai/openpilot/issues/27869#issuecomment-1504046497)

### April 2023

* [@nelsonjchen asks u/LordKing64, a reddit user who produces spreadsheets for those looking to hunt down extremely desirable Toyotas to run a scrape against the ICE 2023 Toyota Corolla to see what percentage of ICE corollas are Japanese-made, which get locked up with TSK.](https://discord.com/channels/469524606043160576/905950538816978974/1097790378528215101)
  * It's a snapshot, assuming that it is generalizable for the ICE Corolla through the rest of the model year.
  * https://docs.google.com/spreadsheets/d/15FaeZggrsoSizcqARb-eJXpbLFqoYUVtk6s_qFFwSXk/edit#gid=0
  * About 1% of ICE Toyotas in the US are produced in Japan across all trims.
  * Note: To date, no one has attempted to port OP to the 2023 ICE US-made Corolla.
* More scrapes from /u/LordKing64 produces this [spreadsheet of 2023 Corolla origins. ](https://docs.google.com/spreadsheets/d/10cUUi29vIGUmBLC3ZhPRP8AfEHiaxwB9hinsNmb36CE/edit#gid=0). About a quarter of Corollas (not including GR, have TSK on them).
  * ![image](https://user-images.githubusercontent.com/5363/234712559-59527772-a60d-4e20-b382-348bf0a3b4d8.png)
* Oof, even more 2023 ICE JP Corollas
  * ![US_2023_Corolla_Toyota_Security_Key_Distribution_from_a_sample_scrape_suspected_we_still_need_a_harness_to_confirm _1](https://user-images.githubusercontent.com/5363/235087019-008b3b4e-592e-40bf-82e7-eeca205da908.png)

### May 2023

* [The 2023 US Corolla does have a different connector.](https://discord.com/channels/469524606043160576/524327905937850394/1103425854727524362)
* [Saeed Almansoori#9530 says "Congratulations comma.ai, 4 new cars will be included in OpenPilot toyota LC300 2023 toyota sequoia 2023 toyota tundra 2023 Lexus LX600 2023". A baffling comment is made in #toyota-lexus channel. Three of these vehicles are known to have TSK in the US market.](https://discord.com/channels/469524606043160576/524327905937850394/1107239972261601332)

### June 2023

* [Comma staffer vanillagorilla is looking to build a B harness for Toyota that some newer Toyotas such as the Prius or Corolla may have. Looking for a tester.](https://discord.com/channels/469524606043160576/524327905937850394/1115093142962704424)
  * GH Issue: https://github.com/commaai/openpilot/issues/28402
* [circulartofu bought a EPS ECU for an RX to try and dump it for more torque. While this isn't for TSK, this is someone else trying to dump an EPS.](https://discord.com/channels/469524606043160576/664566220086837273/1119155823055220777)

### July 2023

* ["When Geo was hosting the VC last week I brought up the fact that the new Prius has TSK and he wasn't aware of that, so maybe they'll look into getting a 2023/2024 Prius and start taking a crack at it. Cause Alex \[alexm (on Discord)\] even said they need a new Prius anyways since their old one is worn out." (SP) ](https://discord.com/channels/880416502577266699/881763752943435807/1133560878722191421)
* [The Grand Highlander and Grand Highlander Hybrid appear to have Toyota Security Key. Thanks to rap_rep_291 on Discord.](
https://discord.com/channels/469524606043160576/905950538816978974/1134950311719600279)
* [Users in #toyota-security discuss getting keys from dealerships. The aura is that dealership techs know less than us and it's just an annoying thing to do afterwards.](https://discord.com/channels/469524606043160576/905950538816978974/1135581504316129290)

### August 2023

* comma.ai has its periodic social and product convention "[comma_con](https://web.archive.org/web/20230807020817/https://commacon.splashthat.com/)" to announce new products, meet and greet contributors and users, and talk about the future.
  * [comma ai | Shipping github.com/commaai/openpilot | Adeeb Shihadeh | COMMA_CON talks | CPO](https://youtu.be/18CjH41VXn4?t=1444)

    ```
    [23:49.760 --> 23:52.360]  \[Audience Question\] Which car brands are the easiest to support
    [23:52.360 --> 23:53.360]  and the hardest to support?
    [23:53.360 --> 23:55.600]  \<cut\>
    [23:55.600 --> 23:56.760]  \<cut\>
    [23:59.760 --> 24:03.360]  Adeeb: So easiest to support, this is really changing now, actually.
    [24:03.360 --> 24:06.360]  The software platforms and the cars, at least for the ADAS,
    [24:06.360 --> 24:09.360]  were pretty stable for about like three, four years.
    [24:09.360 --> 24:10.760]  And we did a lot of this initial work
    [24:10.760 --> 24:12.360]  maybe three, four years ago.
    [24:12.360 --> 24:13.760]  And now we're in this cycle where
    [24:13.760 --> 24:15.360]  Honda, Toyota, Honda, Toyota, Honda,
    [24:15.360 --> 24:18.160]  we're in this cycle where Honda, Toyota, Honda, a lot of them
    [24:18.160 --> 24:21.080]  are changing their platforms right at the same time.
    [24:21.080 --> 24:23.720]  So that's the hard part right now,
    [24:23.720 --> 24:25.600]  is we're getting this influx that
    [24:25.600 --> 24:27.960]  are all different right now.
    [24:27.960 --> 24:31.400]  The hardest ones now are the ones that implement the Autosar
    [24:31.400 --> 24:33.160]  secure onboard communication.
    [24:33.160 --> 24:34.560]  We haven't spent much time on it,
    [24:34.560 --> 24:36.320]  but that'll be a little bit of a project.
    [24:36.320 --> 24:39.600]  It just adds more overhead to porting a car.
    ```
  * [Jason Young, a prominent not-comma.ai openpilot community contributor, discusses SecOC as a **bad** thing to see when attempting to port OP to a new vehicle.](https://youtu.be/KcfzEHB6ms4?t=221)
* [The Toyota B Harness seen in the 2023 Corolla and the 2023 Prius go on sale in comma's shop after a tester was located.](https://github.com/commaai/openpilot/issues/28402)
* [rap_rep_291 on Discord discovers that Vector's (A popular CAN Bus Analyzer and debugging tool) tooling may have SecOC "OEM Security Addons" "free of charge" for some OEMs. Toyota is not mentioned specifically though. Vector stuff is $20k though.](https://discord.com/channels/469524606043160576/905950538816978974/1137507914525970615)
* [The Lexus UX 2023 2023 are looked up to not have Security Key.](https://discord.com/channels/469524606043160576/524327905937850394/1141095773346472019)
* [oremaxis is trying to hook up the Japanese 2023 Prius with the current comma B Harness. There are missing connections and some issues with the harness relays.](https://discord.com/channels/469524606043160576/905950538816978974/1144175305787981834)
* [.malachor reports that Toyota is moving to GTS+ away from TechInfo and that there's _some_ sort of capture or key stuff possibly going on with the newer platform as well.](https://discord.com/channels/469524606043160576/905950538816978974/1145575288076521543)
* [Toyota B Harness updated with more wires needed/as seen on Prius 2023](https://discord.com/channels/469524606043160576/905950538816978974/1145880152560115782)

### September 2023

* [ celeryferrari on discord dumps a bunch of PDFs of the ECU replacement for the forward camera for Lexuses. Notably, the 2024 Lexus ES doesn't have replace ECU Security Key as a procedure](https://discord.com/channels/469524606043160576/1155185322473300010)
  * [Question follow up to original ES reporter stupefacient on Retropilot](https://discord.com/channels/660951518014341124/744908622013661204/1155212167927320616)

### October 2023

* geohot
  * ["until the votes are bought [for tsk], i don't care about it"](https://discord.com/channels/469524606043160576/819046761287909446/1161370683553624157)
  * ["i care so little about tsk until the votes are sold](https://discord.com/channels/469524606043160576/905950538816978974/1161375506579595284)
* [A lexus tuning scene user comes on and asks about the status. No news, but some interest from adjacent fields.](https://discord.com/channels/469524606043160576/524327905937850394/1165408803987132436)
* [Apparently there was a firmware update / recall for cameras Corolla and Corolla HV, Corolla Hatchback, Corolla Cross, BZ4X](https://discord.com/channels/469524606043160576/905950538816978974/1170097413172756544)
  * https://static.nhtsa.gov/odi/tsbs/2023/MC-10242520-9999.pdf

### November 2023

* [Range Check Trick to check vote count no longer works](https://discord.com/channels/469524606043160576/905950538816978974/1172535775330578523)
* [A small discussion on that mentions 2023 Toyotas such as a bz4x and 2023 Sienna known to have TSK can have their immobilizers changed by a non-Toyota tool. (OPC Discord)](https://discord.com/channels/771493367246094347/771493367779295304/1173483333934645339)
  * [A later discussion comma Discord establishes this as not as big a deal. Adding a key with a key already present is easy.](https://discord.com/channels/469524606043160576/905950538816978974/1178817755760304230)
* Range trick to check votes works again.
* [VineTimeLive#2651 paid $25 and looked up a bunch of models after Toyota's paywall. Summary below.](https://discord.com/channels/469524606043160576/524327905937850394/1176372862840479825)
  * Highlander 2024, even though it still has TSS 2.5, got TSK . Not unexpected for it being rather oddly the most change prone.
  * The 2024 Rav4 still does not have TSK.
  * 2024 Lexus TX, has TSK, not big surprise
  * There is no longer a differentiation between JP and US 2024 Corollas for TSK.  *All* 2024 Corollas have TSK.
  * The 2023 ES and 2024 ES does not have TSK, contrary to what others may have reported.
* [A small discussion on differences between Toyota Dealership and independent shop access re: TSK and Techstream](https://discord.com/channels/469524606043160576/905950538816978974/1177567834688196638)
  * "The local branches don't have the data. Any dealer that wants to swap  a secured ECU for repairs has to login through Techstream to get the one specific key for the ECU he is installing at that time. Third party shops have to do the same but they don't even get Techstream Global access. They get case-by-case access if Toyota approves it. (E.g. parts number matching and so forth)"
* [A post with a sample of an exchange between Techstream and Toyota servers.](https://discord.com/channels/469524606043160576/905950538816978974/1178220020086616156)
* ["interesting how european ecu security key can do offline key writing"](https://discord.com/channels/469524606043160576/905950538816978974/1178723776146448444)

### December 2023

* [jakethesnake420420 on Discord believes they see a pattern in the checksum?](https://discord.com/channels/469524606043160576/905950538816978974/1180247525156987000)
* [this guy's adventure is interesting abeit unfulfilled, to try to RE and hack their tundra instrument cluster](https://discord.com/channels/469524606043160576/905950538816978974/1184889844149780591)
  * https://www.reddit.com/r/embedded/comments/ystc0l/automotive_mcu_instrument_cluster_firmware/ and check user's posts.

### January 2024

* Added more vehicles:
  * 2024+ Lexus TX (Speculated from TechInfo lookup)
  * 2024+ Lexus GX (Speculated from TechInfo lookup)
  * 2024+ Tacoma (Speculated from TechInfo lookup)
  * 2024+ Mirai (Speculated from TechInfo lookup)
* Q: I’ll tell my friends, can we spend marketing budget on new Toyota/lexus ecu cracking? :kekw: geohot: no, buy votes
   * https://discord.com/channels/469524606043160576/954493346250887168/1197701819686715462
* [Willem: "We got code execution in the bootloader over CAN! Still a few issues to work out though, the main application stops working after a few seconds now. EPS part # is 89650-42370, whole steering rack is 44250-42310. 2021+ Rav4 Prime." ](https://twitter.com/PD0WM/status/1750253508530483699)
  * [Greg: Can anyone help find a Rav4 prime power steering motor from a wrecked vehicle? Some promising things have been found!  I want one that was in a car so it has real keys, and something that we have no fear of bricking or physically destroying.](https://twitter.com/gregjhogan/status/1750214610328969552)
  * [Greg: FYI, this means a way to dump the keys over CAN has been found](https://discord.com/channels/469524606043160576/905950538816978974/1200071382210465872)
* [geohot asks: What's the most popular car with Toyota security?](https://discord.com/channels/469524606043160576/954493346250887168/1200226940276195338)
  * [After looking at Toyota's year end sales reports, @nelsonjchen replies with "the Tundra/Sequoia"](https://discord.com/channels/469524606043160576/954493346250887168/1200296188092616714)
  * Source Spreadsheet: https://docs.google.com/spreadsheets/d/1CWUmOk4rFPWVNqDoz02tPQxp6SLbJsedYQ1fjv6oXAI/edit#gid=0
* [**A draft pull request to support the 2021 RAV4 Prime is made. It is very early and has shortcomings.**](https://github.com/commaai/openpilot/pull/31179)
  * [It does not have code to dump the keys. Willem is worried it could brick the EPS and it is undertested](https://discord.com/channels/469524606043160576/905950538816978974/1200180041028489306)
  * [It does have the the code to calculate new Message Authentication Codes (MACs) for the SecOC messages.](https://github.com/commaai/openpilot/pull/31179/files#diff-8d263c776436c5ff7ccd6f4f3a0918a5d7fb4167c1c6054013883c5723ee295dR9-R36)
  * [Notably, if merged, comma is currently not yet comfortable adding it to the supported cars list.](https://github.com/commaai/openpilot/pull/31179#issuecomment-1912575990)

### February 2024

* "I’m working on blog post. Will post that together with the script.   (UPDATE: Blog post in March 1)

   The risk is not super high, but it’s very inconvenient if the rack needs to be replaced. In the meantime I’ve tested it on a second rack pulled from a crashed vehicle, and it worked fine." - Willem
   * https://discord.com/channels/469524606043160576/905950538816978974/1205056507973214208
* Comma staffer Shane mentions that comma has determined the Corolla radar to be CAN-FD. While not TSK related, there is info that comma has discovered and not released yet.
  * https://discord.com/channels/469524606043160576/1194100053879558225/1205747241718124544


### March 2024

* [Major Update from former comma staffer Willem Melching]():
  * > New blog post is out! Extracting the SecOC keys used for securing the CAN Bus on the 2021+ RAV4 Prime. https://icanhack.nl/blog/secoc-key-extraction/
    >
    > Research started all the way in 2022, but took many evenings of reverse engineering to get code execution.
    >
    > PoC: https://github.com/I-CAN-hack/secoc
  * > * Extracted the firmware from an ECU, using Fault Injection to bypass the locked debug port.
    > * Reverse engineered the application code, to understand how SecOC was
        implemented and find the location of the keys in RAM.
    > * Reverse engineered the bootloader, to understand how the update procedure  works and how we can upload and run shellcode.
    > * We built a shellcode that extracts the keys from RAM and sends them out over CAN, then reboots the device.
  * It is a long read, but it is exactly why this is such a hard problem and there are some serious hurdles to overcome when it comes to extracting the keys.
  * An incomplete exerpts of some other information:
    * There is a way to extract the SecOC key from the RAV4 Prime without disassembly.
    * During the construction of the payload, a secret key must have been extracted from the firmware in order to upload code to the EPS, run it, and extract the key. This isn't correct secure design but it lets third parties like comma.ai and I-CAN-hack to extract the key by uploading temporary code to the EPS to extract the key.
    * By not using the "Hardware Security Module" in the firmware, the key can be extracted from memory. Newer cars may use the HSM, which hides the key from memory, and getting the key out from those is an unsolved problem. *What* are the newer cars is unclear, but the 2023 Corolla Cross they looked at was using the HSM.
  * Some people are looking to get the key from their Rav4 Prime
* Discord Followups on comma.ai Discord:
* [Willem: "Grab your SecOC key and share a route in #⁠toyota-security and I'll finish the car port for the RAV4 Prime!"](https://discord.com/channels/469524606043160576/954493346250887168/1213580915972776016)
* [There is some discussion on whether it is possible to intercept the key during a re-keying process. (#general)](https://discord.com/channels/469524606043160576/954493346250887168/1213583124894842941)
* [hdoublearp on Discord was able to retrieve their SECOC key with Willem's script.](https://discord.com/channels/469524606043160576/905950538816978974/1215389425291235348)
* [hdoublearp report on his collaboration with Willem](https://discord.com/channels/469524606043160576/905950538816978974/1219399908659036261)
  * "There is some progress on the port, thanks to Willem, lateral is working. Still some missing safety features, but the initial issues with the Prime’s new PCM messages are sorted out. Willem had to make some changes to account for gearing difference in the Prime compared to other models. I’ve sent my latest feedback and test scenarios to him, and will continue working with him on it.
  * hdoublearp posts a video. It is a video of an assisted lane change on a RAV4 Prime, a feature that does not exist on TSS2 but does in openpilot.

    https://github.com/commaai/openpilot/assets/5363/757c916d-ac08-4384-80b2-0de48664ecd1

* There is still work to figure out some of the new messages.
* [A second RAV4 Prime by @chrispypatt seems to have come online from Willem's work.](https://discord.com/channels/469524606043160576/905950538816978974/1223761559629856929)

### April 2024

* [Spawahh tries to get the tools working on their bz4x. Things are complicated by CAN-FD and other issues. WIP](https://discord.com/channels/469524606043160576/1226559486160801823/1227094607784054864)
* [etc6849 tries to run the key extraction script on their Tundra **from their C2**, but is stopped by the firmware check in the script. Still a hello world! There is some apprehension about bricking, possibly.](https://discord.com/channels/469524606043160576/905950538816978974/1227751587720728647)
* [tranlocquy **bravely** comments out past the firmware check on the SecOC key extraction script and the EPS on their 2021 Sienna survives. And purportedly some sort of key is extracted. After putting in their Sienna's firmware and masquerading as a RAV4 Prime, it appears to work!](https://discord.com/channels/469524606043160576/905950538816978974/1228862172696936552)
  * tranlocquy posts a video of openpilot working on the Sienna.

    https://github.com/commaai/openpilot/assets/5363/53d73339-38be-4e96-aa1e-46f87206025d
  * Willem: ["No way! Didn't expect it to be this easy with the offsets/keys in RAM being in the same place. Checked out the route and dump you sent me, and looks legit!"](https://discord.com/channels/469524606043160576/905950538816978974/1229156739530756186)
* [chaechullee with tranlocquy's guidance manages to dump their keys and get it going on their 2022 Sienna.](https://discord.com/channels/469524606043160576/905950538816978974/1230018621791801445)
* As of this time, longitudinal support is still not present.
* [Tundra will be attempted soon](https://discord.com/channels/469524606043160576/905950538816978974/1230932381876228156)
* [A 4th Sienna key extraction is in progress.](https://discord.com/channels/469524606043160576/905950538816978974/1231193993757327390)
* [Siennas apparently have unsecured longitudinal and it "just works"?!](https://discord.com/channels/469524606043160576/905950538816978974/1232531416730828810)
* [bgill66 tries to dump the key on the Tundra; no success and christmas lights. A restart of the truck clears up the warnings. Some sort of v4 bootloader was encounted.](https://discord.com/channels/469524606043160576/905950538816978974/1233207683482521690)
* [yipstar tries to dump keys on their 2024 toyota highlander, but is unsuccessful; that said, it does seem to execute code.](https://discord.com/channels/469524606043160576/1234274531691069502/1234294969129238599)
  * [Unfortunately, it does not appear the key is inside the "dataflash" and might be inside the HSM](https://discord.com/channels/469524606043160576/1234274531691069502/1234772431344762933)
* [willem: "Hopefully ThisGuy can get the bench setup working [for the tundra eps rack]!"](
https://discord.com/channels/469524606043160576/905950538816978974/1234383264467124227)
* [Longitudinal might actually still be secured on the Sienna. Resume spam might still work, but longitudinal controlled completely by OP isn't](https://discord.com/channels/469524606043160576/905950538816978974/1235791266294530160)

### May 2024

* [Full longitudinal support for the Rav4 Prime (and probably Sienna) is blocked by a lack of understanding of the gas/brake/acc messages. @nelsonjchen suggests the community get good on how to reverse engineer can bus messages. Worry about the signing later.](https://discord.com/channels/469524606043160576/905950538816978974/1237827694175981578)
* [More 2023 Rav4 Primes are known to be working, but there may be some issues with some understandings of the messages.](https://discord.com/channels/469524606043160576/905950538816978974/1238293711918600244)
* [dpan9738 tries to dump their key from a 2022 Corolla Cross but is unsuccessful. Checksum verification error... . Unknown if HSM is in 2022 Corolla Cross.](https://discord.com/channels/469524606043160576/905950538816978974/1239059445682667561)
* [ThisGuy has successfully wired up their C3 to the new and spare Tundra steering rack on their workbench with Willem's help and guidance. While the keys still aren't able to be dumped, there is connectivity and some response.](https://discord.com/channels/469524606043160576/1238938922084597831/1238997445573218364)
* [ianik66 tries the script on the 2021 Venza after commenting out some checks but an invalid key is returned. Some proposals are done for a memory-dump search that, while unsuccessful on the Tundra, might be successful on the Venza in locating the changes in memory location for the key. Other suggestions are made to improve this search as well.](https://discord.com/channels/469524606043160576/905950538816978974/1240410992282959992))
* [chrispypatt and tranlocquy have started a thread to look for the `ACC_CONTROL` equivalent CAN bus message in their Sienna and Rav4 Prime.](https://discord.com/channels/469524606043160576/1241808888282480730/1241809056100782141)
  * This is required for "Full longitudinal support" or openpilot actually being able to control gas and brake beyond only spamming auto-resume for automatic stop and go for stuff like slowdowns, experimental mode, or traffic lights.
* [Existing key dumping script did not work on 2024 Rav4 Prime. nandrews283 is now trying the brute force method and seeing if it would work. A new bootloader is seen and results have not. Unclear comments from willem.](https://discord.com/channels/469524606043160576/905950538816978974/1245899042395783248)
* [Greg and Willem recently spoke at a hardware security conference in Santa Clara, CA about their efforts. A recording is currently not available.](https://hardwear.io/usa-2024/speakers/willem-and-greg.php)

### June 2024

* [The full support for TSK community bounty is canceled in favor of more focused bounties](https://www.reddit.com/r/Comma_ai/comments/1d5r7xr/state_of_toyota_security_key_secoc_and_community/)
* [$5k bounty is confirmed to be locked to Willem with the RAV4 Prime](https://github.com/commaai/openpilot/pull/32661#issuecomment-2156220468)
* [@nelsonjchen helps GON0822 try to dump the key off their 2022 Yaris Hybrid in Japan. GON0822's English isn't great and it's quite a struggle but GON0822 is preservering. Unfortunately, the key is not located at the same memory address as the RAV4/Sienna. Plans are made for a possible brute force trial though more Western users have not had much success.](https://discord.com/channels/469524606043160576/905950538816978974/1251451250331877426)
* [@nelsonjchen misremembers the Venza. Apparently it was bootloader version 2 unlike the RAV4 Prime and Sienna which came out in the same model year. GON0822's Yaris is actually the first bootloader v1 to fail to dump the key.](https://discord.com/channels/469524606043160576/905950538816978974/1252441668372664350)
* [According to thehui, the 2024 Sienna fails with the same error as the 2024 RAV4 Prime](https://discord.com/channels/469524606043160576/905950538816978974/1249192050096738315)
* [The key from GON0822's 2022 Yaris Hybrid is extracted with a brute-force method. However, dropping in the key into the rav4 prime branch doesn't work for unknown reasons with a forced fingerprint.](https://discord.com/channels/469524606043160576/1234274531691069502/1254322986970779660)
* [Fixing the key and using a firmware replaced branch doesn't work on GON0822's Yaris Hybrid. Request for assistance](https://discord.com/channels/469524606043160576/905950538816978974/1256508887146958848)
* [AleSato comes with with a bunch of suggestions and working latitude is now working on GON0822's Yaris Hybrid! It is the first radar controlled vehicle to work.](https://discord.com/channels/469524606043160576/905950538816978974/1256873861979574396)
   [C3 Gon　Yaris-enc.webm](https://github.com/commaai/openpilot/assets/5363/fb611502-0ecb-4555-ac5a-4ac442511d53)
* [Update from Willem on RAV4 Prime port upstreaming: "Regarding the Rav4 prime port, I've been quite busy lately."](https://discord.com/channels/469524606043160576/905950538816978974/1256568186568970263)
* [(Longitudinal Support on SecOC/TSK vehicles) Regarding the ACC message, if I remember correctly it's split up into the existing message and 0x177. They moved the actual acceleration command to 0x177 which has a SecOC MAC.](https://discord.com/channels/469524606043160576/905950538816978974/1256569386781904896)

### July 2024

- [bravo_char has a nice discussion with Willem about SecOC ECUs and that the "Clearance Warning" assembly might be a non-complex ECU to attack for getting the key out. bravo_char is interested in attacking the Tundra Sonar Module as it is only $80 on eBay. Also, Willem says he got a Yaris GR radar, but it is BGA mounted so dumping it was never attempted. ](https://discord.com/channels/469524606043160576/905950538816978974/1263121042885443624)
- [anrum, a 2023 Rav4 Prime user, announces a porting effort of support to Frogpilot](https://discord.com/channels/469524606043160576/905950538816978974/1264322468160733335)
  - https://github.com/FrogAi/FrogPilot?tab=readme-ov-file#discord
  - https://discord.com/channels/1137853399715549214/1137905508217540699/1264113031365787700 (Frogpilot Discord)
- [Willem & Greg's talk on SecOC is posted. "Hardwear.io USA 2024 : My Car, My Keys: Obtaining CAN Bus SecOC Signing Keys - Willem & Greg"](https://www.youtube.com/watch?v=8958gH3KD3Y)
- [A discussion with Willem on why intercepting the key from a key updating process may be infeasible.](https://discord.com/channels/469524606043160576/905950538816978974/1265284524401754195)
- [anrum announces a successful port of the changes necessary for the 2021-2023 rav4 prime and 2021 sienna to frogpilot](https://discord.com/channels/469524606043160576/905950538816978974/1266255824263708694)
  - [Frogpilot Discord link version](https://discord.com/channels/1137853399715549214/1137905508217540699/1266255306921480202)
- [tranlocguy attempts separating out the sienna hybrid properly in a fork of anrum's frogpilot](https://discord.com/channels/469524606043160576/905950538816978974/1266663937978400809)
- [A small request to some 2022 Sienna owners to send and post firmware versions](https://discord.com/channels/469524606043160576/905950538816978974/1267338201769705503)
- [Some thoughts on part swapping very similar vehicles to rekey a vulnerable part instead, probably just wishful thinking](https://discord.com/channels/469524606043160576/905950538816978974/1267699386218053723)
- [European/Italian 2020 Yaris Hybrid's Key successfully dumped. Unfortunately, the C3X was buggy and needs to be returned. If it wasn't though, it might have worked...](https://discord.com/channels/469524606043160576/905950538816978974/1268704646365581372)

### August 2024

- [A suggestion is made again to try to make a unified patch in a repo for TSK users.](https://discord.com/channels/469524606043160576/905950538816978974/1270120634139283577)
- [Willem, Greg, and Robbe wins the DEFCON Car Hacking Village CTF and with it, a Model 3. (X, formerly known as Twitter)](https://x.com/pd0wm/status/1823030161207349639)
  - `"We did it again!!! We got 1st place in the #defcon32 @CarHackVillage CTF. This year we won a Tesla Model 3, and the whole team has their own Black Badge now 😎. @gregjhogan @robbederks"`
- **META**: [GitHub discussions have been shuttered in favor of all discussion going on at Discord. ](https://discord.com/channels/469524606043160576/954493346250887168/1272595007060054048). Please link users to https://github.com/optskug/docs/ for the latest news/history from here on out. Unfortunately, there's no way to make old GitHub links redirect so this is the best that can be done. The old link, for reference is: https://github.com/commaai/openpilot/discussions/19932
- [gregjhogan clarifies what the first byte of a UDS firmware version is.](https://discord.com/channels/469524606043160576/905950538816978974/1273746993394487376) It's not a bootloader version?
  - "The first byte returned when reading the firmware versions using UDS read data by id isn't part of the version number, it is how many applications are running on the ECU (for example if it has two cores, there may be a separate application running on each core) and it tells you how many you can extract from the rest of the data returned."

### September 2024

- [2023 Sienna confirmed to work](https://discord.com/channels/469524606043160576/905950538816978974/1281348878570094748)
- [there is some rough renewed interest in fork support such as frogpilot/sunnypilot]([https://discord.com/channels/1137853399715549214/1137905508217540699/1282936146526994534](https://discord.com/channels/469524606043160576/905950538816978974/1283091024406908938))
- [A small debate in openpilot Enthusiasts about the comma vote system (OPC). Would we have gotten this far without it?](https://discord.com/channels/771493367246094347/771493367779295304/1283867906937192459)
- [Willem shows up in #toyota-security](https://discord.com/channels/469524606043160576/905950538816978974/1283870093067161721)
  - Asks about TSS3 Toyota Corolla without TSK like the ones made in the USA in 2023. "If somebody makes that port work, I’ll see if I can spend some time on the HSM EPSes. It’s definitely possible to get lateral only on those by just nuking the SecOC checks on the power steering"
  - "If somebody wants to finish the rav4 prime port, feel free to take my code and reopen the PR"
  - "Probably best to start with the panda safety code. It’s all working now, but comma wanted it cleaned up with some config structs like the Chrysler code"
  - "I’m too busy with other projects to work on car ports"
  - "Happy to provide feedback"
-  [Renewed interest from newer driving models being available re-raises the question of merging in support for TSK vehicles into Frogpilot. anrum, the original first porter to Frogpilot reappears. Since the original port, there has sporadic been semi-one-off Sienna and Rav4 fingerprints but nothing unified or upstreamed and numerous disparent HEADs. (FP Discord)]()
-  [Work continues on the Frogpilot TSK support upstreaming.](https://discord.com/channels/1137853399715549214/1137905508217540699/1287467639559422023)
* comma Discord Sept 25 Developer Meeting notes
  * Jason Young (jyoung8607), a prominent non-comma.ai openpilot contributor and VW openpilot saint, is wanting to work on moving forward Willem's RAV4 Prime work to be rebased atop current comma openpilot with Willem's guidance (pd0wm) while he is visiting comma.ai's office in San Diego on vacation.
  * Approved goal by Adeeb is to have release comma openpilot be able to work with the RAV4 Prime *if* the key is provided by the user.
  * SecOC Key extraction is outside of the scope of this work though and will not be included. In other words, plug-and-play is not to be expected. The are open to seeing if/any UI or workflow might come from the community on this.
* Jason opens a new draft pull request superceding Willem's pull request: https://github.com/commaai/openpilot/pull/33654
* Produced a user group list of working vehicles and users on Jason's request: https://docs.google.com/spreadsheets/d/1sprUteWtCVH6nQ6JfsmX0liIJ58H4nAVWxtAdorfW4c/edit?gid=0#gid=0
* [A mainland China/PRC user with a Mainland China-made 2022 Sienna comes into the Frogpilot Discord. They are able to extract the key but for whatever reason, can't write "Params". Will followup with prescribed reset. User really only speaks Mandarin so the Frogpilot Discord Frogbot's thread auto-translation bot is used. (FP Discord)](https://discord.com/channels/1137853399715549214/1289252533654650952/1289401084640493641)
  * Note: They are also using a Mr. One C3 clone since comma doesn't appear to ship to China from their POV for whatever reason. This complicates debugging and upstreaming to comma's branch is impossible for their vehicle.
  * [Got it working with Mr One's C3 Clone! (FP Discord)](https://discord.com/channels/1137853399715549214/1289252533654650952/1289678233633165343)
* [Jason has a test branch out for users to try on a new openpilot base. Users may need to reinstall their key. He is looking for reports of successes and failures.](https://discord.com/channels/469524606043160576/905950538816978974/1290439760267186270)
  * "Ready for testers! I have a test branch for you (not the one in the PR) that forces the fingerprint to RAV4 Prime. This means it should work even if you have a Sienna, or a RAV4 Prime with a different fingerprint."
  * [gon0822 asks about Yaris Hybrid support. Yaris has a Continental Radar. Jason answers they might finish support for that as well this week.](https://discord.com/channels/469524606043160576/905950538816978974/1290457046910763073)


### October 2024

* [share-and-enjoy mentions that Stop and Go is working on their hacked branch off of an old Willem's branch in April 2024. This is baffling as it is not supposed to be working. ACC/Automatic Cruise Control messages are supposed to be signed! HOW?](https://discord.com/channels/469524606043160576/905950538816978974/1291044591138766919)
  * Effort is spent to try to preserve and archive share-and-enjoy's very special and self-hacked copy as the git commit reported up to comma does not appear to have prerequsite or necessary changes.
  * [share-and-enjoy shares their dirty changes and some shocking/amazing discoveries are made](https://discord.com/channels/469524606043160576/905950538816978974/1291457526004453498)
    * "The only thing I can think of, it's possible you were extremely lucky with `openpilotLongitudinalControl` and managed to filter the old message which still has [Stop and Go] relevant control bits, and transparent passthrough the new SecOC message with the actual acceleration command."
    * ["LOL that's exactly what you managed to do" "You accidentally made partial long control work "](https://discord.com/channels/469524606043160576/905950538816978974/1291459549794140182)
    * [The changes are not slated to be merged in but they are at least documented for future follow up work.](https://discord.com/channels/469524606043160576/905950538816978974/1291466235082571877)
    * "Just FYI, yes incode was running the same SnG hack as me from tranlocquy. tranlocquy told me how to do it, and actually did it for incode."
    * **"Now, it does NOT stop at red lights or stop signs, but DOES auto-resume from stop with a lead car."**
* [(Longitudinal Support) Jason posts a PR to document the ACC command to the opendbc repo for SecOC/TSK vehicles. "Toyota: DBC message for SecOC longitudinal control #1337"](https://github.com/commaai/opendbc/pull/1337)
* [Jason restates the current merge goals and milestones, quoted below:](https://discord.com/channels/469524606043160576/905950538816978974/1291077896269467668)
  1. It won't be in dashcam mode, if there's a correctly saved SecOC key, it'll just work
  2. It will require a non-release branch, just like alpha openpilot longitudinal
  3. It won't appear in comma.ai/vehicles or CARS.md
  4. comma will not ship the key retrieval mechanism, you're on your own for that
* [Jason asks for a couple of test route data for automated safety as a prerequisite of getting comma panda (Vehicle Interface) changes relating to safety merged in.](https://discord.com/channels/469524606043160576/905950538816978974/1291215107547861105)
  * [GON0822 volunteers and we capture some with Frogpilot's AI Translation bot doing translation duties (FP Discord)](https://discord.com/channels/1137853399715549214/1291217403157413980)
  * ["For the stock routes, I've got what I need now"](https://discord.com/channels/469524606043160576/905950538816978974/1291456815527231581)
* The first of the RAV4 Prime support PRs is merged into the car support repository.
  * This was done on the first part of a live stream. There was cake. https://youtube.com/live/ayiIi5hxE38?feature=share
  * https://github.com/commaai/openpilot/pull/33654
* [While the RAV4 Prime fingerprint changes are being merged in, the Sienna Fingerprints are *not*. Another call for Sienna owners to provide their fingerprints.](https://discord.com/channels/469524606043160576/905950538816978974/1292480897441857536)
* [Sienna fingerprints / support are merged into opendbc, an openpilot dependency. Will naturally get into openpilot's master branch sooner than later.](https://discord.com/channels/469524606043160576/905950538816978974/1292898908460023901)
* [A small discussion about what happens to the code to support this in OP's release configuration. It won't work except on development branches such as master-ci/master and fails cleanly with a clear error.](https://discord.com/channels/469524606043160576/905950538816978974/1293017524270534656)
* [Some discussion about producing a key-dumping tool that can be run with the Custom Software input for dumping the key.](https://discord.com/channels/469524606043160576/905950538816978974/1293088853359460383)
* [The MY2025 ES300H is one of the few (only so far?) 2025 Lexus vehicles without SecOC/TSK apparently.](https://discord.com/channels/469524606043160576/524327905937850394/1294352198482001972)
* [Alexandre N. Sato, Brazil-SP adds to his own personal fork functionality to dump a SecOC key on a compatible vehicle assuming the vehicle is in the correct state. He does not have a SecOC vehicle and its functionality is purely speculative.](https://discord.com/channels/469524606043160576/905950538816978974/1295082300337553419)
  * [Confirmed working.](https://discord.com/channels/469524606043160576/905950538816978974/1330354854782308363)
* [Longitudinal control is brought up again. "all you people who say you can spell Python and Linux, go add a second copy of the ACC message packer and (for testing) an unconditional transmit allow in Panda for address 0x183 (decimal 387), high chance it'll Just Work" - Jason](https://discord.com/channels/469524606043160576/905950538816978974/1295793229228408923)
* [chrispypatt takes on that offer and gives it a try on their 2021 RAV4 Prime. They are able to successfully block the message but generating longitudinal ACC messages isn't working yet.](https://discord.com/channels/469524606043160576/905950538816978974/1296311472095494195)
* [chrispypatt gets longitudinal control working on their 2021 RAV4 Prime.](https://discord.com/channels/469524606043160576/905950538816978974/1296469627911667713)

  >  Ok so I changed the ACC_CONTROL_2’s ACCEL_CMD to match the ACC_CONTROL’s scaling in the dbc. I just manually edited it for now rather than figuring out how the generation works. I can throw my changes up to my fork tonight.
  >
  >  The good news is it worked 🎉🎉🎉! OP was clearly controlling long. It just doesn’t seem to be fully working. It seemed something was not quite right but I don’t have any experience with OP long so let me know if it is expected when on city streets. Acceleration seemed to not always work, even with no lead car, my rav would not always accelerate up to my set point. Many times I would have to accelerate manually up to the desired speed but then OP would be good about decelerating down for lead cars and stopping at stop lights.
  >
  >  I also noticed at clear and green light stop lights and when cars were a whole block in front of me OP would decelerate.
  >
  >  If I came to a complete stop I always had to hit the gas to get going again. Also rolling up to a red light there was some creep where the car would not come to a complete stop until many times I was in the cross walk.
  >
  >You can see some of these issues in the attached videos.
* [chrispypatt: "The biggest benefit I have seen is coming up on freeway traffic and cars stopped at stoplights deceleration is smooth. With TSS2 it would always wait till last minute and then just slam on the breaks"](https://discord.com/channels/469524606043160576/905950538816978974/1297571813970284627)
* [calvinspark had his Sienna repaired after his wife sideswipes it and the key apparently changed. He was able re-dump it though.](https://discord.com/channels/469524606043160576/524592892627517450/1299143839059021925)
  * [Willem: Every time a rekey operation is done the key changes. I think there is a sonar/parking sensor that has SecOC because it can press the brake when you’re backing up into something.](https://discord.com/channels/469524606043160576/524592892627517450/1299187790860517448)

### November 2024

* [domsz06 and calvinspark are attempting to dump the key from a 2024 Prius. It's not expected to work but they want to try the memory brute force script.](https://discord.com/channels/469524606043160576/905950538816978974/1302185205251182663)
  * [They are running into issues even getting the firmware versions.](https://discord.com/channels/469524606043160576/905950538816978974/1307983214970667018)
  * [Willem - I think the key extract is timing out because of the car being CAN-FD. You need to change a line in the the panda FW to force it back into regular CAN mode for diagnostic communications. See the Bz4x Thread.](https://discord.com/channels/469524606043160576/905950538816978974/1308103144525267016)
    * Bz4X thread: https://discord.com/channels/469524606043160576/1226559486160801823
* [alesatobrazilsp and gon0822 determine that the Yaris Hybrid in Japan uses the same acceleration command seen in other Toyotas by looking in Cabana for the CAN BUS data. (FP Discord)](https://discord.com/channels/1137853399715549214/1291217403157413980/1302269836017008694)
* ["disable radar worked in the conti radar of the japanese Yaris (RADAR_ACC car)"](https://discord.com/channels/469524606043160576/524327905937850394/1305662760381714492)
  * [NOTE: This was not enough to let openpilot control ACC on the Yaris](https://discord.com/channels/469524606043160576/524327905937850394/1328186598344626178)
* [posts pictures of the camera internals for the 2024 Tacoma](https://discord.com/channels/469524606043160576/905950538816978974/1303932394776301589)
* [Jason - "Definitely technically possible to back port the work to openpilot 0.8.13.1" (last version of openpilot that supports the comma two and comma two class of devices.)](https://discord.com/channels/469524606043160576/905950538816978974/1304818543920939070)
* [Re: openpilot long on R4P and Sienna- Jason: "I don't remember and I'm not in a position to refresh myself right now" "But I haven’t had the time to get back to it to resolve the mutations issue or put more thought into the refactor" [of secOC Long]. The secOC Long support is getting a bit stale. ](https://discord.com/channels/469524606043160576/905950538816978974/1309380353261174847)
* [por_por.t helps determine on a trip that the EU 2024 RAV4 Hybrid has TSK from looking at the EU equivalent of TechInfo](https://discord.com/channels/469524606043160576/524327905937850394/1311431355564822630)

### December 2024

* [Users are still working on porting openpilot long, at least to Frogpilot or their own forks/branches for now, in lieu of working tests.](https://discord.com/channels/469524606043160576/905950538816978974/1313523364975083621)
* [dstaley determines that the 2025 US RAV4, unlike the EU 2024 RAV4 Hybrid, does not have TSK from looking at TechInfo](https://discord.com/channels/469524606043160576/524327905937850394/1314137491711856680)
* [Ale and GON0822 continue work on Yaris Latitude upstreaming (FP Discord)](https://discord.com/channels/1137853399715549214/1291217403157413980/1316946374205505638)
  * https://github.com/commaai/opendbc/pull/1578
* [shiver32 confirms that the 2024-2025 Model Year IS 500 does not have ECU Security Key. A lot of interested IS users come on and don't do things but shiver32 pulled through.](https://discord.com/channels/469524606043160576/524327905937850394/1318361110558281728)
* [calvinspark is trying to make a GUI dumping and restoration tool for the key.](https://discord.com/channels/469524606043160576/905950538816978974/1321643758600851506)

### January 2025

* [calvinspark is talking with sunnypilot developers about his GUI dumping and restoration tool along with integration opportunies and concern. As the sunnypilot fork is one that continuously and properly keeps up with comma's codebase much more frequently than frogpilot, sunnypilot has inherited compatibility and with that, some focus on making the UX for TSK/SecOC users is of great interest. (SP Discord)](https://discord.com/channels/880416502577266699/1326432461298860042)
* [sunnyharbin makes a dedicated channel for the quirks and features needed for sunnypilot support of TSK/SecOC Toyotas (SP Discord)](https://discord.com/channels/880416502577266699/1326834259096371211)
* [satireshepherd was looking for the DBC for a 2024 Corolla or similar. They are the first not ex-comma or comma staff but a community member to have looked at the CANFD traffic on a 2024 Corolla. They are using a comma adapter, but on a Raspberry Pi and CAN-FD shield. Unfortunately, they are the first so there's no precedent and just first mover problems ahead but just noting this here for the log.](https://discord.com/channels/469524606043160576/905950538816978974/1328554540534071306)
* [calvinspark creates `optskug/tskm`, a pre-installation GUI extraction/restoration tool for the SecOC key. He is campaigning to have it in various forks and comma openpilot.](https://discord.com/channels/469524606043160576/905950538816978974/1328979290267717673)
  * [The guide is updated to use this manager](https://discord.com/channels/469524606043160576/905950538816978974/1329505463351382056)
* [The keyboard integration suggestion for SecOC into comma openpilot is rejected.](https://github.com/commaai/openpilot/issues/34392)
* [After some discussion, the `/cache` is identified as a place to store the key. It is looking good that comma openpilot may accept the process of restoring the key from this location as a proposal. While a "third-party" non-comma key extractor must still be run, this is a major good QOL change.](https://discord.com/channels/469524606043160576/524594418628558878/1329867134721065011)
  * [The pull request for this change was accepted](https://github.com/commaai/openpilot/pull/34401)
* [crispypatt is continuing to develop longitudinal support and just recently rebased and worked on safety. (SP Discord)](https://discord.com/channels/880416502577266699/1326834259096371211/1329893800658731160)
* [calvinspark notices the shop page for comma votes has been taken down. There has been no statement from comma. Perhaps the inclusion of the Sienna and RAV4 Prime qualified?](https://discord.com/channels/469524606043160576/905950538816978974/1330048270407434300)
  * The final known vote was 115 out of 500 votes sought.
* [satireshepherd is able to dump the memory on their 2024 Corolla's EPS.](https://discord.com/channels/469524606043160576/905950538816978974/1330440541703241789)
* [A discussion breaks out about the status of OP longitudinal control and radar parsing on TSK vehicles.](https://discord.com/channels/469524606043160576/1331823208424542330)
* [.lx93: "I just bought a 2021 GR Yaris and am interested in getting my c3 to work with it. i see https://github.com/optskug/docs?tab=readme-ov-file#-may-be-possible-to-hack-but-hasnt-been-tried its possible but no one has done it yet. i will report back once i get my toyota harness to mess around"](https://discord.com/channels/469524606043160576/905950538816978974/1332610193443520522)
* [Satire_Shepherd: "A quick update so you guys know I havent given up, I couldnt find an eps on its own but I did find a 2023 Japan Corolla steering column that also goes back to the 2019 corolla, I just wanted something with secoc but not too new, I'm hoping to have some progress soon. If I have some good progress ill see if I can register to the comma hack 5 since I live in the San Diego area."](https://discord.com/channels/469524606043160576/905950538816978974/1334700988539469894)
  * There is some confusion that a SecOC vehicle (2023-2024 Corolla) shares the same **EPS** part number as a non-SecOC vehicle (2019-2022 Corolla). A theory is brought up that SecOC security only goes up to the "multiplexer" and that traffic after it may be unsecured. This is a theory and no direct observations have been made yet.
* [A third GR Yaris shows up in the Discord and some discussion is had about dumping happening from the dataflash vs the RAM.](https://discord.com/channels/469524606043160576/905950538816978974/1335710649702940835)
* [Yaris Pull request was reverted as easily it had went in due to test route lacking](https://github.com/commaai/opendbc/pull/1653)
  * ["I will open a new PR. We need the same route with the same curves at the same speed to improve lateral control by torque to be at least equal to PID." - Ale](https://discord.com/channels/1137853399715549214/1291217403157413980/1333110387960447070)

### February 2025

* ["why don't you just wrap the installer? why does the fork even need to know about TSK extraction?". An idea or proposal is made for the community to wrap an installer with an extractor that extracts the key first and then automatically continues installation of a compatible openpilot version for TSK/SecOC.](https://discord.com/channels/469524606043160576/954493346250887168/1336842625373962301)
* ["I think the sweet spot branch for upstream TSK users is `nightly-dev`". A better branch of comma openpilot for initial install is discussed.](https://discord.com/channels/469524606043160576/905950538816978974/1336748446295654410)
  * This change was eventually merged into the guide. https://github.com/optskug/docs/pull/28
* 2401_penitenttangent: "A couple of bZ4X/Soltera owners are looking at replicating Willem's work on an EPS from a bZ4X. The payloads Willem provided work for code execution, but the brute force script was not able to find a key in the RAM dump. They are hoping that by reverse engineering the full firmware we may gain a better understanding of how/where the key is stored.

  We also determined that the pinout for the Toyota B harness is incorrect for our cars. The CAN busses are flipped so the relay ends up on bus 1 instead of bus 0/2. Once the busses are flipped we are able to see the different ECUs and interact with the EPS ECU. I have a feeling the same may be true for all of the TSS3.0 vehicles."
  * https://discord.com/channels/469524606043160576/905950538816978974/1338908891148193903
* [martinolium shows up with a 2023 US Corolla, a specific year and model with TSS3 and with no (?) TSK. Does not have a device, but some discussion is conducted on some preparations.](https://discord.com/channels/469524606043160576/905950538816978974/1340558302945214516)
* [martinolium: I'll be back here if I get a raise in the next 4 months](https://discord.com/channels/469524606043160576/905950538816978974/1340874369378811934)
* [mehrab.shakil comes on and asks for help with a Yaris Cross Hybrid but never responded.](https://discord.com/channels/469524606043160576/905950538816978974/1345161761548013609)
* [lx93 proceeds with getting an A harness for Yaris GR port(FP Discord)](https://discord.com/channels/1137853399715549214/1291217403157413980/1342905714213130322)

### March 2025

* [Satopilot removed on request from author from listing due to support load.](https://discord.com/channels/469524606043160576/905950538816978974/1350253438210019359)
* [gako_41825 reports that they were able to get a key dump on an early 2024 Canadian-spec 2024 Sienna. This is in contrast to earlier failures on other 2024 Siennas.](https://discord.com/channels/469524606043160576/905950538816978974/1350659380592513142)
* [warren.2: "I copied TOYOTA_RAV4_TSS2_2022.json to TOYOTA_RAV4_PRIME.json then committed it to a local git branch. Now Developer menu NNLC says Exact match. Subjectively lat is smoother now. I think that means it's working."  (SP Discord)](https://discord.com/channels/880416502577266699/1118704399850680522/1351567921414934661)
  * The NNLC stuff works for the RAV4 Prime EPS where available. It is similar to the 2020-2021 RAV4 except for the whole security key thing.
* [Sunnypilot declares it is open to accepting chrispypatt's longitudinal control work in advance of the pull request being merged or accepted upstream in comma openpilot/opendbc.](https://discord.com/channels/469524606043160576/905950538816978974/1352300164143911024)

* ["checking with @Woosa 's 💸 on request. the 2022 and 2023 mirai do not have ⁠toyota-security and the 2024+ still do.](https://discord.com/channels/469524606043160576/905950538816978974/1352472975944974427)
* [Some more precise information is recorded for the possible working early MY2024 workings](https://discord.com/channels/469524606043160576/905950538816978974/1352687298885713940)
* [2023 Lexus RC is confirmed to not have TSK. A small discussion results in a section on TSK-less but not in comma's supported vehicle list being added to this document.](https://discord.com/channels/469524606043160576/905950538816978974/1355162109620785163)
* [heitikender posts 1000 EUR bounty for 2023 RX on Konik.ai Discord (KA)](https://discord.com/channels/1110987393990922322/1355531073353678950/1355531073353678950)
* warren.2 - " https://www.renesas.com/en/products/microcontrollers-microprocessors/rh850-automotive-mcus/rh850p1m-e-high-end-automotive-microcontrollers-electronic-power-steering-systems#documents https://www.renesas.com/en/document/eln/end-life-notice-saf-b-24-0011?r=1054236 Add to notes ... the Renesas RH850/P1M-E is the same across both working and not-working cars. [The non-working cars still have working payload execution so there is some hope of figuring something out. But see the End of Life document. That gives us a clue as to when the cut-off will be when models move away from this part to something totally unknown.](https://discord.com/channels/469524606043160576/905950538816978974/1356487039025021032)"

### April 2025

* [Yaris support re-merged in from Ale working with GON0822](https://github.com/commaai/opendbc/pull/1668)
* ["Thanks to @GON0822, "Toyota Security Keyed" vehicles have been confirmed to work in FrogPilot!" - frogsgomoo
 (FP)](https://discord.com/channels/1137853399715549214/1137905508217540699/1359246607069220926)
  * This includes the Yaris Hybrid in Japan which at the moment, upstream comma openpilot had removed support for.
* [ir0nbyte is able to dump a key from a donated lemon French 2019 Yaris Hybrid MX. It is for academic purposes and not for personal or daily use. This is the 3rd Yaris Hybrid whose key has been dumped.](https://discord.com/channels/469524606043160576/905950538816978974/1359481937449975990)
* [Gako, who earlier was able to dump the key from their early 2024 Sienna, is unable to use the dumped key with OP after dumping it with two different methods. There's some weird CAN Bus error that needs to be looked into.](https://discord.com/channels/469524606043160576/905950538816978974/1359696972877135974)
  * [Error was due to frogpilot implementation issues currently being cleared up. (FP)](https://discord.com/channels/1137853399715549214/1137905508217540699/1359768523408408697)
* [.lx93 comes back with their GR Yaris attempt. (FP)](https://discord.com/channels/1137853399715549214/1291217403157413980/1360462532418212042)
  * Able to dump the SecOC key with the dataflash method just like a Yaris Hybrid. Sienna and RAV4 Prime dump does not work.
  * FrogPilot with the vehicle set to the Yaris does not work. Lots of `GEAR_PACKET_HYBRID` errors which makes sense since this is a ICE 6MT.
  * WIP
* [.lx93 is able to get their GR Yaris working. As it is a manual transmission, some changes had to be made and there's some desire and requests for comments of upstreaming. (FP Discord)](https://discord.com/channels/1137853399715549214/1291217403157413980/1360861569495466044)
  * [Some followup in #toyota-security](https://discord.com/channels/469524606043160576/905950538816978974/1361021966244646992)
* [SecOC long merged into Sunnypilot](https://github.com/sunnypilot/opendbc/pull/93)
  * [This means you will have longitudinal control in `master-new` and `staging-c3-new`.](https://discord.com/channels/469524606043160576/905950538816978974/1361435824960311448)
  * reverted soon after: https://github.com/sunnypilot/opendbc/pull/125
  * and unreverted soon after again!
* [drumstyx. tries their hand at tackling the Toyota Crown with B harness. Has some issues getting FW version, advised to talk to Bz4x/Solterra people. "aha, good to note. Don't suppose there's anyone working on the Crown...as far as I can tell, this would be the first recorded effort at a crown"](https://discord.com/channels/469524606043160576/905950538816978974/1361689361556443177)
* [jamalbrown - "Hey all, does anyone have any CAN recordings of firmware updates for Toyota Instrument Clusters? Specifically 2018+ Models with RH850s are what I'm looking for the most.", "I've followed this and have successfully reversed the majority of the firmware update procedure. I'm now just having trouble with getting code execution for my uploaded code to change the language." (CHV)](https://discord.com/channels/717022042313982033/717022042313982036/1363514703632142356)
  * Ooh, someone else is also dumping the firmware from Toyota ECUs?

### May 2025

* [heitikender's Lexus RX 2023 bounty raised to 2000 EUR](https://discord.com/channels/469524606043160576/1310778132478955540/1367854050103529524)
  * [Later raised to 3000 EUR](https://discord.com/channels/469524606043160576/905950538816978974/1368164880489775185)
* [heitikender and PenitentTangent are able to get the current exploit for code execution on the 2023 RX but no key is dumped](https://discord.com/channels/469524606043160576/905950538816978974/1367923937723289742)
* [RAV4 Prime News: TOYOTA_RAV4_PRIME.json NNLC model gen 1 merged into sunnypilot](https://discord.com/channels/469524606043160576/905950538816978974/1369157071865647125)
  * https://github.com/sunnypilot/sunnypilot/pull/850
* [1000 USD added to Lexus RX 2023 bounty](https://discord.com/channels/469524606043160576/1310778132478955540/1369157071865647125)
* [geohot comments on CAN BUS encryption/validation in general](https://www.reddit.com/r/Comma_ai/comments/1kpuvbx/comment/mt26nzn/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * "Our mission is to solve self driving cars. Aka design software capable of driving a car better than a human. There's plenty of cars that are controllable enough for what we are doing. We don't really care about the encrypted ones. If they all get encrypted, we'll just buy used cars and so can you."
  * "The truth about the whole encryption thing is that it's not even on our priority list, and every time I see more FUD about it I push it even lower."

### June 2025

* [More comments from geohot](https://www.reddit.com/r/Comma_ai/comments/1l271c2/comment/mvsoj94/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * "Our mission is solving self driving cars, improving the models and the software. That's where we are focusing the full resources of the team, we just don't care that much about encryption. To comma the AI and driving quality is the interesting problem, the security isn't. Buy a different car, or break the encryption yourself (you have all the tools)."
* [hl.elias_44035 is unable to get their Mainland China-made Sienna working. It was made in December 2022 and is likely a 2023 model.](https://discord.com/channels/469524606043160576/905950538816978974/1379612874942709780)
* [Some PRC users discuss some services that offer to re-key. Unfortunately, it still seems that getting a key is not possible, even with some insider Chinese Toyota (FAW) knowledge.](https://discord.com/channels/469524606043160576/905950538816978974/1382203847661064345)
* [More NNLC improvements land in SP for RAV4 Prime users.](https://github.com/sunnypilot/sunnypilot/pull/925)
  * ["For these finely tuned NNLC models for Toyota we recommend TR7 model. For reasons we don't understand it seems to be vastly superior than any other model at keeping centered in lane and steering with precision. Nothing else comes close." (SP Discord)](https://discord.com/channels/880416502577266699/1371352826625785907)
* [SoLstun (6duda9) has a 2023 US-made Corolla with a VIN that starts with 5 and may be up for a car port attempt. Unfortunately, they are also busy in July but may be able to assist later.](https://discord.com/channels/469524606043160576/905950538816978974/1386761726065901638)
* [geohot: "Remember, our goal is solving self driving cars, not anything else. It's important to stay focused on the mission. Solving Toyota security will not help with the mission, but we strongly encourage the community to solve it."](https://www.reddit.com/r/Comma_ai/comments/1lfmcew/comment/myxmnja/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)

### July 2025

* [The 2021 Venza is confirmed to still be using the HSM or updated firmware.](https://discord.com/channels/469524606043160576/905950538816978974/1394057771254546503)
* [willem: "Quick update from my side. @ThisGuy sent me a 2022 Tundra EPS to look at. It has a weird redundant architecture with 2x RH850 on the PCB, and the exploit didn't work out of the box. After modifying my scripts a bit I was able to get my exploit to run. Unfortunately it's using the HSM."](https://discord.com/channels/469524606043160576/905950538816978974/1394067422566416405)
  * "But during this process I found that there is a TSB for the 2022 Tundra EPS (T-SB-0069-22). This means you can download a .cuw file (T-0035-22.cuw) containing the firmware."
  * "The most interesting part of this is actually the flash driver that's uploaded before flashing. Having this file will help tremendously if we want to go the route of flashing custom firmware that disables SecOC."
  * "could this easily open the door to other cars? or is it pretty tundra specific from what we know" - spanconstant5
    * "This flash driver should be applicable to all cars"
* [calvinspark notices that the August 2023 Mainland China-made Sienna which doesn't work for dumping has an 0x01 app identifier and a 0x02 bootloader identifier.](https://discord.com/channels/469524606043160576/905950538816978974/1399402947762327743)

### August 2025

* [Blue Pilot publishes a confirmed TRON (Trusted Realtime Operating Network / Ford's encrypted CAN bus) status list for Ford vehicles. Beginning with the 2023 Superduty, Ford has been rolling out encoded CANFD systems into vehicles which are incompatible with openpilot.](https://bluepilot.dev/2025/08/13/confirmed-tron-status-list/)
* [Apparently the Combonation Meter Assembly or the Instrument cluster on a Corolla Hatchback (All JP Made) isn't covered under security key?](https://www.reddit.com/r/CorollaHatchback/s/QnkrnvYDu0)
  * [Nevermind, it is. Without it, TSS3 won't work.](https://www.reddit.com/r/CorollaHatchback/comments/1mrhvac/comment/n9mkwdm/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
* [ryleymcc, creator of the Mazda Torque Interceptor, discusses a bit about the Toyota Torque Interceptor (MT)](https://discord.com/channels/839295599928934430/936051750639665172/1405340646088380526)
  * The connector for Toyota's EPS was found but unfortunately it is "protected". A 3D printed replacement is needed.
  * The method used on the Mazda Torque Interceptors is non-appliable to Toyota as it is non-linear. Ripping the firmware may be needed to create a lookup table to "linearize" it.
  * "its not too hard to dump it"
* [ggajoch works in #dev-toyota-security for their Yaris's Long issues (SP)](https://discord.com/channels/880416502577266699/1326834259096371211/1408115978306322564)
* [Someone on reddit is documenting meter assembly swapping on Rav4s and there is a private swap of meters for the Rav4 Prime. They cannot share it as "it contains my credentials".](https://discord.com/channels/469524606043160576/905950538816978974/1407581549519437834)
* [C3 support is removed from comma's codebase, this means the guide is temporarily unavailable for C3 users.](https://github.com/optskug/docs/issues/51)

### September 2025

* [The guide has been adjusted to to handle C3 and C3X users where possible.](https://github.com/optskug/docs/issues/51)
* [An attempt is made by tsuk1247 to dump the key on a 2025 Vellfire (TSS3) but it can't communicate/won't work.](https://discord.com/channels/469524606043160576/905950538816978974/1414826230712238231)
* ["do we have any devlopments on the tundra EPS "? Willem: "No updates 🙁"](https://discord.com/channels/469524606043160576/905950538816978974/1417100272496283830)
* [`denso12345`, replying to an ancient post by gsmdev](https://discord.com/channels/469524606043160576/905950538816978974/1421724831216304201)
  * "Hi, in the CUW Calibration there some keys i try to understand the algorithm to decrypt the calibration as u say there is some keys in the calibration as this example"
  * Along with a lot of dumps and decompiled code about Seed/Security Access.
* [SecOC longitudinal control support has been merged into upstream comma openpilot/opendbc.](https://github.com/commaai/opendbc/pull/1385)
  * Pull request by chrispypatt adds SecOC longitudinal control functionality to Toyota vehicles with TSK/SecOC security.

### October 2025

* [ziltoid4354 reinstalls frogpilot and re-extracts their key but the key seems to have changed. Swears no servicing.](https://discord.com/channels/469524606043160576/905950538816978974/1426970856843772016)
* [johntthesmith asks about the difference between Toyota A and Toyota B harnesses. It is explained that all supported Toyotas use Harness A, and no one has successfully used Harness B for operational openpilot in newer Toyotas. As such, there are no reports on differences.](https://discord.com/channels/469524606043160576/524327905937850394/1428756435306811433)

### November 2025

* [ggajoch discovers a reproducible issue where the EU Yaris Hybrid errors out when crossing over lane lines without the blinker on. It was not seen on the JP Yaris.](https://github.com/sunnypilot/opendbc/issues/364)
* [COMMA_CON 2025](https://www.reddit.com/r/Comma_ai/comments/1nr5zvn/comma_con_2025/) is held in San Diego. Numerous interesting announcements are made:
  * comma releases the [comma four](https://comma.ai/shop/comma-four). It is a radical redesign of the form factor and a lot of work needs to be done with regards to code working on these devices.
  * Toyota Security Comments: [comma ai | COMMA CON 2025 | George Hotz | Outwit, Outplay, Outlast | President](https://youtu.be/werrvv0MVXQ?t=1966), an excerpt:

    ```
    [00:32:11.079 --> 00:32:13.079]   The ultimate comma
    [00:32:13.079 --> 00:32:16.079]   is not a device that plugs into your car.
    [00:32:16.400 --> 00:32:18.500]   It's a robot that gets in the driver's seat.
    [00:32:20.180 --> 00:32:21.279]   That's where we're going.
    [00:32:22.299 --> 00:32:23.160]   Why should we,
    [00:32:23.160 --> 00:32:31.200]   oh, you're going to crack the Toyota should we oh oh you gotta crack the toyota security oh no who cares build a robot that gets in the seat and grabs the wheel and
    [00:32:31.200 --> 00:32:38.240]   turns the wheel now don't do this tomorrow because it's not gonna work right having
    [00:32:38.240 --> 00:32:54.819]   accurate predictions about technology is super important if you want to know where to do investment. I wish VCs understood any concept of this. But yeah, OpenPilot is a general purpose robotics operating system.
    [00:32:54.819 --> 00:32:58.839]   OpenPilot, everyone always says, oh, comma, you're going to die if you don't partner with
    [00:32:58.839 --> 00:33:02.859]   car makers. Everyone's going to get security. Or, oh, my God, I don't care. I want to build
    [00:33:02.859 --> 00:33:11.960]   a robot. I want it to cook and clean for me. But like actually do this. Not build up some hype. In the same way Cruise told
    [00:33:12.599 --> 00:33:15.680]   you they were going to solve self-driving and wasted $10 billion, you're going to see
    [00:33:15.680 --> 00:33:19.700]   all the same stuff happen in humanoid robots. And guess who's going to be there to pick
    [00:33:19.700 --> 00:33:29.180]   up the pieces? Kama and Tesla. Same people who are there today. So, yeah. No, I mean, the Kama
    [00:33:29.180 --> 00:33:34.759]   9 is going to be that guy. Get your car. Is it compatible with my car? Yeah, bro. He sits
    [00:33:34.759 --> 00:33:39.599]   in the seat. All right. That's my talk. I'll take questions.
    ```
* [GON0822 says there was an issue with the traction control on his Yaris Hybrid.](https://discord.com/channels/469524606043160576/905950538816978974/1438655571082477569)
* [kaizen asks and pings geohot if they could bring their unsupported 2023 NX to comma to reverse engineer. However, it's responded that comma never responds to such requests.](https://discord.com/channels/469524606043160576/905950538816978974/1443348195655811173)
  * "i've never heard of comma answering such a request . they sometimes refer people to https://comma.ai/shop 's Custom Car Ports offering but it has never been used in the context of ⁠toyota-security" - nelsonjchen
  * <img width="727" height="564" alt="shop screenshot" src="https://github.com/user-attachments/assets/86df43bd-67c9-4b8f-9337-a6b06c97eae6" />
  * Snippets from page:
    * "Hire the comma openpilot team to add dedicated support for a new make or model vehicle that has electronically controllable gas, brake, and steering. We will work until the port is upstreamed, or on a branch for non production cars."
    * "This service is intended for pre/non production vehicles. For production vehicles on the market today, we will likely do the port much cheaper, perhaps as cheap as the cost of the car."
    * Pricing
      * $50,000 Down Payment (immediate)
      * $500,000 Total (due at start of project)"
  * [geohot responds: "if someone wants to pay me $500k i'd totally crack toyota security on whatever car you give me. be a fun christmas project, who's got the 500k?"](https://discord.com/channels/469524606043160576/905950538816978974/1443360744660799549)

### December 2025

* [kevinpan9405: If someone need this to do some research, I can buy it. (Tundra Steering Rack)](https://discord.com/channels/469524606043160576/905950538816978974/1450196046410944635)
* [codyisapro is the first to extract a key with the comma four.](https://discord.com/channels/469524606043160576/905950538816978974/1450992174064734308)
* [astradotpng extracts a key from their Rav4 Prime with SSH instructions](https://community.sunnypilot.ai/t/toyota-2021-rav4-prime-w-c4-working/1776)
* [calvinspark updated the setup guide with C4 instructions and changes.](https://github.com/optskug/docs/pull/69)

### January 2026

* [GON0822 is able to get their Japanese Yaris running on the comma four. Running sunnypilot dev branch.](https://discord.com/channels/469524606043160576/905950538816978974/1462060811878006886)
* [roxen3005/Rajesh had to replace the ECM in their Sienna 2023. They were very worried about this replacement making openpilot incompatible. It did not, though they had to re-extract the new key.](https://discord.com/channels/469524606043160576/905950538816978974/1463230276967862474)
* [jyf0228 unfortuantely discovers that their 2025 UX has Toyota Security Key and that the 2024 UX does not. As it was introduced in 2025, it is added to the list of unsupported vehicles.](https://discord.com/channels/469524606043160576/524327905937850394/1464342057345618175)

### February 2026

* [Ren./ivybridge4627 is able to get 2020 JDM Yaris Hybrid using a comma ai 3x.](https://discord.com/channels/469524606043160576/905950538816978974/1468087525099831410)
* [man9778 investigates the Japanese-made 2023 Prius in Korea, suspecting weaker security due to removed features. It has the same security as others and for the time being, is not supported for any key extraction.](https://discord.com/channels/469524606043160576/905950538816978974/1468991096762925222)
* [adeeb, a comma staffer, responds to "Comma AI approach to a future of vehicles with encrypted CAN bus"](https://www.reddit.com/r/Comma_ai/comments/1qyufzq/comment/o46cci8/)
  * "It’s the same as any car support. We seeded a lot of the car support, and for the last few years, the community has extended it a ton while we make openpilot more capable."
  * "Car port difficulty has always been a spectrum, and SecOc just pushes the spectrum a little further over. But the community already has some SecOc cars driving around, and even a few FlexRay cars recently."
  * "(That being said, we’re hiring if anyone wants to come here and work on car ports!)"
* [man\_9778 attempts to dump a key from their 2025 Prius. Initial software does not work.](https://discord.com/channels/469524606043160576/905950538816978974/1474835486680944703)

### March 2026

* [Tundra status is still basically unchanged: the rack did make it to Willem and he eventually got the exploit to run, but the key was not stored in memory. A December follow-up said he was busy with other consultation projects.](https://discord.com/channels/469524606043160576/905950538816978974/1488632670505275463)
* [In the openpilot 0.11 AMA, adeeb comments on newer vehicles and "encrypted" CAN buses, saying "encryption is fake news" and that there is "hope for any car with LKAS and ACC". When asked about the 2026 RAV4, he replies: "does it have LKAS and ACC? if so, you're in luck :)".](https://www.reddit.com/r/Comma_ai/comments/1rwhomf/openpilot_011_ships_today_ask_us_anything/)
  * [A later May 2026 Reddit thread points back to this AMA as a counterpoint to claims that comma has fully written off manufacturer encryption/SecOC-style vehicles.](https://www.reddit.com/r/Comma_ai/comments/1t48mx0/comment/ok324kd/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)

### April 2026

* [man\_9778 reports that a Korean-market 5th gen Prius looks promising under a forced-recognized sunnypilot build and suspects SecOC may not be applied, but it is still very early and they are asking for help analyzing a route.](https://discord.com/channels/469524606043160576/905950538816978974/1488870442943905853)
* [sunnyhaibin analyzes a 2025 Lexus ES Hybrid Korean import after a sunnypilot user reports that a comma four stays in `dashcam mode, unrecognized car`, and then shows `unknown vehicle variant` after manual selection. The reported VIN starts with `J`, and the follow-up log review found `PCM_CRUISE` only with the SecOC DBC plus `0x0F` / `SECOC_SYNCHONIZATION`, which strongly suggests this non-US-market variant is TSK/SecOC-affected rather than just missing from the supported-car list.](https://community.sunnypilot.ai/t/comma-4-not-recognizing-a-supported-car/4678/4?u=sunnyhaibin)
* [In a follow-up to the older 2022 Tundra EPS thread, blurbdust says they have a script for extracting the flash driver from the Techinfo `.cuw` package and offers to DM it without including keys. They add that it computes `0x201` and `0x202`, which they say are needed to decrypt the flash driver. This appears to be community-side tooling around the `.cuw` file, not a broader new breakthrough on the Tundra itself.](https://discord.com/channels/469524606043160576/905950538816978974/1496150355224952995)
* [(OPC Discord) As a funny sidenote from another SecOC world, Majd says a Fisker Ocean openpilot port is being worked on using the Toyota SecOC examples plus Tesla signals, and that the SecOC keys were "super easy" to retrieve because Fisker apparently left an option to read from the ECUs without security.](https://discord.com/channels/771493367246094347/771493367779295304/1498001868003999954)

### May 2026

* [spanconstant5 asks whether the Taiwan Corolla Cross still is built locally without TSK after hearing an old hardware-hack rumor / seeing a Taiwan Corolla Cross video.](https://discord.com/channels/469524606043160576/905950538816978974/1501647353063673957) Saber422 responds that Corolla Cross is made locally in Taiwan and that the 2026 Taiwan Corolla Cross is still TSS2. There is no known hardware hack here: Taiwan Corolla Cross appears to simply never have had TSK/SecOC, similar to the Thailand-market Corolla Cross situation.
* [nelsonjchen says "yeah so the key is protected through techstream" while discussing the previously observed `M1`, `M2`, `M3`, etc. key-update values.](https://discord.com/channels/469524606043160576/905950538816978974/1501688963944157266)
  * Small writeup: The `M1`, `M2`, `M3`, `M4`, and `M5` labels appear to line up with AUTOSAR's [Secure Hardware Extensions](https://www.autosar.org/fileadmin/standards/R22-11/FO/AUTOSAR_TR_SecureHardwareExtensions.pdf) memory/key update protocol, not the core SecOC message-authentication spec itself. In that protocol, `M1`-`M3` are the protected input messages used to load a key, and `M4`-`M5` are verification messages returned afterward. The important part for Techstream interception is that the key is not simply handed to the ECU as plaintext in this flow: the new key is wrapped/encrypted using a key already present in the ECU. This also matches Willem's explanation in the ["Key Update" section of the SecOC key extraction write-up](https://icanhack.nl/blog/secoc-key-extraction/#key-update), where he says the existing key can be either the current SecOC key or `MASTER_ECU_KEY`. So observing Techstream/GTS+ rekeying traffic may show the update blobs, but without knowledge of the old/current ECU secret, those blobs should not be enough to recover the new plaintext SecOC key or generate a valid replacement update.
* [VanceLiu/Vance425 shares public 2024 Sienna openpilot/C3X SecOC research repos, including an English repo and later a public-safe Note repo.](https://discord.com/channels/469524606043160576/905950538816978974/1509223220400881784) The public repos claim that 2024 Sienna C3X lateral and longitudinal control are field-working, and that a steering SecOC candidate validates `0x2E4` / `STEERING_LKA` and `0x131` / `STEERING_LTA_2`. Vance clarified that this is not a public dataflash key extraction claim and that no sensitive key material is published, but later said he privately reproduced the result and is using it on his own January 2024 Sienna.
  * The interesting timeline gap was that the public notes showed a 2026-05-10 EPS DATAFLASH dump over `0xff200000:0xff208000` with no stable TSK/SecOC key accepted from the old dump-structure/checksum heuristics, then a 2026-05-22 result where a candidate from local DATAFLASH output validates the steering frames. Later follow-up below claims this gap was closed by scanning high-entropy 16-byte DataFlash windows and promoting candidates with real CAN MAC-oracle checks.

### June 2026

* [Emna tries to extract the key from a Yaris Cross using `optskug/secoc`, but the computed key is rejected by the ECU.](https://discord.com/channels/469524606043160576/905950538816978974/1511380265451126834) The script reaches programming session and obtains a 16-byte seed with size 0, then computes a key, but `SECURITY_ACCESS - invalid key` is returned. This moves 2021+ Yaris Cross Hybrid out of the "maybe but untried" bucket and into the negative-data bucket for now. Follow-up guidance was that they likely need to figure out the correct security key / `SEED_KEY_SECRET`, potentially by following Willem's sacrificial EPS reverse-engineering approach, rather than just rebuilding `payload.bin`.
* Follow-up: [Vance publishes a June 8 public-safe note saying a partner's June 2024 Sienna SecOC key was found and vehicle-verified](https://github.com/Vance425/ToyotaSienna2024OpenpilotAnalysis-_Note/blob/main/docs/tss3-secoc-key-recovery-20260608-zh.md), while [Josh_Schmitt reports a working key on a 2021 Sienna with a 2024-era replacement EPS](https://discord.com/channels/469524606043160576/905950538816978974/1515401882728796252), and [thehui/bkai201 says he and Vance replicated the flow on a 2024 US Sienna and published a setup wizard](https://discord.com/channels/469524606043160576/905950538816978974/1515407711636819989) in [thehui/bkai201's `tsk_extraction_by_can_log` repo](https://github.com/Bk2ol/tsk_extraction_by_can_log).
  * Claimed flow: collect `0x0f`, `0x131`, `0x2e4`, and `0x344` CAN oracle frames; dump EPS DataFlash `0xff200000-0xff208000`; scan high-entropy 16-byte candidate windows; validate with a corrected `0x0f` AES-CMAC sync verifier; cross-check protected frames; then install `SecOCKey` only after verification.
  * The reported target family is EPS application `8965B4514000` with the `\x02` bootloader / `\x018965B4514000...` app-id family. Vance's note tracks only redacted proof data: key hash `1d1c53a6d634016a`, candidate address `0xff206e14`, candidate offset `28180`, corrected `0x0f` sync validation `1024/1024`, bus 0 protected-frame validation `563/564`, and a later protected check of `730/750`.
  * The main technical correction is that the earlier `0x0f` sync verifier reportedly packed `RESET_CNT` wrong. After changing the sync input to use three bytes of `reset_cnt << 4`, equivalent to `struct.pack(">I", reset_cnt << 12)[:-1]`, the same candidate reportedly validates `0x0f` and ranks first.
  * thehui's renamed Toyota Dataflash SecOC Setup repo is a real wizard-shaped extractor/installer path, but it is not the current GUI guide/app flow. Also, the public checkout does not appear to include the referenced `payload_dataflash_ff200000_ff208000.bin` even though the README says the payload is included, so treat it as experimental research tooling and send feedback to #toyota-security.
  * [nelsonjchen wonders whether this should make the community double back to 2021+ Venza and 2024+ RAV4 Prime.](https://discord.com/channels/469524606043160576/905950538816978974/1515429334221852835) That is a very speculative unknown: it may fail due to ECU differences, payload compatibility, security-access differences, HSM changes, or the key not being in the same DataFlash range. Brave testers with matching vehicles, logs, dumps, or failed attempts should report back in #toyota-security.
* [PR #1 to thehui/bkai201's repo is merged, renaming the tooling from the old `TSS3 SecOC Key Setup Wizard` shape to Toyota Dataflash SecOC Setup.](https://github.com/Bk2ol/tsk_extraction_by_can_log/pull/1) The command moves from `tss3_setup.py` to `toyota_dataflash_secoc_setup.py`, and the canonical comma-side directory moves from `/data/tss3_setup` to `/data/toyota_dataflash_secoc_setup`. This is a terminology/tooling cleanup rather than a new extraction result: it removes misleading TSS3 and Sienna-specific internal naming, while keeping the currently validated target as a 4th-gen Sienna with EPS `8965B4514000`. This matches the current understanding that Toyota's official 2024 Sienna materials list TSS 2.0, and that TSS generation is not a reliable proxy for Toyota TSK / ECU Security Key / SecOC behavior.
* [Tim asks whether the 2024 Sienna DataFlash candidate + CAN-oracle approach could apply to Tundra, then tests against a Tundra and reports no luck.](https://discord.com/channels/469524606043160576/905950538816978974/1515703348060487681) The discussion points at the public [I-CAN-hack/secoc `tundra` branch](https://github.com/I-CAN-hack/secoc/tree/tundra) and the earlier Willem update that Tundra code execution had been made to run on a 2022 Tundra EPS, but that the EPS uses an HSM. Tim later says he dumped the DataFlash and ran the Sienna-style `step_extract_verify_key.py` candidate verifier, but the test did not find a working key. This is an early negative datapoint, not a final proof that the strategy can never work on Tundra.
* [Tim later reports partially getting openpilot working on a Tundra, followed by random DTCs and an inability to flash the stock firmware back to the EPS.](https://discord.com/channels/469524606043160576/905950538816978974/1538355360400941176) He suspects flash corruption or interference from the EPS's second CPU. This is an unresolved failure report and reinforces the risk of live EPS firmware experimentation; it is not evidence that stock firmware recovery is generally impossible.
* Non-Toyota aside: [comma opens a $10k opendbc bounty for 2026 Ford F-150 / TRON support](https://github.com/commaai/opendbc/issues/3426), with other Ford TRON-platform vehicles also eligible. The bounty asks for a harness design, a high-quality lateral port, and at least proof-of-concept longitudinal support; the issue also notes a smaller payout tier for support that requires manual user-provided parameters, similar in spirit to the 2021 RAV4 Prime situation.
* [nelsonjchen reaches out for 2023+ Mainland China-made Sienna owners/testers after the 2024 US Sienna DataFlash-oracle reports.](https://discord.com/channels/469524606043160576/905950538816978974/1516968701805596852) This is an outreach / data-gathering item rather than a result: the PRC Sienna bucket remains orange because existing data points are mixed, with some older PRC Sienna reports, later non-working examples, and changed identifier observations. Useful follow-up would include build date, VIN origin, EPS/app identifiers, CAN logs, dump behavior, and both successful and failed attempts.
* [thehui cautions that the current 2024+ Sienna solution appears specific to EPS `8965B4514000`, and that more CAN logs from different EPS versions are needed before calling the approach general.](https://discord.com/channels/469524606043160576/905950538816978974/1518315346526732438)
* [chipmunk/aidashu reports another successful 2024 Sienna run on a January 2024 build with EPS `8965B4514000`, while also documenting rough edges in thehui's current instructions.](https://discord.com/channels/469524606043160576/905950538816978974/1520359990022639627) Step 1 CAN collection worked, but they hit setup blockers around the `/data/toyota_dataflash_secoc_setup` path expectation and a missing `patch_tss3_missing_fw_to_4th_gen.py` helper referenced by `steps/step_fingerprint_patch.py`. thehui supplied the missing file directly, after which the run succeeded. Treat this as both another success report and a request for more users to walk through the instructions, verify the repo packaging, and comment with fixes.
* [robocow1 gets the alternative TSK dumping method working on a 2025 Sienna on a C3. These two boundaries are pushed.](https://discord.com/channels/469524606043160576/905950538816978974/1524242641536028832)
* [Calvin produces a dataflash dump version of the 2024 Sienna SecOC key extraction flow but tries it with yc's 2024 Rav4 Prime. Unfortunately, no key was found. ](https://discord.com/channels/469524606043160576/905950538816978974/1524242641536028832)

### July 2026

* [3b1b.eth reports purchasing a steering-control module and pursuing the payload-build secret through module firmware/hardware analysis, following the sacrificial-module path used by Willem and Greg.](https://discord.com/channels/469524606043160576/1524987019087052820/1525284784547299359) If recovered, the secret could allow 3b1b.eth to build custom payloads that dump wider or complete DataFlash regions and search them for vehicle-specific SecOC key material. This is an active research effort: no firmware dump, payload-build secret, or SecOC key recovery has been reported yet.
* [yc points to a Penthertz retrospective collecting the RH850 fault-injection work that followed Willem's 2022 RAV4 Prime EPS research.](https://discord.com/channels/469524606043160576/1524987019087052820/1525414373559107604) [The March 2026 article](https://community.penthertz.com/t/the-evolution-of-rh850-hacking-from-a-diy-to-the-pico-glitcher-v3/30) traces quite a history: subsequent researchers extended the line of work across additional RH850 families and production ECUs, including firmware and diagnostic-secret extraction, EM fault injection, and Quarkslab's bypass of 16-byte ID Code protection, reproduced with the lower-cost Pico Glitcher v3. These are valuable follow-ups to Willem's RH850 reverse-engineering adventures, but they involve different chips, protections, and targets and do not by themselves report a new Toyota SecOC key-extraction result.
* [Silly Burrito tells geohot, "just waiting for that Toyota to work before I get one, tell your marketing guy that 😉". geohot replies: "the security key one? buy a different car".](https://discord.com/channels/469524606043160576/954493346250887168/1526325538749157568)
* [3b1b.eth reports getting a DIY glitching setup working on a Sienna EPS after a day of hands-on trial and error.](https://discord.com/channels/469524606043160576/905950538816978974/1527362940708065421) They have the module connected and are now attempting a firmware dump in order to recover the material needed to re-sign/build their own payloads, which could then support wider DataFlash dumps and a search for SecOC key material. This is a hardware bring-up milestone only: no firmware dump, payload-signing secret, or SecOC key recovery is reported here.
* [Long (`long047829`) reports that a China-market 2025 Lexus ES shows TSK/SecOC-style checksum failures when using openpilot.](https://discord.com/channels/469524606043160576/954493346250887168/1527543242197958736) This adds a PRC-market ES2025 datapoint alongside the earlier Korean-import ES Hybrid report; both are market-specific findings and do not establish the status of every 2025 Lexus ES variant.
* [After two days of attempts, 3b1b.eth reports successfully dumping the Sienna EPS firmware.](https://discord.com/channels/469524606043160576/905950538816978974/1528089550843547820) This advances the sacrificial-module effort from glitching bring-up to an actual firmware dump. The next concrete goal is to analyze the dump and identify the key used to sign/build payloads; no payload-signing secret or vehicle SecOC key recovery has been reported yet.
* [3b1b.eth, co-authoring with Zcode, publishes a bilingual reverse-engineering report on the China-market Sienna EPS `8965B4512000`](https://github.com/lochuan/RH850_P1m-E/blob/main/RESEARCH_REPORT_EN.md), along with the [Chinese version](https://github.com/lochuan/RH850_P1m-E/blob/main/RESEARCH_REPORT_CN.md), a 1 MiB firmware image, and a proposed rekey-capture design. This is a major community milestone: a non-professional researcher progressed from buying and glitching a sacrificial module to publicly releasing its firmware and a detailed map of the RH850/P1M-E firmware's SecOC, CSM, and ICU-facing paths.
  * The immediate result is grim for easy key extraction. Unlike the `8965B4514000` EPS used in Vance/thehui's newer US-Sienna DataFlash method, the authors found no candidate on `8965B4512000` after scanning four 32 KiB DataFlash dumps, all 512 64-byte pages, and 8,189 overlapping 16-byte windows against 6,962 captured `0x0F`, `0x131`, `0x2E4`, and `0x344` frames. They interpret the relevant DataFlash pages as key-slot metadata rather than a raw AES-128 SecOC key and conclude that the ordinary boot path leaves the usable key bound inside the ICU crypto boundary. At minimum, this is strong evidence that the successful `8965B4514000` DataFlash scan is not a universal Sienna/Toyota solution.
  * Firmware analysis identifies a different possible exposure: the report maps a rekey/install path through `secoc_key_host_write`, `secoc_key_set_from_workbuf`, and `csm_job_submit_key_set`, where new key material appears to pass through host-visible RAM at `0xFEBEF468`/`478`/`488` and work buffer `0xFEBFEB08`. The proposed next experiment is temporary shellcode that monitors/hooks those locations while Techstream or another dealer tool triggers a rekey, followed by CAN-oracle validation.
  * This is **not yet a SecOC key-extraction success for `8965B4512000`**. The rekey capture is a design left for community implementation; it requires dealer tooling, has a short IG-ON working window, and has not produced a verified key in the published report. Its quoted `~58%` success probability is the product of four author-assigned component estimates, not an observed success rate. The repository publishes hashes for `PAYLOAD_BUILD_SECRET` and `SEED_KEY_SECRET`, but withholds the secret values and does not publish a working payload builder or vehicle key.
  * Evidence-scope caveat: the negative scans directly establish that a raw key was not found in the tested DataFlash dumps. The report's more specific explanation—that the ICU derives the key from DataFlash metadata and a fused master key—is an interpretation of the host-side firmware behavior; the report also describes the ICU internals themselves as a black box. This distinction does not diminish the firmware-dump or reverse-engineering milestone, but it identifies what still needs experimental confirmation.
* [yc is still looking for a RAV4 Prime owner to do a firmware dump.](https://discord.com/channels/469524606043160576/905950538816978974/1530746038082605208)
* [adeeb, a comma staffer, makes an appearance in the renewed Toyota-security research discussion and says, "glad to see some new approaches here 🙂, there's so many angles to explore."](https://discord.com/channels/469524606043160576/905950538816978974/1530706221534023760) This is notable direct engagement after repeated public statements that Toyota security was not a comma priority. It is encouragement, however, not an announcement that comma is taking over the work or committing engineering resources to it.
* [yc and 3b1b.eth begin investigating which Toyota servers respond to official rekey requests.](https://discord.com/channels/469524606043160576/905950538816978974/1530766866090557451) [A follow-up reports that Toyota's official key-configuration software requires uploading both the MCU ID and VIN, and that the server refuses to provide a key update when only the VIN is supplied.](https://discord.com/channels/469524606043160576/905950538816978974/1531130354411245598)
  * This establishes both values as required inputs to the server-side rekey flow. It suggests that the MCU ID and VIN may be seed or binding values used when deriving the update material, but the rejection behavior alone does not yet establish the exact calculation or prove that either value directly participates in the cryptographic key derivation.
* [The discussion reaches what yc calls “absurd levels of sophistication”: extracting the HSM master key may require invasive semiconductor work such as decapsulating the chip package and probing signals between the CPU and flash die, while the proposed fault-injection path appears to require two consecutive voltage glitches and professional equipment such as a ChipWhisperer Husky.](https://discord.com/channels/469524606043160576/905950538816978974/1530851936507789363) After a five-hour Pico glitch attempt, 3b1b.eth says the work is beyond their current capabilities and that they do not plan to continue researching it. They express disappointment that community members have already done so much while comma has not, pointedly turning geohot's advice back on him: “why use comma? Just get a different car.” The problem is no longer merely finding the right extraction technique: the required effort, equipment, and hardware-security expertise have become impractical for the community effort as it currently exists. Unless a substantially easier path emerges from the Toyota-server investigation, the `8965B4512000` key-extraction approach is effectively stalled; yc suggests that running a CAN proxy workload on a more accessible and replaceable ECU such as the wheel-angle sensor may be a safer direction than continuing to attack the EPS key.

### August 2026

* [albinoelephant records the first known CAN logs from a US-made 2023 Corolla.](https://discord.com/channels/469524606043160576/905950538816978974/1535892025982066699) The logs show changing count and authentication fields on `STEERING_LKA`, `STEERING_LTA`, and `BRAKE_2`, indicating that the car has some kind of key or message authentication despite the forward-camera replacement procedure not showing ordinary ECU Security Key/SecOC steps. The route ID is `a74eba85c97eaf67/00000004--555953f500/0`. The next step is to run TSK Manager and see whether it can obtain a key; no key extraction or working openpilot port has been reported yet.
* [yc revisits Toyota B harness CAN 0/1 pin assignment with Calvin.](https://discord.com/channels/469524606043160576/905950538816978974/1536139437031825488) yc reports that a stock harness produced UDS responses on bus 1 but timed out when asked to enter programming mode; after physically swapping CAN 0 and CAN 1 at the harness, they were able to dump the firmware. A software-only swap by changing the client bus did not reproduce the result: it responded to scans on bus 1 but still timed out when programming was requested. Calvin reports the opposite behavior in their setup, where the stock harness did not respond but a software-simulated swap did. The cause remains unresolved; yc could not find Panda filtering in openpilot/opendbc that explained the difference.
* [albinoelephant says they may try a Toyota B harness pin swap as well.](https://discord.com/channels/469524606043160576/905950538816978974/1536246333650763787) This is a planned experiment following the mixed reports above, not yet a reported result.
* [yc tries an experimental EPS firmware patch on a live 2024 RAV4 Prime.](https://discord.com/channels/469524606043160576/905950538816978974/1536275523628441710) This is the first known Toyota EPS firmware patch in the openpilot community. They had to add a linker script to relocate the patch to `0xFEBF0000` before function calls worked; for example, `send()` failed while a macro-rewritten version worked. A cflash dump verified that the patch was applied. They then forced a comma 4 running sunnypilot to use the 2021–2023 RAV4 Prime profile and installed a dummy `SecOCKey`, but the result was an LKAS fault and a vehicle-side “Pre-Collision System Malfunction: Visit Your Dealer” warning. Techstream reported EPMS code `U023A87`, “Lost Communication with Image Processing Module ‘A’ — Missing Message.” This remains broken and was described as largely untested; no broad flashing recommendation should be inferred.
* [yc later reports lateral openpilot control working on the same 2024 RAV4 Prime and Comma 4 after an EPS patch that changes the observed byte sequence `e0d19a0d1a38bfff` to `e0019a0d1a38bfff`, disabling a SecOC validation check.](https://discord.com/channels/469524606043160576/905950538816978974/1538345008271196231) The setup still forced the 2021–2023 RAV4 Prime profile and used a dummy `SecOCKey`; stock Toyota longitudinal control was selected rather than openpilot longitudinal control. yc also reports applying the patch to a 2025 bZ4X, where the stock camera produced no errors, but TSS 3 message support is still needed for openpilot. This remains a single-user, experimental result with substantial EPS-bricking risk, not a supported-car or safe-to-follow procedure; yc explicitly discourages attempting it and reports that an unusable EPS has resulted in an approximately $5,000 repair for others. [Tim's separate Tundra attempt](https://discord.com/channels/469524606043160576/905950538816978974/1538355360400941176) likewise left him with random DTCs and unable to restore the stock EPS firmware; see the preceding Tundra entry.
* [booleanstring reports a successful sunnypilot install on a 2026 US-made Sienna using the new extraction method.](https://discord.com/channels/469524606043160576/905950538816978974/1537627173853339768) Their [personal installation walkthrough](https://docs.google.com/document/d/1t61yp6D_ERT7y1EujUdHGyUYCH4tdIGJvyW4rZJ2CXg/edit?usp=sharing) documents the subset of Calvin's videos needed for a new Comma 4 and TSK Manager install. It may be a useful supplementary guide for 2024–2026 Sienna owners alongside our [Setup Guide](#setup-guide).
* [JacobW says modern Subarus are joining the security discussion, with the 2026 Outback confirmed.](https://discord.com/channels/469524606043160576/905950538816978974/1537677187673751624) This is an early Subaru data point rather than a key-extraction or working-openpilot result; the immediate follow-up is to remove the camera module and identify the chips inside it.
* [3B1B.eth says they are preparing to release a script that disables EPS SecOC verification.](https://discord.com/channels/469524606043160576/905950538816978974/1538745774215794819) This is a planned software release, not yet a publicly available script or a reported working result; the target vehicle, EPS variant, and testing scope are not identified in the message.
* [yc says, "hope to get tss 3 lateral soon," and shares a live heatmap for `NEW_MSG_8A_LAT_CONTROL (XXX)`.](https://discord.com/channels/469524606043160576/905950538816978974/1538846618915180551) The message shows candidate lateral-control fields including `TORQUE_1`, `TORQUE_2`, `TARGET_ANGLE`, `STEER_CONFIDENCE_STATUS`, and several newly named signals. This is preliminary signal-identification work toward TSS 3 lateral control, not a confirmed working port; the vehicle under test is not identified in the message.
* [3B1B.eth publishes an `8965B4512000` EPS firmware patch and reports it running on their own 2026 PRC-made Toyota Sienna.](https://discord.com/channels/469524606043160576/905950538816978974/1538932718111424633) They report that lateral control through openpilot is working, while longitudinal control remains disabled in favor of the factory system. They consider extracting SecOC keys from newer HSM-equipped Toyota vehicles impractical and identify disabling SecOC verification on the EPS receive path as the more realistic route to lateral control. The linked [`8965B4512000 EPS Patch` repository](https://github.com/lochuan/8965B4512000-FW-PATCH) scopes its workflow to the reviewed `8965B4512000` EPS and a stationary private bench; it is not presented as a general ECU flasher or a broadly validated vehicle procedure.
  * yc later relays that 3B1B.eth encountered instability, with LKAS deactivating after a while. yc also clarifies that the published Sienna patch differs from yc's RAV4 Prime patch, which yc reports remained stable in their own test. Both results are still single-vehicle, firmware-specific experiments with unresolved rough edges; neither establishes a generally safe patching method.
  * yc reports trying the known EPS seed-key and payload-build secrets against the other onboard ECUs without success and says the secrets differ by ECU part family. Reusing the EPS secrets to dump or patch the PCM therefore remains only a research idea, not a demonstrated path.
* adeeb's appearance in the Toyota-security discussion turns into concrete comma support and recruiting rather than only encouragement. He says comma sponsors visas, can pay well for good car ports, and would consider remote work for someone who consistently contributes strong pull requests. Most concretely, [adeeb offers to send 3B1B.eth a comma four](https://discord.com/channels/469524606043160576/905950538816978974/1539105380796342354) and later says that [engineers, not cars or parking spaces, are the scarce resource](https://discord.com/channels/469524606043160576/905950538816978974/1539106861406494780). This is direct material support for a community researcher and an invitation to car-port contributors; it still is not an announcement that comma has taken ownership of the Toyota firmware-patch project.
* [Later that night, 3B1B.eth reports that the published patch works stably on both a 2024 RAV4 Prime and the 2026 PRC-made Sienna.](https://discord.com/channels/469524606043160576/905950538816978974/1539157356569567263) This updates the earlier secondhand instability report but does not erase it: the evidence remains a very small number of vehicles and driving sessions.
  * [3B1B.eth attributes the remaining minor Sienna issue to an openpilot integration assumption.](https://discord.com/channels/469524606043160576/905950538816978974/1539191333493805088) openpilot normally signs all relevant control frames when a platform is marked SecOC-capable, but an EPS-only authentication bypass creates a mixed state. Their proposed configuration uses a dummy key only for EPS-related control frames while transparently forwarding the still-SecOC-protected traffic. A follow-up says their modified sunnypilot exposes only lateral control; other SecOC-protected ECUs would need their own work.
  * [yc reports four or five 2024 RAV4 Prime driving sessions without an issue](https://discord.com/channels/469524606043160576/905950538816978974/1539340170099302531), while still warning that there is no guarantee the procedure cannot brick the EPS. 3B1B.eth and yc also disagree about the relative risk of their patch-delivery methods even though they target the same patch locations. A few successful sessions are encouraging, not a general safety validation.
* [Calvin publishes a dump package from albinoelephant's US-made 2023 Corolla ICE EPS with the owner's permission.](https://discord.com/channels/469524606043160576/905950538816978974/1539342505064140912) The package includes codeflash, RAM, and DataFlash material and was offered to 3B1B.eth, kai, and yc for offline analysis. This advances the car beyond its first CAN-log milestone and provides firmware for patch-point research, but no SecOC key, firmware patch, or working openpilot port has been reported.
* [Immediately reports a successful Comma 4 and sunnypilot installation on a 2024 Sienna using the documented DataFlash-dump path.](https://discord.com/channels/469524606043160576/905950538816978974/1539407287721009192) They say the ordinary TSK extraction path failed, the DataFlash method completed without drama, and the calibration drive appeared normal. Calvin confirms that DataFlash is the correct method for a 2024 Sienna. This is another user-level validation of the existing Sienna extraction guide, separate from the experimental PRC Sienna firmware patch.
* [A follow-up code review proposes a concrete explanation for the Toyota B-harness software/physical swap confusion and identifies the EPS SecurityAccess cooldown logic.](https://discord.com/channels/469524606043160576/905950538816978974/1539446234232651857) The analysis says that selecting logical bus 1 was not equivalent to the physical swap because the Panda safety parameter still routed that controller to the OBD path; a different safety parameter may replace the pin swap for direct EPS diagnostics, but not for normal comma interception because CAN1 is outside the harness relay. The same post reports that a first bad key produces NRC `0x35`, a second consecutive bad key produces NRC `0x36` and a 10-second delay, and a request during the delay produces NRC `0x37`; the state is RAM-only, while each reset deliberately starts a fresh 10-second delay. This is detailed offline code analysis across two firmware images, not yet a completed live test of the proposed software routing change.
* [Calvin publishes a new `TSK Dumper` manual for the `calvinpark/dump` fallback flow.](https://discord.com/channels/469524606043160576/905950538816978974/1539790161712517240) The guide says to try normal TSK Manager first and use the dumper when that fails; the new flow also exposes dump collection without requiring users to SSH into the comma device. [Calvin cautions that it relies on the relevant secrets remaining unchanged](https://discord.com/channels/469524606043160576/905950538816978974/1539813166245224540), so it should not be read as a universal or future-proof extraction method.
* [3B1B.eth reports cross-checking the FW-PATCH flash writer against a Toyota `.cuw` erase/program payload in Ghidra and matching the factory flashing sequence down to its register writes, command bytes, polling bits, and error masks.](https://discord.com/channels/469524606043160576/905950538816978974/1539813201091493938) The shared comparison says FW-PATCH deliberately adds stricter P/E-mode exit and failure-cleanup behavior. This is a meaningful implementation-confidence update, but it does not remove the vehicle-specific compatibility and EPS-bricking risks documented above.
  * [Tim says they are building a QEMU environment for testing RH850 firmware flashes and inspecting memory afterward.](https://discord.com/channels/469524606043160576/905950538816978974/1539813766588268574) The intended emulator is firmware-agnostic within the RH850 family, but this is work in progress rather than an available or validated test harness.
* [3B1B.eth publishes `eps-telescope`, a preliminary compatibility probe for Toyota RH850/P1M-E EPS firmware.](https://discord.com/channels/469524606043160576/905950538816978974/1539821802786922627) The tool inventories the UDS surface and SecurityAccess behavior, uploads read-only RAM shellcode for a deeper firmware fingerprint, searches for the FW-PATCH byte signature, and classifies whether a vehicle matches the verified firmware, is already patched, contains a relocated/different signature, or is blocked earlier in the diagnostic flow. It does not write flash or extract a SecOC key. The repo nevertheless requires exclusive Panda access, stops openpilot, enters a programming session during probing, and instructs users to power-cycle the vehicle afterward; “read-only” should not be confused with a zero-risk consumer workflow. No broad live-vehicle validation has been reported yet, and the channel proposes testing a known non-SecOC vehicle as a negative control.
* [3B1B.eth says the FW-PATCH program was updated to follow Toyota Techstream's flashing behavior](https://discord.com/channels/469524606043160576/905950538816978974/1539827377444622437) and [links the revised repository](https://discord.com/channels/469524606043160576/905950538816978974/1539827447652941864). The current repository has since developed into a tightly scoped `probe` / `patch` / `restore` workflow for `8965B4512000`, with original-sector backups, staged invocations and power cycles, explicit human authorization for each write, full readback, and incident-bound restore state. Those controls reduce avoidable operator error; they do not make an EPS flash generally safe or extend support to other firmware.
* [3B1B.eth publishes a web-based Toyota CUW-to-BIN converter.](https://discord.com/channels/469524606043160576/905950538816978974/1540245727136186391) [`CUW 2 BIN`](https://cuw2bin.diaperastiko.top/) accepts Toyota `.cuw` firmware-update packages and offers extracted/decrypted `.bin` files for reverse engineering. It is a hosted upload service rather than a linked open-source implementation, so users should decide whether a particular firmware package is appropriate to upload to a third party.
* [Tim reports that their Tundra EPS is now partially bricked after a firmware-flash experiment.](https://discord.com/channels/469524606043160576/905950538816978974/1540382855715360829) They could flash only CPU1, still have intermittent openpilot control, encounter errors and disengagements early in drives, and cannot restore stock because the UDS session handler is locked out. Tim explicitly recommends against Tundra flashing unless CPU2 flashing and recovery are proven; this is the clearest post-cutoff counterexample to treating Techstream-like command sequencing as equivalent to a recoverable dealer update.
* [3B1B.eth clarifies that the reviewed patch is intended only to disable the EPS SecOC-verification mechanism, not alter EPS functions or calibration.](https://discord.com/channels/469524606043160576/905950538816978974/1541401077042126898) In a later implementation discussion, they also [warn strongly against attempting an in-place NOR-flash byte change without the reviewed erase/rewrite procedure](https://discord.com/channels/469524606043160576/905950538816978974/1541607015288283187). These are statements about the intended patch and flash primitive, not a functional-safety certification.
* [kai publishes a 1 MiB codeflash dump from a 2026 Camry Hybrid EPS.](https://discord.com/channels/469524606043160576/905950538816978974/1542290111654268938) They say a slightly modified [`calvinpark/openpilot` dump branch](https://github.com/calvinpark/openpilot/tree/dump) worked and that [the known bootloader SecurityAccess secret, payload crypto/auth secrets, and Calvin's codeflash payload all transferred to this EPS](https://discord.com/channels/469524606043160576/905950538816978974/1542376122056970330). 3B1B.eth says the SecOC-verification patch can also be applied, but the channel does not report a completed patch, driving test, or working Camry openpilot port.
* [nelsonjchen uses AI to inspect all 29 `rlog` segments from the previously shared 2023 US-made Corolla route.](https://discord.com/channels/469524606043160576/905950538816978974/1542362797378117733) The analysis identifies classic checksum-shaped `STEERING_LKA` and `STEERING_LTA` traffic, no `STEERING_LTA_2`, and SecOC-style traffic elsewhere on bus 1. However, [nelsonjchen immediately notes that the harness might have been connected incorrectly](https://discord.com/channels/469524606043160576/905950538816978974/1542363140447015023), and the analysis cannot reliably distinguish openpilot's desired/returned output from no steering input. The steering-authentication interpretation therefore remains unresolved rather than corrected.
* [yc answers that the EPS patch works on a TSS 3 vehicle, but openpilot still needs new TSS 3 support.](https://discord.com/channels/469524606043160576/905950538816978974/1542604222883823708) The reply does not identify a newly tested vehicle or document a working openpilot drive, so it strengthens the distinction between bypassing one EPS SecOC check and completing a usable TSS 3 port; it should not be read as general TSS 3 compatibility.
* [yc reports that a dumped 2021 Venza airbag sensor uses its HSM for both SecOC and seed-key verification.](https://discord.com/channels/469524606043160576/905950538816978974/1542605308457656490) yc infers that Toyota/Denso had this HSM-backed code path working by 2020 and that the host-visible EPS path may be a temporary oversight. The direct finding concerns the airbag sensor, not the EPS, and does not expose a key; camera investigation also remains harder because its RH850 is a BGA package with less accessible test pads.
* [djc6 opens opendbc PR #3713 with firmware fingerprints for a US-market 2026 Sienna Platinum built in November 2025.](https://github.com/commaai/opendbc/pull/3713) The PR exact-matches the supplied route to `TOYOTA_SIENNA_4TH_GEN` and was still open as of August 31, 2026. This adds recognition data only; it is separate from SecOC-key extraction and EPS-patch work.
* [The 2026 Subaru Outback camera is identified as using an Infineon AURIX TC397 with an HSM.](https://discord.com/channels/469524606043160576/905950538816978974/1543378742255165491) That differs from the Renesas RH850/P1M-E-family Toyota EPS target used by the current dumper and patch projects. [A follow-up says Toyota TSK tooling did not work on the Subaru](https://discord.com/channels/469524606043160576/905950538816978974/1543793739108061195), and Calvin explains that [the existing payload is made for the Renesas EPS family](https://discord.com/channels/469524606043160576/905950538816978974/1543794335848472706); Subaru therefore needs its own SecurityAccess/payload research rather than a direct reuse of the Toyota secrets and binaries.
* [adeeb asks nelsonjchen whether a community bounty for TSS 3 exists, noting that people appear interested in contributing.](https://discord.com/channels/469524606043160576/1542302706809442345/1542412500589482095) [nelsonjchen answers that they know of no such bounty](https://discord.com/channels/469524606043160576/1542302706809442345/1542412516486021172): the firmware-modification work remains primordial and vehicle-specific, has already caused “minor casualties,” and its active researchers do not appear eager to encourage broader participation through a bounty. [They add that a bounty could be misinterpreted as funding a near-product-ready path to TSS 3 support](https://discord.com/channels/469524606043160576/1542302706809442345/1542413031911456828), while continued research is instead revealing more security barriers, hazards, and distance from that outcome. [The position could change, but not yet.](https://discord.com/channels/469524606043160576/1542302706809442345/1542413091004874772)

### September 2026

* [albinoelephant reports an experimental openpilot longitudinal-control run on their US-made 2023 Corolla.](https://discord.com/channels/469524606043160576/905950538816978974/1547488875231055903) This Corolla is a special case: although it is a TSS 3.0 vehicle and its forward-camera replacement procedure does not show the usual ECU Security Key/SecOC steps, earlier logs still showed changing count and authentication fields on `STEERING_LKA`, `STEERING_LTA`, and `BRAKE_2`. At the time, the logs were interpreted as suggesting the longitudinal commands might use only ordinary checksums rather than SecOC. The owner initially interpreted ACC following a truck and a standstill disengagement as evidence of openpilot control. The work was in local `opendbc` and `sunnypilot` repositories because TSS 3.0 Corolla/CAN-FD Toyota fingerprinting was not yet upstreamed. **The owner later retracted the control claim; see the follow-up below.** This does not establish general US 2023 Corolla support or resolve the Corolla's unusual SecOC/authentication behavior.
* [kai reports lateral control working on a 2026 Camry using a RAM-resident steering mechanism rather than continually patching the EPS firmware.](https://discord.com/channels/469524606043160576/905950538816978974/1548138017322049537) The volatile RAM-resident implementation leaves CodeFlash unchanged, so a full EPS power cycle removes it and it must be reloaded after every start. This avoids persistent flash writes, but does not rule out temporary faults or loss of power steering; see the October Corolla test below. Kai later tried making the mechanism persistent in CodeFlash, so it would survive restarts, and reports that this was the experiment during which the EPS became completely unreachable with zero power steering. Its CRC remained intact, so it did not enter bootloader mode; the car could still be driven manually with substantial effort. This sequence should not be read as the RAM-resident implementation itself bricking the EPS. kai links a [Camry/TSS3 control-path analysis](https://github.com/kaikozlov/ghidra_rh850/blob/main/docs/variants/camry-2026-tss3-opendbc-port.md) and [working-steering materials](https://github.com/kaikozlov/ghidra_rh850/tree/main/targets/camry-2026/raw-20260910/working-steering) containing the payload, hashes, openpilot patch, and reproduction notes. This remains a single-car, high-risk experiment and does not establish a safe procedure or general 2026 Camry support.
* [albinoelephant successfully patches the EPS on their US-made 2023 Corolla](https://discord.com/channels/469524606043160576/905950538816978974/1546057914261839973), using a car-specific adaptation of 3B1B.eth's work. [openpilot still isn't controlling it at this point](https://discord.com/channels/469524606043160576/905950538816978974/1546335989566414908).
* [sunnyhaibin clears up some confusion about longitudinal on the already-working RAV4 Prime/Sienna ports.](https://discord.com/channels/469524606043160576/905950538816978974/1546341582549295187) [opendbc PR #1385](https://github.com/commaai/opendbc/pull/1385) added SecOC longitudinal back in September 2025. Experimental Mode requires openpilot longitudinal, but openpilot longitudinal doesn't require Experimental Mode! [Ry checks their RAV4 Prime's `CarParams` and finds it was already enabled.](https://discord.com/channels/469524606043160576/905950538816978974/1546368457803563130)
* [yc's 2025 bZ4X work is stuck on CAN-FD messages being dropped when the Panda actuates, even though dashcam/passthrough mode works.](https://discord.com/channels/469524606043160576/905950538816978974/1546705319936393357) Most of the signals may be figured out, but the harness/routing issue still needs investigation. [yc also reports that the camera's longitudinal request appears to carry SecOC](https://discord.com/channels/469524606043160576/905950538816978974/1547734779468849202).
* [kai reports reaching and dumping the Camry EPS through an unmodified Toyota B harness.](https://discord.com/channels/469524606043160576/905950538816978974/1548360316658782299) The missing piece was the Panda diagnostic routing configuration. The old TSK Manager collector can show `0/50` and `0/30` on a live TSS 3 network because it watches the older message IDs and buses.
* [3B1B.eth takes the EPS flashing program down from GitHub.](https://discord.com/channels/469524606043160576/905950538816978974/1548521796159021147) They offer a more general Linux GUI version by DM, requiring a Panda. The old GitHub links may be dead now.
* [mruno gets their 2024 Crown Limited's EPS talking after tracking down a CAN-FD framing problem in their own probe script.](https://discord.com/channels/469524606043160576/905950538816978974/1548501144840441977) EPS identifier: `8965F3012000`. [A 32 KiB DataFlash dump and a search against more than 12,000 signed frames turn up no key](https://discord.com/channels/469524606043160576/1548501144840441977/1548704193580240959), followed by [a CodeFlash dump with the full lower 1 MiB intact](https://discord.com/channels/469524606043160576/1548501144840441977/1548824605953888369).
* [Spanconstant5 reports an apparent EPS-patch success on their 2025 Corolla Hybrid](https://discord.com/channels/469524606043160576/905950538816978974/1548813255072555009), with control still under investigation at the time. [Their October 20 clarification reports limited steering and acceleration with stock TSS running, but no braking](https://discord.com/channels/469524606043160576/905950538816978974/1562348003585691712); this is separate from albinoelephant’s retraction. [kai shares their TSS 3 porting work and an initial Corolla adaptation of the RAM approach](https://discord.com/channels/469524606043160576/905950538816978974/1549914789910806609): [opendbc `tss3`](https://github.com/kaikozlov/opendbc/tree/tss3), [openpilot `tss3`](https://github.com/kaikozlov/openpilot/tree/tss3), and [the firmware research repo](https://github.com/kaikozlov/ghidra_rh850). [A test kit follows](https://discord.com/channels/469524606043160576/905950538816978974/1550706492917682190), with bugs and adaptation work still expected.
* [Calvin confirms sunnylink backup/restore can copy an existing SecOC key to another comma.](https://discord.com/channels/469524606043160576/905950538816978974/1549141112197881966) The key still belongs to the same car. [Manual key entry through TSK Manager's web interface is suggested](https://discord.com/channels/469524606043160576/905950538816978974/1550302459891556414), and [Calvin plans to add it](https://discord.com/channels/469524606043160576/905950538816978974/1550305703670059059).
* [kai shares a Toyota patent while working out why sending steering messages from the camera side doesn't necessarily reach the EPS.](https://discord.com/channels/469524606043160576/905950538816978974/1549838456211902525) [US20200070849A1](https://patents.google.com/patent/US20200070849A1/en) describes arbitration of vehicle-motion requests. Their [working interpretation](https://discord.com/channels/469524606043160576/905950538816978974/1549846938042630258) is camera `0x08A` requests going through a brake-domain controller, which then produces the EPS's `0xB6` steering command. This helps explain why merely disabling the EPS SecOC check wasn't enough on the Camry. The RAM approach modifies and re-signs a native message already inside the EPS.
* [kai questions whether the US-made 2023 Corolla's `0x160` approach is controlling steering at all](https://discord.com/channels/469524606043160576/905950538816978974/1548825731143049238), and [albinoelephant's later braking tests don't work either](https://discord.com/channels/469524606043160576/905950538816978974/1549984724565622895). [On September 21, albinoelephant explicitly retracts the control claim](https://discord.com/channels/469524606043160576/905950538816978974/1551781447826808933): they now believe braking, acceleration, and steering were Toyota’s system all along, with openpilot only controlling the toggle.
* [albinoelephant returns the comma and appears to be stepping away from the US-made 2023 Corolla effort for now.](https://discord.com/channels/469524606043160576/905950538816978974/1550703407491321869) Thanks to albinoelephant for the logs, dumps, and testing!
* [mruno gets the Crown's RAM signing/replacement mechanism running during two driving tests.](https://discord.com/channels/469524606043160576/1548501144840441977/1549932701962735767) Signing succeeds, but both steering-offset tests overlap with the driver's own steering, so actual steering authority remains unproven. [The Crown camera also finally answers the firmware query](https://discord.com/channels/469524606043160576/1548501144840441977/1550985223921991681): `8646F30161A0`, on Panda bus 1 rather than the Camry's bus 0.
* [kai's Camry is back with a replacement EPS, and lateral works again using stock firmware plus the RAM resident.](https://discord.com/channels/469524606043160576/905950538816978974/1550344007488507925) Turning the car off removes it. The initial startup leaves factory DRCC faulted, but [kai then gets openpilot lateral working alongside TSS 3 longitudinal](https://discord.com/channels/469524606043160576/905950538816978974/1550609997954547723). Still only tested on their own 2026 Camry.
* [yc has actually tried the old idea of adding a vulnerable ECU to Toyota's rekey request, and the naive version doesn't work.](https://discord.com/channels/469524606043160576/905950538816978974/1550569296793444353) [Changing the slave-ECU list is detected](https://discord.com/channels/469524606043160576/905950538816978974/1550568777798783107), even though [breaking the separate hash doesn't stop a response](https://discord.com/channels/469524606043160576/905950538816978974/1550571616570712086). Whether the server checks allowed ECU combinations or the master ECU's authenticated data binds the list is still unknown.
* [kai now reports **both lateral and longitudinal working** on the Camry!](https://discord.com/channels/469524606043160576/905950538816978974/1551043589709103105) [The EPS acts as a MAC oracle](https://discord.com/channels/469524606043160576/905950538816978974/1551312213711524076): it generates authentication codes so the comma can send the combined `0x08A` lat/long request. The key itself hasn't been extracted. This goes beyond the earlier EPS-local, lateral-only `0xB6` approach. [Porting the oracle to the Corolla hasn't been done yet](https://discord.com/channels/469524606043160576/905950538816978974/1551361745564606465).
* [The RAM resident still needs loading over SSH each start, but kai is working on making that less annoying.](https://discord.com/channels/469524606043160576/905950538816978974/1551323696579350690) They report [getting ahead of the READY-state programming lockout](https://discord.com/channels/469524606043160576/905950538816978974/1551324203532296293) and are adding a button on the comma to arm the process without a separate device.
* [techmore seeks original EPS firmware for a U.S. 2024 RAV4 Prime XSE reporting calibration `8965B4247000`.](https://github.com/optskug/docs/discussions/96) The identifier comes from cached CarParams, not a firmware dump; the build month and physical rack part number remain unconfirmed. The request seeks an exact original image or verifiable Toyota calibration-package source, plus confirmation of the previously patched RAV4 Prime’s calibration. No payload or firmware patch was installed during evidence collection, and the published `8965B4512000` patch targets a different calibration.
* [Tim follows up on the partially bricked Tundra EPS: it still cannot enter the UDS states needed for reflashing.](https://discord.com/channels/469524606043160576/905950538816978974/1552733327784415263) They report [2,000–3,000 miles with openpilot, but continuing errors at the beginning of drives](https://discord.com/channels/469524606043160576/905950538816978974/1552733207760207923). [The dealer quotes roughly $1,600 labor plus $900–1,000 for the integrated steering rack](https://discord.com/channels/469524606043160576/905950538816978974/1552723010627305543); replacement or successful recovery has not been reported.
* [kai opens opendbc PR #3811 for the 2026 Camry Hybrid.](https://github.com/commaai/opendbc/pull/3811) The September 25 PR covers lateral control, openpilot longitudinal control, and radar parsing, tested on a 2026 Camry XLE AWD with a comma four and a repinned Toyota B harness. An EPS RAM oracle signs the requests without exposing the SecOC key. The PR assumes the signer is already running; its startup machinery and host-side CAN-FD setup are separate. It remains open as of October 14 and does not establish general TSS 3 support.
* [sunnyhaibin confirms that the reported sunnypilot/TSK Manager black-screen problem has been fixed.](https://discord.com/channels/469524606043160576/905950538816978974/1553449626571378699) The report concerned the sunnypilot staging installation used with TSK Manager.
* [Saber422 reports a working 2025 Sienna in Taiwan using the DataFlash-dump method.](https://discord.com/channels/469524606043160576/905950538816978974/1554312050086256752) This is a report for that vehicle and market, not evidence that the separate Mainland China-made Sienna key-extraction problem is solved.

### October 2026

* [kai’s openpilot fork now has a developer-settings button to arm the RAM loader before starting the car.](https://discord.com/channels/469524606043160576/1548501144840441977/1557558990983143517) The loader catches the EPS during startup, avoiding the previous special startup sequence and terminal interaction on the working setup. The resident remains tied to a specific EPS identity, performs no CodeFlash write, and disappears after a full EPS power cycle. The button makes loading less cumbersome; it does not establish compatibility with other cars.
* [kai integrates mruno’s Crown platform and fingerprints into the `tss3-expand` openpilot branch.](https://discord.com/channels/469524606043160576/1548501144840441977/1558212360089501777) The new request-signer path replaces the earlier EPS-local `0xB6` experiment and requires repinning the harness. After addressing Panda-mode issues, [mruno reports successful startup/programming steps and a clean return to the application, but zero signer responses across repeated probes](https://discord.com/channels/469524606043160576/1548501144840441977/1558932007155929141). [kai asks for another run with fresh kit extraction and the expected telemetry](https://discord.com/channels/469524606043160576/1548501144840441977/1558943430011519027). This advances the port, but working Crown steering or longitudinal control remains unproven.
* [Spanconstant5 reports temporarily losing power steering during Corolla RAM-resident testing, then recovering after leaving the vehicle off long enough for EPS memory to clear.](https://discord.com/channels/469524606043160576/905950538816978974/1558611665354752001) The initial concern that the EPS had been bricked was withdrawn. [Later tests still encounter installation or signer-response problems](https://discord.com/channels/469524606043160576/905950538816978974/1559037187746697300), with [kai identifying bus routing, firmware-specific state addresses, and Panda receive handling as issues to check](https://discord.com/channels/469524606043160576/905950538816978974/1559329190451355800). This is a recovered incident and continuing research, not a completed Corolla port; avoiding persistent flash writes does not eliminate temporary steering failures.
* **Honda firmware researchers compare notes with the Toyota effort.** On October 14, [Dordo joins the discussion and reports extensive Honda EPS reverse engineering across roughly eight cars with torque modifications.](https://discord.com/channels/469524606043160576/905950538816978974/1560009820524777556) Their group initially obtained firmware through physical dumps, then [used bootloader analysis to develop CCP/XCP/UDS dumping methods](https://discord.com/channels/469524606043160576/905950538816978974/1560011266595094531). [Dordo says Honda’s gateway can block CAN-based dumping even when the EPS itself still exposes CCP](https://discord.com/channels/469524606043160576/905950538816978974/1560010280220631211); directly accessing the EPS past the gateway on the newer target [remains an untested idea in this exchange](https://discord.com/channels/469524606043160576/905950538816978974/1560011632430682195).
  * Dordo reports getting a valid stock binary onto an Acura RDX, enabling torque-mod work, with [firmware reportedly shared across 2019–2026 RDX models](https://discord.com/channels/469524606043160576/905950538816978974/1560011764773691478). This prompts discussion of whether firmware changes could substitute for Toyota EPS swaps. [They caution that controls and calibrations may differ](https://discord.com/channels/469524606043160576/905950538816978974/1560009177676386395), and [identical-looking Honda motors can contain several different hardware configurations](https://discord.com/channels/469524606043160576/905950538816978974/1560009629017051359). Appearance alone does not establish compatibility; Dordo also [reports having replaced a module after bricking it](https://discord.com/channels/469524606043160576/905950538816978974/1560012219100569691).
  * The comparison highlights Toyota’s remaining barriers: [yc points to HSM protection of master and SecOC keys](https://discord.com/channels/469524606043160576/905950538816978974/1560011290590707733) and [unit-specific EPS codeflash and master-key material](https://discord.com/channels/469524606043160576/905950538816978974/1560012145154855036). [yc also reports finding diagnostic commands that appear to alter torque-limit parameters in newer Toyota EPS decompilations](https://discord.com/channels/469524606043160576/905950538816978974/1560008943227633745), requiring [special SecurityAccess authentication](https://discord.com/channels/469524606043160576/905950538816978974/1560009064837026004). This is a research lead, without a demonstrated Prius torque modification or a new Toyota key-extraction result.
* [Later on October 14, 3B1B.eth introduces another openpilot fork](https://discord.com/channels/469524606043160576/905950538816978974/1560123934123237437), with [LANLink, Chipmunk, and an integrated Toyota diagnostics interface](https://discord.com/channels/469524606043160576/905950538816978974/1560124002712817819). LANLink provides a local settings/diagnostics web page; Chipmunk reportedly runs a larger driving model on a phone’s NPU over Wi-Fi while retaining the device’s smaller model as a fallback. The author also describes trouble-code scanning/clearing, vehicle customizations, and hybrid-battery data from the phone. These are the author’s feature claims for the fork, not a new SecOC-key extraction or evidence of broader Toyota vehicle support.
* [Chaim links kai’s `toyota-diagnostics` project for additional settings and active tests](https://discord.com/channels/469524606043160576/905950538816978974/1560203011983413278), while [3B1B.eth says their own diagnostics work came from reverse-engineering Carista](https://discord.com/channels/469524606043160576/905950538816978974/1560205405907329107). The [standalone Toyota diagnostics repository](https://github.com/kaikozlov/toyota-diagnostics) is another tooling resource; diagnostic/customization access should not be confused with an openpilot control port.
* [djc6 follows up on the 2026 Sienna firmware fingerprints](https://discord.com/channels/469524606043160576/905950538816978974/1561211536280653944): [opendbc PR #3713 merged on September 16](https://github.com/commaai/opendbc/pull/3713). This updates the August entry’s then-open status. The merge adds recognition data, not a new extraction method, and does not by itself establish which sunnypilot release has incorporated it.
* [yc reiterates that the 2024+ RAV4 Prime patch is still “try at your own peril,” despite reporting no known issues.](https://discord.com/channels/469524606043160576/905950538816978974/1561812639678468137) [Asked whether anyone else has tried it, yc says they know of one other case.](https://discord.com/channels/469524606043160576/905950538816978974/1562601758780559451) No vehicle details or test results are supplied for that second case.
* **Spanconstant5 clarifies the patched-EPS Corolla result.** [On October 20, they report that their StarPilot build accepted limited steering and acceleration commands on their 2025 Corolla Hybrid, but only while the stock system was also running.](https://discord.com/channels/469524606043160576/905950538816978974/1562348003585691712) They report better handling of wider turns, no braking because of SecOC, and heavy restrictions tied to what stock TSS could do. They considered this path a dead end and did not test greater steering authority. This corrects the impression that no control was reported on their car: it is a limited, owner-reported result, distinct from albinoelephant’s retracted 2023 Corolla claim, and does not establish independent lateral/longitudinal control or general Corolla support.
* [Spanconstant5 publishes `tss3-corolla-research` as a handoff for the separate RAM-signer effort.](https://discord.com/channels/469524606043160576/905950538816978974/1562346184667041842) Their [current blocker is the installer refusing to proceed on F181 identification mismatches](https://discord.com/channels/469524606043160576/905950538816978974/1562340677235384353), despite using their own vehicle’s dump as the build basis. The [AI-generated research context](https://github.com/spanconstant5/tss3-corolla-research) identifies the target as `8965F1208000` / `8A3111213000` and describes an identification read timing out with an observed value of `None`; routing/harness explanations remain hypotheses. It mixes older placebo analysis with later porting notes, so it should be read alongside the owner’s direct clarification above. A payload build and offline checks do not establish successful live installation or a working Corolla signer.
* [Sterwee volunteers to investigate their US-market 2026 RAV4 Woodland Hybrid with TSS 4.0.](https://discord.com/channels/469524606043160576/905950538816978974/1562758112702631970) They have a comma and are willing to collect logs and identify the ECUs. Still early days: the harness and presence of TSK haven't been confirmed in this discussion.
* [Spanconstant5 posts an AI-generated test summary reporting live MAC responses from the 2025 Corolla RAM signer!](https://discord.com/channels/469524606043160576/905950538816978974/1563056969537953833) It reports 95 responses from 100 requests, with Panda receive-buffer overflows suspected in the misses. [kai checks the payload hash and finds it matches an older commit in their research repo](https://discord.com/channels/469524606043160576/905950538816978974/1563060532959772707), then [points to the Panda-sharing code needed from their openpilot fork](https://discord.com/channels/469524606043160576/905950538816978974/1563060640770293850). Progress past the earlier installer trouble, though this isn't a working Corolla drive yet.
* [kai follows up on the Camry/TSS 3 upstreaming effort.](https://discord.com/channels/469524606043160576/905950538816978974/1564796322333204504) The opendbc PR mentioned above covers the fingerprint and initial TSS 3 implementation, but changes are also needed in openpilot. [The final shape is still undecided; for now, the fork can be kept up to date with master.](https://discord.com/channels/469524606043160576/905950538816978974/1564795212314841222)
* [kai spots a CAN-FD setup mismatch in Spanconstant5's StarPilot startup flow.](https://discord.com/channels/469524606043160576/905950538816978974/1564855814039142513) [The kit forces `canfd_auto` off in the NRTD path](https://discord.com/channels/469524606043160576/905950538816978974/1564855908037566586), but [the fork wasn't doing that during `ui-bringup`](https://discord.com/channels/469524606043160576/905950538816978974/1564855987125616744). Getting the signer loaded as part of a normal startup is still being worked through.
* [mruno gets the Crown request signer working, including a 100/100 run at 100 Hz!](https://discord.com/channels/469524606043160576/1548501144840441977/1564050597555077141) The first request after opening a fresh Panda connection still misses. [kai clarifies that this is the same signing transport openpilot uses](https://discord.com/channels/469524606043160576/1548501144840441977/1564338920613875766), but actual engagement remains unconfirmed. [After reviewing the route and harness photo, kai suspects poorly seated or bridged terminals](https://discord.com/channels/469524606043160576/1548501144840441977/1564403647671046317) behind the strange bus traffic and asks for the connector to be checked before changing more software.

* [Snipesy shares a preview of CAN-triggered probe captures from a non-Toyota ECU using the same silicon.](https://discord.com/channels/469524606043160576/905950538816978974/1562614561448656966) The image shows CAN-H, an H-probe trace, and a spectrogram. [They plan to put the data on Hugging Face for others to analyze](https://discord.com/channels/469524606043160576/905950538816978974/1562615343531171953), and [say they can already request arbitrary encryption operations with the HSM key on this unit](https://discord.com/channels/469524606043160576/905950538816978974/1562621773361582121). An interesting research lead, though Snipesy explicitly says it doesn't work yet; no key extraction is reported.
* [Ry hits dashcam mode on their RAV4 Prime after an update to `release-chestnut`.](https://discord.com/channels/469524606043160576/905950538816978974/1564084586432962602) [The SecOC key is still there](https://discord.com/channels/469524606043160576/905950538816978974/1564105501783101494), and plugging in the GPU doesn't fix it. [Switching to `nightly-dev` gets them out of dashcam mode](https://discord.com/channels/469524606043160576/905950538816978974/1564123990338048082), followed by [a successful test drive on openpilot 0.11.3](https://discord.com/channels/469524606043160576/905950538816978974/1564125201770217503). The exact cause of the regression isn't identified.

### November 2026

* [kai asks Spanconstant5 to start from the `tss3-expand` branch instead of rebuilding the integration on StarPilot](https://discord.com/channels/469524606043160576/905950538816978974/1566591045620469863), and [supplies a fresh Corolla signer kit](https://discord.com/channels/469524606043160576/905950538816978974/1566592310899122251). The [branch](https://github.com/kaikozlov/openpilot/tree/tss3-expand) still needs the Corolla's own fingerprints checked; some were borrowed from albinoelephant's car. [kai suspects the loss of signer responses is related to the Toyota safety-mode transition](https://discord.com/channels/469524606043160576/905950538816978974/1566593937676836886), rather than the resident being overwritten in RAM.
* [LS6Taco buys a spare 2022+ Tundra steering rack and a CANable to join the research](https://discord.com/channels/469524606043160576/905950538816978974/1566658830501290130), with [plans to work on the rack outside the vehicle](https://discord.com/channels/469524606043160576/905950538816978974/1566992353598771321). [yc suggests the RAV4 Prime patch might transfer and raises a possible way back into the bootloader with the rest of CAN silent](https://discord.com/channels/469524606043160576/905950538816978974/1566690669395972228). [Tim confirms that recovery idea is still untried on their partially bricked EPS](https://discord.com/channels/469524606043160576/905950538816978974/1566946241856934010). No recovered rack or second working Tundra yet.
* [kai suspects Spanconstant5's Toyota B repin has the car and camera sides reversed.](https://discord.com/channels/469524606043160576/905950538816978974/1567280509086863390) Their latest capture gets openpilot engaged and signs requests, but the signed `0x08A` goes out on bus 0 while the chassis traffic and signer are on bus 2. That would explain why signing works with the relay closed but requests go the wrong way when it opens. This is still a diagnosis to verify, not a confirmed steering fix. [The repin itself is still needed to put the relevant Toyota bus on the interception relay.](https://discord.com/channels/469524606043160576/905950538816978974/1567286167324590271)
* [kai shares an agent-assisted analysis of the Tundra CUW and GTS+ flash writer, following up on how to reach the second EPS CPU.](https://discord.com/channels/469524606043160576/905950538816978974/1567628617465466933) The report finds both CPU images use the same diagnostic endpoint; Toyota selects between them through an address offset rather than a separate CAN ID. Both application images were extracted and decompiled, but the bootloader's internal dispatch still needs tracing. A useful lead for the dual-CPU problem, not a tested flash or recovery procedure yet.
* [kai shares CAN-network, EPS, and ADAS wiring PDFs for the redesigned 2026 RAV4.](https://discord.com/channels/469524606043160576/905950538816978974/1568019704856186971) [The setup now has an ADAS domain controller](https://discord.com/channels/469524606043160576/905950538816978974/1568020032405901495), which [kai thinks sits under the driver's seat](https://discord.com/channels/469524606043160576/905950538816978974/1568727200788783208). More hardware to figure out; the camera harness and openpilot port are still unresolved.
* [Spanconstant5 reiterates that their earlier Corolla firmware-patch experiment still has no braking, only limited acceleration and apparently better turns.](https://discord.com/channels/469524606043160576/905950538816978974/1569127374388330650) [Porting kai's separate RAM-signer system continues to run into issues.](https://discord.com/channels/469524606043160576/905950538816978974/1569123128519430337) Still no finished Corolla support, and the reported patch results shouldn't be confused with a working RAM-signer port.

* [timnord reports recurring blind-spot and rear cross-traffic warnings on their 2025 Sienna after about two months with comma 4.](https://discord.com/channels/469524606043160576/905950538816978974/1567631325463052351) [The warnings stop for a few trips after unplugging the comma and moving the cable](https://discord.com/channels/469524606043160576/905950538816978974/1567905004142989463), but the cause isn't pinned down. [toombstone has seen similar warnings on a Tundra without comma](https://discord.com/channels/469524606043160576/905950538816978974/1567837776521461785), so it isn't clear whether this is related to TSK, the installation, or something else.

* [Jay volunteers to collect data from their 2024 Lexus RX350h, with a comma four already available.](https://discord.com/channels/469524606043160576/905950538816978974/1570050282430267443) A possible start for Lexus research; no dump or working port is reported in this exchange.
* [The new RAV4's under-seat ADAS controller doesn't mean TSS 4 support is impossible.](https://discord.com/channels/469524606043160576/905950538816978974/1570464503932653770) sunnyhaibin suggests connecting at the controller and cautions against assuming the messages are all different without data. [kai links another Toyota motion-manager patent](https://discord.com/channels/469524606043160576/905950538816978974/1570470761703936151), [US20240101086A1](https://patents.google.com/patent/US20240101086A1/en), as a reason to investigate whether the DBC carries over. Still a research direction, with no TSS 4 actuation demonstrated.
* [kai reworks the RAM signer to resolve firmware-specific addresses dynamically!](https://discord.com/channels/469524606043160576/905950538816978974/1570480836166418658) It passes RH850 emulation against the Camry, both Corolla firmwares, and mruno's Crown; physical testing at this point covers the Camry and Spanconstant5's Corolla. This could make ports within the same firmware family much less manual. Automatic startup still has bugs, cross-car testing is the main gap, and kai is also experimenting with letting openpilot manage cruise engagement independently of the Toyota camera's state machine.
* [Mixed classical CAN and CAN-FD on the same bus remains an upstreaming problem.](https://discord.com/channels/469524606043160576/905950538816978974/1570482968680472697) [kai explains that Panda's automatic mode makes outgoing traffic FD after it sees an FD frame](https://discord.com/channels/469524606043160576/905950538816978974/1570605157887254528), while the EPS signer needs classical `0x777` requests and the completed `0x08A` needs CAN-FD. Their fork uses message length to choose the format for now; the proposed proper fix is to carry the format explicitly with each message. This also affects firmware fingerprinting.
* [yc gets openpilot lateral working on their 2025 bZ4X!](https://discord.com/channels/469524606043160576/905950538816978974/1570898391985291377) [The relay still causes CAN-FD trouble, so they keep it closed and send steering overrides through UDS](https://discord.com/channels/469524606043160576/905950538816978974/1571610703737917564), retaining stock Toyota longitudinal. [They report 250+ miles after stability fixes and clarify that this is now a persistent EPS patch](https://discord.com/channels/469524606043160576/905950538816978974/1571955462214131823). [The patch won't be released, but yc shares some design notes](https://discord.com/channels/469524606043160576/905950538816978974/1571957682586390730). A working owner-reported result beyond the earlier camera-only test; the SecOC key still hasn't been extracted.
* [yc shares a sunnypilot patch that fixes low-speed angle-steering thrashing on their setup.](https://discord.com/channels/469524606043160576/905950538816978974/1571304799117246524) They report smoother steering too, and attach `angle_steering_thrashing_patch.diff` for the TSS 3 work.
* [Spanconstant5 reports openpilot running on their 2025 Corolla Hybrid!](https://discord.com/channels/469524606043160576/905950538816978974/1571576696451240088) The RAM-signer effort has made it past bench responses into driving, with [a later sunnypilot driving clip](https://discord.com/channels/469524606043160576/905950538816978974/1571982937157541950). [kai points out that the signed requests now go to bus 2 because the repinned harness has its car and camera sides reversed](https://discord.com/channels/469524606043160576/905950538816978974/1572046683611861148); this isn't evidence that a stock harness works. [Spanconstant5 is talking with FrogsGoMoo about bringing the work into FrogPilot](https://discord.com/channels/469524606043160576/905950538816978974/1571769787540045866), while the physical harness and broader testing remain unfinished. This is the separate RAM-signer port, beyond the earlier limited firmware-patch experiment.
* [Heiti_Kender volunteers to try the RAM-signer approach.](https://discord.com/channels/469524606043160576/905950538816978974/1571778814890090559) Spanconstant5 initially discusses Land Cruiser porting, but [the follow-up clarifies that Heiti_Kender's target is a 2023 Lexus RX](https://discord.com/channels/469524606043160576/905950538816978974/1572301717884903465). No RAM-signer result on that RX is reported here.

* [kai refines the Corolla harness diagnosis after reviewing logs and wiring diagrams.](https://discord.com/channels/469524606043160576/905950538816978974/1572377667406274682) The intercepted pair appears to be the continuation downstream of the camera, leaving the camera connected to the chassis even with the relay open. Simply swapping buses in software doesn't isolate it. [The Crown Limited diagram appears to have a similar topology](https://discord.com/channels/469524606043160576/905950538816978974/1572426159780536394), while the Camry differs. [kai has been getting the diagrams through Chilton Library with a library card.](https://discord.com/channels/469524606043160576/905950538816978974/1572425752891105303)
* [Spanconstant5 moves the signer button into the comma's Device settings so it's easier to reach.](https://discord.com/channels/469524606043160576/905950538816978974/1572740523339288699) [Here's the commit.](https://github.com/spanconstant5/openpilot/commit/94ba869c00653f3c416315794b31cc9c503691e5) [kai says automatic bringup still doesn't reliably track vehicle sleep](https://discord.com/channels/469524606043160576/905950538816978974/1572661925979103344), and is looking for a way to load the signer without entering programming mode.
* [Spanconstant5 reports the Corolla starting without power steering, then recovering on the next restart.](https://discord.com/channels/469524606043160576/905950538816978974/1573492057786548406) [Their later AI-assisted log review points to a Panda lease-handoff race during automatic signer startup](https://discord.com/channels/469524606043160576/905950538816978974/1574646469041066015), leaving the EPS in programming mode instead of returning to its normal application. A recovered failure, but a real loss of steering assistance; no confirmed fix follows in this discussion.
* [The Corolla's strange curve overcorrection gets a more concrete explanation.](https://discord.com/channels/469524606043160576/905950538816978974/1574110739344654367) kai's log review finds 104 one-frame lateral-control dropouts in about 50 seconds, with stock camera requests competing against openpilot. Their Camry control logs show none of those flips with stock requests blocked. Moving the physical interception point is the proposed fix; it hasn't been demonstrated on the Corolla yet.
* [Spanconstant5 posts a dashboard system-malfunction warning and reports that the comma went red and requested takeover while driving.](https://discord.com/channels/469524606043160576/905950538816978974/1575352877042507847) The cause isn't established in the follow-up. [Calvin describes the Toyota B work as "not stable yet"](https://discord.com/channels/469524606043160576/905950538816978974/1574631174352142368), despite the working drives.
* [mruno is still working with kai on the Crown port: RAM injection works, but the harness needs repinning or fixing.](https://discord.com/channels/469524606043160576/905950538816978974/1575566330780848242) This is the Crown without the driver-monitoring camera; no completed Crown drive is reported in this update.
* [raptor3x identifies their 2024 RAV4 Prime's EPS as `8965B4247000` through UDS/CarParams.](https://discord.com/channels/469524606043160576/905950538816978974/1575997798925602938) [yc tentatively identifies their patched Prime's firmware as `8965B4241000` from bytes in the binary](https://discord.com/channels/469524606043160576/905950538816978974/1576050681314545837), with a live query still needed to confirm it. [yc confirms their flashing script needed a different patch and handled the CRC](https://discord.com/channels/469524606043160576/905950538816978974/1576061664225402952). No patch result on `8965B4247000` yet; matching the model year alone isn't enough.
* [albinoelephant buys another comma in the Black Friday sale and offers to test again!](https://discord.com/channels/469524606043160576/905950538816978974/1576285060519170194) They expect an unmodified harness in a few days. Welcome back, and thanks for giving the Corolla research another go!
* [Spanconstant5 reports a large model running in their ZoomPilot work.](https://discord.com/channels/469524606043160576/905950538816978974/1576372947667386378) Another fork being explored alongside the TSS 3 port.
* [Spanconstant5 shares a branch intended to determine harness topology](https://discord.com/channels/469524606043160576/905950538816978974/1576412484057964544): [openpilot `top`](https://github.com/spanconstant5/openpilot/tree/top). [The first version aims to identify the car/harness setup and collect the information needed by the signer](https://discord.com/channels/469524606043160576/905950538816978974/1576279722084540572). They're asking for testers; this is still collector work, without demonstrated automatic porting or stock-harness compatibility.
* [Spanconstant5 asks testers to try an experimental first-time setup capture](https://discord.com/channels/469524606043160576/905950538816978974/1576664893762044057) on [openpilot `test`](https://github.com/spanconstant5/openpilot/tree/test), meant to record what the signer needs from a car, harness topology included. [albinoelephant runs it and concludes their car still needs a pin swap](https://discord.com/channels/469524606043160576/905950538816978974/1576990220791054369); software alone doesn't work around their harness.
* [LS6Taco gets a spare Tundra rack talking on the bench once they switch from CAN-FD to classical CAN.](https://discord.com/channels/469524606043160576/905950538816978974/1576853746053283902) [It came from a totaled hybrid TRD Pro and doesn't match the part number on their 2025 Limited](https://discord.com/channels/469524606043160576/905950538816978974/1576754268139167958). [They share a DataFlash dump from this second rack](https://discord.com/channels/469524606043160576/905950538816978974/1577024134788161551) and [the `T-0035-22` CUW](https://discord.com/channels/469524606043160576/905950538816978974/1577026513021177896), which [yc notes Tim already had](https://discord.com/channels/469524606043160576/905950538816978974/1577028355553755218).
* [Tim explains that EPS control lives in the Tundra's CPU1 (`…1200`) firmware, while CPU2 (`…2200`) is a redundancy check.](https://discord.com/channels/469524606043160576/905950538816978974/1577103773078261804) He never got the exploit running on CPU2, so that half of his EPS is still stock. He can't say whether that causes his lockups early in drives, and he recommends a kai-style RAM resident for anyone starting fresh.
* [Spanconstant5 reports openpilot falsely declaring the signer lost after disengagement.](https://discord.com/channels/469524606043160576/905950538816978974/1576763458211414257) A single unanswered health probe was enough to trigger it, so they now probe every 200 ms and tolerate one miss. Meanwhile, [yc reports 700 miles on their bZ4X patch without issues](https://discord.com/channels/469524606043160576/905950538816978974/1576764305876062328), [writing only the `0xB6` angle and mode](https://discord.com/channels/469524606043160576/905950538816978974/1576764804461494559).

### December 2026

* [LS6Taco gets a RAM resident running on the spare Tundra rack.](https://discord.com/channels/469524606043160576/905950538816978974/1577206542112129147) Their AI-written summary reports that the application kept streaming normally for a 20-second test, with no steering command signed yet. [A day later, 8 of 8 signing requests come back with valid MACs on the bench](https://discord.com/channels/469524606043160576/905950538816978974/1577537116718768309), after porting the Tundra into kai's resolver. [kai points out that the Tundra EPS doesn't consume `0x08A`](https://discord.com/channels/469524606043160576/905950538816978974/1577545536364613633), so the TSS 2.5-style messages are what need signing; [LS6Taco then reports signing `0x2E4`](https://discord.com/channels/469524606043160576/905950538816978974/1577559107509026857). [yc suggests the one-byte RAV4 Prime-style patch plus the existing SecOC implementation as the simpler TSS 2.5 route](https://discord.com/channels/469524606043160576/905950538816978974/1577185686392541288), at your own risk.
* [kai's RH850 Ghidra tooling is public: `kaikozlov/ghidra_rh850`.](https://discord.com/channels/469524606043160576/905950538816978974/1577514136424812605) The repo is also where kai points people for the [Corolla Rev B harness PDF](https://discord.com/channels/469524606043160576/1548501144840441977/1579326999317450863).
* [Spanconstant5 finds a repinned harness wire that was never clicked in](https://discord.com/channels/469524606043160576/905950538816978974/1577568915280629852), then [narrows their harness problem to a bad connection on one of two wires](https://discord.com/channels/469524606043160576/905950538816978974/1577876736270536877). [Their diagnostics show drops on bus 0 while the signer stays active on the other bus](https://discord.com/channels/469524606043160576/905950538816978974/1578197259382956117). A later finding suggests CAN conflicts rather than the wiring itself; see below.
* [3B1B.eth is back with a hardware ACC button simulator for longitudinal control.](https://discord.com/channels/469524606043160576/905950538816978974/1577669564219785330) [It connects to the comma over Bluetooth, and a dedicated planner in their sunnypilot build combines the stock radar with the model's output](https://discord.com/channels/469524606043160576/905950538816978974/1577915206015778931). [The car's displayed set speed moves while the comma shows the target](https://discord.com/channels/469524606043160576/905950538816978974/1577919190147276821). 3B1B.eth also [raises CAN-load latency as a risk for an EPS oracle in real traffic](https://discord.com/channels/469524606043160576/905950538816978974/1577852500361478317); [kai hasn't seen problems anecdotally and notes that TSS 2.5 cars could drop the four-frame codec](https://discord.com/channels/469524606043160576/905950538816978974/1577854168364879883). [3B1B.eth's bar for wide deployment is a signer embedded in firmware with 100% stable signatures.](https://discord.com/channels/469524606043160576/905950538816978974/1577912225987960903)
* **comma wants SecOC cars with keys to work out of the box.** [adeeb proposes listing them on comma.ai/vehicles and saving keys in persist](https://discord.com/channels/469524606043160576/905950538816978974/1577891834342936617), [starting with the RAV4 Prime and Sienna](https://discord.com/channels/469524606043160576/905950538816978974/1577891901472776245), with [a VIN-keyed dict for multiple keys](https://discord.com/channels/469524606043160576/905950538816978974/1577893060572876895). [adeeb's opendbc PR #4152, "Toyota: bring SecOc cars out of dashcam"](https://github.com/commaai/opendbc/pull/4152), opens on December 3. [adeeb says comma wouldn't upstream the RAM signer.](https://discord.com/channels/469524606043160576/905950538816978974/1577892970634674250) [Calvin writes up the community's asks for the dev call](https://discord.com/channels/469524606043160576/905950538816978974/1577912649549615184), and [is glad the doc turned the asks into PRs](https://discord.com/channels/469524606043160576/905950538816978974/1578198145941372979).
* [Calvin outlines the next TSK Manager](https://discord.com/channels/469524606043160576/905950538816978974/1577891475478552678): a TSK keyboard that validates the key against CAN messages, staying on nightly-dev, and a final step that tells people to just go drive.
* [Tim reports openpilot control on his Tundra after the first five minutes of each drive.](https://discord.com/channels/469524606043160576/905950538816978974/1577902948166533161)
* **New bounties.** [sunnyhaibin offers $500, plus signed sunnypilot gear, for openpilot on the new 4Runner](https://discord.com/channels/469524606043160576/905950538816978974/1577903860154896527). [Their criteria](https://discord.com/channels/469524606043160576/905950538816978974/1577905806479720592): lateral control able to command the ISO 11270 limits on the latest openpilot and opendbc `master`, working 100% of the time unless an OTA breaks it. [LS6Taco adds $500 for the Tundra working well.](https://discord.com/channels/469524606043160576/905950538816978974/1577914093812322396) [crazysim suggests defining levels for TSK approaches](https://discord.com/channels/469524606043160576/905950538816978974/1577905524463374378), since stability, capability and safety vary so widely.
* **LS6Taco moves to the truck.** [After about 40 attempts, the resident installs on the truck's EPS and signs against live freshness](https://discord.com/channels/469524606043160576/905950538816978974/1577920701795409921), and [the truck fingerprints](https://discord.com/channels/469524606043160576/905950538816978974/1577924670567485461). [LS6Taco confirms the bench and truck racks run the same software despite different part numbers](https://discord.com/channels/469524606043160576/905950538816978974/1577809369507041342). [The panda's Toyota SecOC TX whitelist had to allow the `0x777` oracle](https://discord.com/channels/469524606043160576/905950538816978974/1578257831881211977), and [openpilot longitudinal had to be off](https://discord.com/channels/469524606043160576/905950538816978974/1578270424871997482). [The signing loop then runs at full rate, but the EPS still rejects the MACs](https://discord.com/channels/469524606043160576/905950538816978974/1578279348182458409). [An uncleared C15E3-A2 appears](https://discord.com/channels/469524606043160576/905950538816978974/1578285089740169227), and [LS6Taco attributes it to only CPU1 having the resident](https://discord.com/channels/469524606043160576/905950538816978974/1578301081757155329).
* [kai clarifies that openpilot on TSS 3 has no stock nags](https://discord.com/channels/469524606043160576/905950538816978974/1578166896933474347): [they're tied to stock LTA, which openpilot doesn't need](https://discord.com/channels/469524606043160576/905950538816978974/1578166946631917740). [yc adds that the camera module, not the EPS, decides when to disengage](https://discord.com/channels/469524606043160576/905950538816978974/1578185452257550498).
* [Congratulations to kai on starting an internship at comma.ai!](https://discord.com/channels/469524606043160576/905950538816978974/1578202136284495965) [kai started that week](https://discord.com/channels/469524606043160576/905950538816978974/1578203304062877797), and [later appears on the openpilot 1.0 livestream](https://discord.com/channels/469524606043160576/905950538816978974/1582483185969791058).
* [yc notes that because TSS 3 runs its target-angle loop in EPS firmware, a hardcoded driver-torque override threshold drops camera commands](https://discord.com/channels/469524606043160576/905950538816978974/1578344626757050472), a better guard against arm injuries.
* [Spanconstant5 plans to freeze their Corolla branch for a winter-break test of 1,000 miles over 50 power cycles and 30 days](https://discord.com/channels/469524606043160576/905950538816978974/1578345669301903501) before calling it stable. They expect the project to shift toward adapting the signer to whoever volunteers next. [They also post AI-generated handoff summaries of this channel](https://discord.com/channels/469524606043160576/905950538816978974/1578375951618809896) ([distilled version](https://discord.com/channels/469524606043160576/905950538816978974/1578379357242531891)), [warning that they contain some hallucinations](https://discord.com/channels/469524606043160576/905950538816978974/1578376305299165306).
* [Spanconstant5 proposes disabling automatic signer bringup](https://discord.com/channels/469524606043160576/905950538816978974/1578672286251229198) unless the comma can track the car's sleep/wake cycle more reliably, and [later reports fixing the no-boot bug](https://discord.com/channels/469524606043160576/905950538816978974/1579294942373609513). [A December 9 note confirms that autobringup is disabled on the Corolla](https://discord.com/channels/469524606043160576/905950538816978974/1580126022450421841). They also post [an analysis of TSS 3 `steerSaturated` false positives](https://discord.com/channels/469524606043160576/905950538816978974/1578671435071881306).
* [LS6Taco traces C15E3 to the Tundra's CPU0 fatal-exception handler](https://discord.com/channels/469524606043160576/905950538816978974/1579009762400665661), which posts a fault pattern to the inter-core mailbox and halts; System 2 then reports C15E3. [Spanconstant5 suggests this may show the signer isn't fully portable without modification](https://discord.com/channels/469524606043160576/905950538816978974/1579010616205647943), and [yc wonders whether it relates to Tim's five-minute fault](https://discord.com/channels/469524606043160576/905950538816978974/1579019374377967658).
* **mruno sorts out the Crown harness.** [A passive census on a Rev A repin gives the same split as the earlier Molex-side repin](https://discord.com/channels/469524606043160576/1548501144840441977/1579174013064843416), with the FRC's `0x08A` on the chassis side. [kai confirms the Crown wants the Corolla Rev B layout](https://discord.com/channels/469524606043160576/1548501144840441977/1579326999317450863). [On Rev B, the Crown fingerprints, relay-open traffic splits cleanly, and the signer self-test passes on the second arming attempt](https://discord.com/channels/469524606043160576/1548501144840441977/1581466943712403557). [A 15-minute drive never engaged because calibration went invalid](https://discord.com/channels/469524606043160576/1548501144840441977/1581466983176741090). It did show the signer answering throughout with no panda faults, and [a stock braking event consistent with forwarded FRC requests reaching the brakes](https://discord.com/channels/469524606043160576/1548501144840441977/1581467048268005549).
* [LS6Taco reports end-to-end signing and acceptance on the Tundra, with LTA normal at 124 Hz and no authentication DTC](https://discord.com/channels/469524606043160576/905950538816978974/1579326753338564619); C15E3 remains. [A small resident on the second CPU briefly looks like the fix](https://discord.com/channels/469524606043160576/905950538816978974/1579393446198902865) [but isn't](https://discord.com/channels/469524606043160576/905950538816978974/1579394508431425547), though [it confirms that code runs on that CPU](https://discord.com/channels/469524606043160576/905950538816978974/1579572785305493666). [yc notes a reflash is easy once you have code execution; it comes down to risk tolerance.](https://discord.com/channels/469524606043160576/905950538816978974/1579573150260133929)
* [DaBossJL's TSK Manager attempt on a 2024 RAV4 Prime doesn't work](https://discord.com/channels/469524606043160576/905950538816978974/1579626983455727747); [Calvin confirms TSK Manager doesn't support it](https://discord.com/channels/469524606043160576/905950538816978974/1579627359089201233). [raptor3x has the EPS patch ready but holds off, hoping for a less risky path](https://discord.com/channels/469524606043160576/905950538816978974/1579629647518498942). [Their AI-assisted trace finds that `8965B4247000` keeps its SecOC key in the ICU/HSM keystore](https://discord.com/channels/469524606043160576/905950538816978974/1579885945870749749), referenced only by slot, which [yc says matches what they saw](https://discord.com/channels/469524606043160576/905950538816978974/1579886380006248571).
* [yc says the bZ4X runs very well with their firmware mod but won't publish it](https://discord.com/channels/469524606043160576/905950538816978974/1579672568078663760). [The bZ4X angle limit is about 100°](https://discord.com/channels/469524606043160576/905950538816978974/1579990964682891265); [right-angle turns work at 220°](https://discord.com/channels/469524606043160576/905950538816978974/1579991417437294726), but only by writing CRC-protected tables in the bootloader region, [which gave yc a bricking scare](https://discord.com/channels/469524606043160576/905950538816978974/1579992255840649518). [hrngylime](https://discord.com/channels/469524606043160576/905950538816978974/1579655511798718585) and [Derek](https://discord.com/channels/469524606043160576/1226559486160801823/1581782246640062678) offer to help with the bZ4X.
* [LS6Taco now finds the Tundra EPS accepting their signed stream](https://discord.com/channels/469524606043160576/905950538816978974/1580030993916764211) (no `steerFault`), but C15E3-A2 and U023A-87 stay active and can't be cleared. [C15E3 turns out to be a real CPU0 ECC error that latches before the resident runs](https://discord.com/channels/469524606043160576/905950538816978974/1580100635112767600), and [LS6Taco begins to doubt a RAM resident can work on a dual-CPU EPS](https://discord.com/channels/469524606043160576/905950538816978974/1580156634972291165). [Camera passthrough clears the PCS light](https://discord.com/channels/469524606043160576/905950538816978974/1580381830476202225), [but only without the resident](https://discord.com/channels/469524606043160576/905950538816978974/1580423773398503435).
* **raptor3x gets lateral working on a 2024 RAV4 Prime with no permanent EPS modification!** [Their RAM-resident analysis first hits a dead end](https://discord.com/channels/469524606043160576/905950538816978974/1580324476510535721), but [Spanconstant5's handoff documents show a way forward](https://discord.com/channels/469524606043160576/905950538816978974/1580329525793919067). [The signer works by December 10](https://discord.com/channels/469524606043160576/905950538816978974/1580613874464464936), and [lateral works on December 11](https://discord.com/channels/469524606043160576/905950538816978974/1580821570698477619). [raptor3x later adds a deployer, a guide and retargeting notes for other EPS calibrations](https://discord.com/channels/469524606043160576/905950538816978974/1581044922751000669), plus [a startup GUI for arming](https://discord.com/channels/469524606043160576/905950538816978974/1581061461218824354). Calibration must match, but there's no brick risk like a flash. [They find openpilot far better than TSS 2.5+](https://discord.com/channels/469524606043160576/905950538816978974/1581056323267854368), and [later realize openpilot longitudinal had been running too](https://discord.com/channels/469524606043160576/905950538816978974/1581809711706284043). [yc notes that the openpilot RAV4 Prime target uses torque LKA rather than angle LTA messages](https://discord.com/channels/469524606043160576/905950538816978974/1580862569034289233). [Without constant power, raptor3x loads the resident from not-ready-to-drive mode](https://discord.com/channels/469524606043160576/905950538816978974/1581815073263984736), while [Spanconstant5 arms with a button and catches the EPS at startup](https://discord.com/channels/469524606043160576/905950538816978974/1581814972877381786). [ophsvfohu, who has a 2025 US RAV4 Prime, shares their details with Calvin](https://discord.com/channels/469524606043160576/905950538816978974/1580827395898871818), and [Calvin warns them that this is still very alpha](https://discord.com/channels/469524606043160576/905950538816978974/1581055135495356608).
* [LS6Taco finds the Tundra resident was signing with its own freshness counter](https://discord.com/channels/469524606043160576/905950538816978974/1580755884735471718) instead of the EPS's. [Switching to angle (LTA) control clears the PCS light, leaving only the amber EPS lamp](https://discord.com/channels/469524606043160576/905950538816978974/1580841648563294319). [Tim finds LTA works best on his Tundra except for windup after turns beyond about 94°](https://discord.com/channels/469524606043160576/905950538816978974/1581445463335247975), and [yc says LTA angle control is very smooth once tuned](https://discord.com/channels/469524606043160576/905950538816978974/1581470418575818835).
* **The Corolla's "harness fault" may really be a CAN-bus conflict.** [Spanconstant5 starts chasing bus errors again](https://discord.com/channels/469524606043160576/905950538816978974/1580754256422637709), and their log review finds that their repin leaves the camera and the vehicle network on the same bus. openpilot's signed `0x08A` then collides with the camera's own `0x08A`, causing error bursts, bus-off, and "CAN Bus Disconnected." That may account for much of the trouble earlier attributed to bad wiring. [Spanconstant5 writes custom panda firmware as a stopgap](https://discord.com/channels/469524606043160576/905950538816978974/1581079599817818133): it resets the CAN core when a frame contends with the same ID from another node, plus a probe that recovers from these errors while the signer is live. [They had to rewrite panda firmware for the signer](https://discord.com/channels/469524606043160576/905950538816978974/1582826281286770850) and [ask kai whether he sees the same conflicts over who talks on the bus](https://discord.com/channels/469524606043160576/905950538816978974/1582606112958447808). The proper fix is rewiring to kai's layout, which keeps the camera's `0x08A` on its own bus.
* [LS6Taco concludes that C15E3 is structural for the cold-boot-race RAM approach](https://discord.com/channels/469524606043160576/905950538816978974/1581610453526908948): the faulting read happens before any injected code runs, and clearing it needs a key cycle that also wipes the resident. [A sweep finds CPU12 has no CAN address of its own and is reachable only through CPU11 at `0x7A1`](https://discord.com/channels/469524606043160576/905950538816978974/1581752241512251455). [Their help-wanted writeup](https://discord.com/channels/469524606043160576/905950538816978974/1581926242058510336) gets [a reply from Chaim arguing that a persistent CPU1-only signer could avoid C15E3, and cautioning against patching CPU2's redundancy monitor](https://discord.com/channels/469524606043160576/1581952540675805219/1581954514825781330).
* [Toyota's press release says the 2027 Sienna goes straight to TSS 4.0](https://discord.com/channels/469524606043160576/905950538816978974/1582047673790373929). [Spanconstant5 notes there isn't a harness connector for those cars yet.](https://discord.com/channels/469524606043160576/905950538816978974/1582058584651468944)
* [Spanconstant5 shares `2025fwpatch`](https://discord.com/channels/469524606043160576/905950538816978974/1582495312084472008), a 3B1B.eth-style firmware patch. [albinoelephant says it worked on their EPS only after many retries](https://discord.com/channels/469524606043160576/905950538816978974/1582495775345221695), and [kai warns that patching is how Tim broke his EPS](https://discord.com/channels/469524606043160576/905950538816978974/1582498824478265365). [yc adds that Tim's error state only appears live in the car, and the patch bytes are untested with a second CPU](https://discord.com/channels/469524606043160576/905950538816978974/1582515389508751462).
* [LS6Taco erases and reinstalls the application on the spare Tundra rack without faults](https://discord.com/channels/469524606043160576/905950538816978974/1582529416557232199) and [plans a persistent resident in CPU1 flash](https://discord.com/channels/469524606043160576/905950538816978974/1582531134133239831), so CPU1 never goes offline during a boot race. [The bench rack is later bricked](https://discord.com/channels/469524606043160576/905950538816978974/1582660169068978207); [a replacement is on the way](https://discord.com/channels/469524606043160576/905950538816978974/1582772067340783657), and [LS6Taco will try an RS232 connection to the chip](https://discord.com/channels/469524606043160576/905950538816978974/1582803165080715435).
* **openpilot 1.0 and TSK cars.** [The release announcement lists the 2024–26 Sienna](https://discord.com/channels/469524606043160576/905950538816978974/1582501730497732670) via [opendbc #3901](https://github.com/commaai/opendbc/pull/3901). [Calvin clarifies that the release branch doesn't support TSK cars yet; kai is working on it, maybe early next year, and until then it's `commaai/nightly-dev` or forks](https://discord.com/channels/469524606043160576/1582501730497732670/1582506217224544377). [Extraction remains up to owners.](https://discord.com/channels/469524606043160576/1582501730497732670/1582506655055351879) [Jim reports a smooth comma four install on a 2026 Sienna Limited following the documented process.](https://discord.com/channels/469524606043160576/1582501730497732670/1582545275199823943)
* [Spanconstant5 maps TSS 3 blind-spot monitoring to `0x3F6` on bus 0, the same signal as TSS 2](https://discord.com/channels/469524606043160576/905950538816978974/1582588966966661211), and [reports BSM working in sunnypilot, with the car checking its surroundings before automatic lane changes](https://discord.com/channels/469524606043160576/905950538816978974/1582930749290717195). [The Corolla's detection window is too conservative for Chicago traffic.](https://discord.com/channels/469524606043160576/905950538816978974/1582931978397814805)
* [Spanconstant5 opens ZoomPilot PR #39, "Toyota Corolla TSS3 signer for ZoomPilot"](https://github.com/zoompilot/zoompilot/pull/39), on December 16. It brings the Corolla RAM-signer port to the ZoomPilot fork; it is still open and experimental, not general Corolla support.
* **More volunteers.** [Tapu Cosmo plans to buy a comma and port it to their Prius](https://discord.com/channels/469524606043160576/905950538816978974/1578172257761497324), [willflanman offers a passive topology/firmware capture from a Japan-built 2023 Corolla gas sedan (`JTDP4`)](https://discord.com/channels/469524606043160576/905950538816978974/1582605526729236663), and [kaizen wants to port their 2023 Lexus NX350h](https://discord.com/channels/469524606043160576/905950538816978974/1582493292728426527). [Mauricio asks about a Spanish-registered 2024 European RAV4 Hybrid](https://discord.com/channels/469524606043160576/905950538816978974/1579984106656370700); [crazysim notes the repair manual already indicates TSK](https://discord.com/channels/469524606043160576/905950538816978974/1579989761123164243), but there are no logs yet.
* **LS6Taco gets openpilot steering a 2022+ Tundra with an EPS firmware patch!** [LS6Taco maps the programming pads for both EPS MCUs](https://discord.com/channels/469524606043160576/905950538816978974/1582999164684341319), though [yc expects the locked flash interface to block a direct reflash](https://discord.com/channels/469524606043160576/905950538816978974/1583033899884220429). [The replacement bench rack has different calibration IDs from the old one](https://discord.com/channels/469524606043160576/905950538816978974/1583679106007179275). [yc suggests starting with the one-byte RAV4 Prime patch](https://discord.com/channels/469524606043160576/905950538816978974/1583703063217045535): [CPU12 runs it first](https://discord.com/channels/469524606043160576/905950538816978974/1583732885104365569), then [both CPUs, flashing CPU12 through CPU11 and then CPU11 itself](https://discord.com/channels/469524606043160576/905950538816978974/1583767623987101727), and [the patched images survive about 40 cold boots](https://discord.com/channels/469524606043160576/905950538816978974/1583779255580491778). [On December 19 the flash goes onto the truck](https://discord.com/channels/469524606043160576/905950538816978974/1583969217034854514), and [lateral works](https://discord.com/channels/469524606043160576/905950538816978974/1584043285603684605). [LS6Taco publishes the tools and writeup as `davispitts/openpilot-tundra-secoc`](https://discord.com/channels/469524606043160576/905950538816978974/1584602235181203589), without Toyota firmware or keys. Longitudinal is still stock. [Spanconstant5 urges that EPS flashing fail closed at every step](https://discord.com/channels/469524606043160576/905950538816978974/1583907055490564299) and [cautions that payloads may depend on the exact firmware](https://discord.com/channels/469524606043160576/905950538816978974/1584620421997666435).
* [openpilot steers the Tundra with torque on `STEERING_LKA`, not LTA angle](https://discord.com/channels/469524606043160576/905950538816978974/1584802986344054856), and [runs out of torque in some corners](https://discord.com/channels/469524606043160576/905950538816978974/1584804586429091892). [sunnyhaibin warns that LTA faults at low speed on big turns](https://discord.com/channels/469524606043160576/905950538816978974/1584804505952849951).
* **LS6Taco turns to Tundra longitudinal.** [A RAM signer for cruise commands would trip C15E3 again, and the engine ECU is off limits](https://discord.com/channels/469524606043160576/905950538816978974/1584295408522494204), so [the plan is the RAV4 Prime patch plus a CPU11 signer for `0x183` only](https://discord.com/channels/469524606043160576/905950538816978974/1584296500643635201). [They also look for a SecOC ECU without an HSM to pull the key from](https://discord.com/channels/469524606043160576/905950538816978974/1584314402319106101), using [Toyota bulletins that list which ECUs need a security key](https://discord.com/channels/469524606043160576/905950538816978974/1584317412508176530), though [3B1B.eth says every Toyota SecOC part uses an RH850 with a built-in HSM](https://discord.com/channels/469524606043160576/905950538816978974/1584378477845684265). [After a dealer rekeys a replacement radar, LS6Taco has `.cuw` update files for the radar and forward camera](https://discord.com/channels/469524606043160576/905950538816978974/1584737854767108259). [kai notes they must be decrypted first](https://discord.com/channels/469524606043160576/905950538816978974/1584738389146738729); [the EPS `.cuw` could be decrypted only because a glitched dump supplied the keys](https://discord.com/channels/469524606043160576/905950538816978974/1584740483752665342), and [there's no FRC or radar dump](https://discord.com/channels/469524606043160576/905950538816978974/1584738550233170011). [Calvin credits blurbdust with the `.cuw` decrypter.](https://discord.com/channels/469524606043160576/905950538816978974/1584789145358962911)
* [kai expects the openpilot release branch to support TSK cars by January](https://discord.com/channels/469524606043160576/905950538816978974/1584003231732990035), answering [Calvin's question](https://discord.com/channels/469524606043160576/905950538816978974/1583931672175313037).
* **Subaru research gets its own thread.** [rattail98 reports that 2023–25 Subarus use the same JASPAR SecOC format as Toyota](https://discord.com/channels/469524606043160576/1543825920446566401/1583769017103941714), with `0x3D5` as the sync frame, and suggests the DENSO gateway and engine ECU as easier targets than the camera. [jsalzy's 2026 Outback logs show the car following the camera's signed `0x11E` steering command over openpilot's](https://discord.com/channels/469524606043160576/1543825920446566401/1583838780165591102), and [`0x11E` shares the SecOC layout](https://discord.com/channels/469524606043160576/1543825920446566401/1583841194042204292). [rattail98 confirms `0x3D5` ticks once a second like Toyota's](https://discord.com/channels/469524606043160576/1543825920446566401/1584779835526611069), so opendbc's SecOC code may mostly apply and the key is the blocker. [mono](https://discord.com/channels/469524606043160576/1543825920446566401/1584015548394770554), [BonkOif](https://discord.com/channels/469524606043160576/1543825920446566401/1584290285842604203) and [The0therZ](https://discord.com/channels/469524606043160576/1543825920446566401/1584778376474787841) offer cars and data.
* [Spanconstant5 explains why signer auto-arm was removed](https://discord.com/channels/469524606043160576/905950538816978974/1584462284028125298): [it misread the hybrid's sleep/wake cycle, mistimed the boot race, and left the EPS in programming mode](https://discord.com/channels/469524606043160576/905950538816978974/1584831318972301353). [The manual signer is now on the main settings menu.](https://discord.com/channels/469524606043160576/905950538816978974/1584464096617697300) [They also report 13% of steering commands dropped on the Corolla, with a fix they hope brings that below 1%.](https://discord.com/channels/469524606043160576/905950538816978974/1584962022750163056)
* [raptor3x finds openpilot on their 2024 RAV4 Prime a big improvement over stock LTA](https://discord.com/channels/469524606043160576/905950538816978974/1584985444783886449), especially on poorly marked and winding roads.
* **More owners and questions.** [Arze posts a read-only UDS dump of an Australian 2025 HiAce](https://discord.com/channels/469524606043160576/905950538816978974/1584365004805644350) showing SecOC on CAN-FD, and [Calvin points them to the TSK Dumper](https://discord.com/channels/469524606043160576/905950538816978974/1584371545839509578). [Laskar wants to help with a 2026 Lexus TX](https://discord.com/channels/469524606043160576/905950538816978974/1584327932690833409), but [no one has requested a Toyota C harness yet](https://discord.com/channels/469524606043160576/905950538816978974/1584347200849453181). [Maddy volunteers a 2024 Prius XLE](https://discord.com/channels/469524606043160576/905950538816978974/1583556112601317609). [Spanconstant5 finds the 2026 RAV4 PHEV is TSS 4 with its computer under the driver's seat](https://discord.com/channels/469524606043160576/905950538816978974/1585009958850789378), which [Calvin calls a problem for the harness](https://discord.com/channels/469524606043160576/905950538816978974/1585010203596816581). [Calvin calls the 2027 Sienna a wild card](https://discord.com/channels/469524606043160576/905950538816978974/1583334517807124481). [crazysim explains how to check a car in the repair manual](https://discord.com/channels/469524606043160576/905950538816978974/1584907529811533867): if a replaced part needs an ECU security key update, the car has TSK.

---

[^1]: This is an image of the CAN BUS traffic on a RAV4 Prime. The "checksum" for the Lane Keep Assist messages are now very high in entropy, indicative of some sort of signing or encryption being used.

[^2]: As a shameless plug, do you like those real-time updating embedded values from the Google Spreadsheet up there for the bounty and vote tracker? I made [cellshield.info](https://cellshield.info) for that and other non-security key related uses. Check it out and let me know outside of this discussion if you have any comments!

[^3]: Speculated from TechInfo lookup. TechInfo lookup is looking at Toyota's Techinfo site (payment required, minimum ~$25) and seeing if replacing the "Object recognition camera" / "Forward recognition camera" requires an ECU Security Key update. https://discord.com/channels/469524606043160576/524327905937850394/894262224552624228

[^4]: gregjhogan stated that the first byte of a UDS firmware version is not a bootloader version. https://discord.com/channels/469524606043160576/905950538816978974/1273746993394487376
    > The first byte returned when reading the firmware versions using UDS read data by id isn't part of the version number, it is how many applications are running on the ECU (for example if it has two cores, there may be a separate application running on each core) and it tells you how many you can extract from the rest of the data returned.
