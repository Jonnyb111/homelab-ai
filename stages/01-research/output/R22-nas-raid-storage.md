# R22: NAS with RAID for the brain store and backups
Researched: 2026-11-28 · Status: current (prices stale after ~2026-12-28) · Provenance: second-hand (price trackers, retailer snapshots; some undated)

## 4-bay NAS candidates
| NAS | Price seen | Network | Notes | Source |
|---|---|---|---|---|
| **UGREEN DXP4800 Plus** | $729.99 list (2026-10-23); sales ~$584–657 | **10GbE + 2.5GbE** | best hardware per dollar in reviews | [UGREEN](https://ai.ugreen.com/products/ugreen-nasync-dxp4800-plus-nas-storage) · [starryhope](https://www.starryhope.com/nas/best-4-bay-nas/) |
| UGREEN DXP4800 GT | $659.99 list (June 2026) | | | [starryhope](https://www.starryhope.com/nas/ugreen-vs-synology/) |
| Synology DS925+ | ~$700–799 ($771.30 on 2026-11-03) | 2× 2.5GbE (10GbE needs a card) | best software (DSM) | [tech-insider](https://tech-insider.org/synology-ds925-plus-vs-ugreen-dxp4800-plus-2026/) · [cloudzat tracker](https://cloudzat.com/nas-price-tracker/) |
| DIY TrueNAS (ZFS) | varies | any | most control (ZFS snapshots/RAIDZ); more work | — |

## Drives (shortage era: HDD prices up ~46–50% since Sept)
| Drive | Price seen | $/TB | Source |
|---|---|---:|---|
| Seagate Exos X24 24 TB | ~$800 | ~$33 | [hddhunt Nov 2026](https://hddhunt.com/blog/best-hard-drive-deals-november-2026/) |
| IronWolf Pro 24 TB | $859.99 | ~$35.8 | [TechRadar](https://techradar.com/pro/seagate-ironwolf-pro-and-wd-red-pro-nas-drives-are-all-discounted-heres-why-id-buy-the-most-expensive-model) (undated) |
| IronWolf Pro 20 TB / WD Red Pro 20 TB | $419.99 / $575 | ~$21 / ~$29 | Newegg search snapshots (**undated, verify**) |
| Refurbished enterprise | — | ~$27–30 | hddhunt |
| Avoid: plain **WD Red** (SMR) | | | use Red Plus/Pro (CMR) |
Context: [Tom's Hardware, HDD prices +46%](https://www.tomshardware.com/pc-components/hdds/hard-drive-prices-have-surged-by-an-average-of-46-percent-since-september-iconic-24tb-seagate-barracuda-now-usd500-as-ai-claims-another-victim)

## RAID choices (4 bays)
| Layout | Usable of 4 × N TB | Survives |
|---|---|---|
| RAID 10 / 2× mirror | 2N | 1 drive per mirror |
| **RAID 5 / RAIDZ1** | 3N | 1 drive |
| **RAID 6 / RAIDZ2** | 2N | any 2 drives (safer for big drives with long rebuilds) |
**RAID is not a backup.** It protects against a drive failure, not deletion, ransomware or a bad weight edit. With data staying local (REQ-12), keep **snapshots** (ZFS/Btrfs) plus a second copy (e.g. an external drive rotated or kept elsewhere in the house).
