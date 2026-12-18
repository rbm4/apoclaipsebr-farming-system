# Zombie kill points audit

**The current `ZKC_ServerHandler.lua` records one kill for every eligible zombie death, including Nemesis.** Nemesis still declares a flat **+50** bonus, and Regions still contains the trait formula. The current kill handler reads the attacker and adds `1` to the player's count in both the immediate and deferred attribution paths. `ZKC_Config.enabled` is `true`. [Kill handler](C:/Users/ricar/Zomboid/Workshop/apocbr/Contents/mods/ApocalisebrPack/42.14/media/lua/server/ZKC_ServerHandler.lua:125) · [ZKC config](C:/Users/ricar/Zomboid/Workshop/apocbr/Contents/mods/ApocalisebrPack/42.14/media/lua/shared/ZKC_Config.lua:2)

| Zombie property | Lua field | Historical extra points | Extra points recorded now |
| --- | --- | ---: | ---: |
| Nemesis boss module | `nemesis` → `stats.killBonus = 50` | **+50** flat (**51 total**) | **0** (**1 total**) |
| Other registered module with a flat bonus | `stats.killBonus` | Configured value, minimum 0 | 0 |
| Sprinter | `isSprinter` | +3 | 0 |
| Tough | `isTough` | +3 | 0 |
| Navigation | `hasNavigation` | +2 | 0 |
| Hawk vision | `hawkVision` | +1 | 0 |
| Pinpoint or good hearing | `pinpointHearing` or `goodHearing` | +1 | 0 |
| Superhuman strength | `isSuperhuman` | +1 | 0 |
| Long memory | `hasMemoryLong` | +1 | 0 |
| Resistant | `isResistant` | +1 | 0 |
| Configured hit limit | `maxHits` | `floor(maxHits / 2)` (e.g. 10 hits → +5) | 0 |
| Shambler | `isShambler` | −3 | 0 |
| No memory | `hasMemoryNone` | −2 | 0 |
| Poor or bad vision | `poorVision` or `badVision` | −1 | 0 |
| Poor or bad hearing | `poorHearing` or `badHearing` | −1 | 0 |
| Fragile | `isFragile` | −1 | 0 |
| Weak | `isWeak` | −1 | 0 |
| Short memory | `hasMemoryShort` | −1 | 0 |

The old score was **1 base point + the bonus**. Ordinary trait adjustments stacked, each grouped `or` condition counted once, and the sum of the adjustments had a floor of zero. A module's flat bonus replaced the trait sum, so Nemesis's toughness, speed, hit limit, and other traits did not stack on top of its +50. The same formula is present in the Regions `42.14` and `42.18` source trees. [Nemesis module registration](Z:/git/Github/apocalipsebr-projeto-nemesis/ApocalipseBrProjetoNemesis/common/media/lua/server/ApocNemesisBossSpawner.lua:569) · [Regions 42.14 bonus formula](Z:/git/Github/apocalipse-br-regioes/Apocalipsebr-regions/42.14/media/lua/shared/RegionManager_ZombieShared.lua:840) · [Regions 42.18 bonus formula](Z:/git/Github/apocalipse-br-regioes/Apocalipsebr-regions/42.18/media/lua/shared/RegionManager_ZombieShared.lua:840)

**Where the scoring was disconnected.** The Regions `42.14` client still reads `Apocalipse_TSY_KillBonus` and tries to pass `1 + bonus` to `ZKC_Main.recordKill`. Pack commit `16342b30` on 2026-09-29 removed `ZKC_Main.lua`, leaving that guarded call without its consumer in the current pack. The server publisher introduced in `e53848c5` on 2026-11-04 sends `ZombieKillsRecorded.v1` with a count only. The checked-out manager uses that count directly for rankings and multiplies it by the standard currency multiplier for rewards. It receives no traits or boss fields. [Legacy Regions death callback](Z:/git/Github/apocalipse-br-regioes/Apocalipsebr-regions/42.14/media/lua/client/RegionManager_ZombieClient.lua:927) · [Current publisher](C:/Users/ricar/Zomboid/Workshop/apocbr/Contents/mods/ApocalisebrPack/42.14/media/lua/server/ZKC_ServerHandler.lua:85) · [Manager kill accounting](Z:/git/Github/apocalipsebr-manager/manager/src/main/java/com/apocalipsebr/zomboid/server/manager/application/service/ZombieKillEventService.java:50)

This is a source and Git history audit of the local checkouts. Decompiled Build 42 code confirms that `IsoZombie.onKilled` fires `OnZombieDead`. Live server deployment and in-game payouts were not tested. [Vanilla death event](Z:/Downloads/ZomboidDecompiler/ZomboidDecompiler/bin/output/source/zombie/characters/IsoZombie.java:5432)
