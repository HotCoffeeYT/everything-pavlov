# Reference: IDs, Game Modes, Maps, RCON

From pavlovwiki (`ItemIDs`, `Setting_up_a_dedicated_server`, `Rcon_Overview_and_Commands`, `Vehicles`) and mod.io "All Pavlov ids". **[V]** Item IDs are the **PC/base-game set**; Shack availability of each item may differ [?]. Use RCON `ItemList` on a live Shack server for the authoritative list.

## Game mode IDs (Game.ini `GameMode=` / RCON SwitchMap)
DM, KOTH, GUN (gun game), OITC, SND, TANKTDM (WW2 TDM), TDM, TTT, TTTclassic, WW2GUN, ZWV (zombie wave), HIDE (The Hidden), INFECTION, PUSH, PH (prop hunt). Custom: `UGC<id>` of a Gamemode UGC. Custom-mode maps override the mode.

## Default map IDs

| Availability | IDs |
|---|---|
| Listed by the wiki | datacenter, sand, bridge, containeryard, siberia (Prison Break), hospital (Zombies), killhouse, range, tutorial, santorini, station, industry |
| Shack only | ogcontainers, haguenau, foundation |
| Listed as PC only | stalingrad_night, santorini_night, sand_night, station_night, industry_night, bunker |

`stalingrad` was listed as PC only, but Update 34.2 patch notes (28 October 2026) mention it on Shack.

## Item IDs
- **Pistols**: 1911, 57, cet9, de, goldengun, luger, m9, revolver, silentcet9, sock, tokarev, webley
- **SMGs**: ak, ar9, detectivesmg, kross, mp40, mp5, p90, ppsh, skorpion, smg, sten, thompson, uzi
  - Not on the wiki list: `ppsh_drum` and `thompson_drum`, drum-magazine variants named for modders in [Pavlov's Steam announcements](https://steamcommunity.com/app/555160/announcements/) [?] (not yet spawned in game; added 2026-12-10). The Modkit has `hand_PPSH41_hand_MagazineDrum` hand animations but no drum item assets [E]. `Pavlov_GameLogic.SpawnItemWRef` returns `bSuccessful`, so a mod can fall back to the plain id. A Modkit Wizard says the wiki's ItemIDs page is current except for the drum SMGs and the gas grenades [?] (Pavlov Discord #ue5-help or #shack-modding, 2025-06..2025-08; Added 2026-12-22).
- **Shotguns**: autoshotgun, drumshotgun, sawedoff, shotgun, trenchgun
- **Rifles**: ak12, ak47, akshorty, ar, aug, autosniper, g43, galul, m16, m1garand, sks, stg44, svt40, vanas
- **LMGs**: bar, bren, dp27, lmga, mg42, pkm, tankmg
- **Snipers**: antitank, awp, hunting, kar98, leeenfield, mosin, scur, springfield, vzz
- **Launchers**: rl_m1a1, rl_panzer, rl_piat, rl_rpg, tankturret
- **Knives**: knife, tttknife, ww2knife; **Other weapons**: flaregun, newtonlauncher, taser, tranqgun
- **Attachments**: acog, bayonet_{kar98,leeenfield,m1garand,mosin,springfield,trenchgun}, canted_reddot, flashlight_rifle, grip_angled, grip_vertical, holo, laser_pistol, laser_rifle, reddot, reddot_pistol, scope, scope_{kar98,leeenfield,mosin,springfield}, supp_pistol, supp_rifle
- **Meds**: adrenaline, bandage, medkit, painkillers, syringe, ww2bandage, ww2medkit, ww2painkillers, ww2syringe
- **Grenades**: flash, flash_aurora, flash_ru, grenade, grenade_{aurora,dis,ger,ru,svt,us}, smoke, smoke_{ger,ru,svt,us}
- **Mines**: antipersonnelmine, antitankmine, tripalarm
- **Ammo**: ammo_pistol, ammo_rifle, ammo_shotgun, ammo_smg, ammo_sniper, ammo_special, ammocrate
- **Misc**: armour, ballisticsshield, boltcutters, cloakdisrupter, crowbar, dnascanner, handcuffs, healthstation, kevlarhelmet, keycard, lockpick, monocular, pickaxe, pipe, pliers, pushBomb, repairtool, skinhelmet_{ger,svt,us}, snowball, teleporter, tttc4
- **Skins**: aurora, clown, cop, farmer, german, kevin, naked, nato, nato1-4, prisoner, russian, russian1-4, soviet, us
- **Vehicles (health)**: atv 400, kubel 750, motorcycle 400, panzer 1000, sherman 1000, t34 1000, tiger 1500, truck 750, willys 750, willys_svt 750
- **TTT roles (case sensitive)**: Innocent, Traitor, Detective, Mercenary, Glitch, Assassin, Jester, Survivalist, Sheriff, Tank, LoneWolf, Zombie, Hypnotist, Soulmate, Psychopath

## Attachment prices (wiki `Attachments`)
Angled/vertical grip $300, pistol sight/red dot/holo/canted/rifle suppressor/rifle laser/flashlight $500, ACOG/8x $400, pistol suppressor $250, pistol laser $400.

## RCON
- TCP, default port 9100 (also open 7777 and 8177). Server sends a password request; client replies with **lowercase hex MD5 of the password**, no newline; reply `Authenticated=1` or `0`. Replies are JSON `{"Command","Comment","Successful", ...}`. Placeholders: [UniqueID] = SteamID64 (PC) / **Oculus username (Shack)**; [TeamID] 0 blue, 1 red. Use open-source RCON tools only (some hosted tools steal passwords).
- Commands: Help, AddMapRotation, RemoveMapRotation, MapList, SwitchMap, RotateMap, AddMod, RemoveMod, ModeratorList (admin list), UGCAddMod/UGCRemoveMod/UGCClearModList/UGCModList, Ban, Unban, Banlist, Kick, Kill, Slap, Gag, Teleport, SwitchTeam, GiveItem, GiveAll, GiveCash, GiveTeamCash, SetCash, SetPlayerSkin, ItemList, InspectAll/InspectPlayer/InspectTeam, ServerInfo, SetMaxPlayers, SetPin, SetTimeLimit, UpdateServerName, SetLimitedAmmoType, SetBalanceTableURL, SetBotsEnabled, ShowNametags, EnableCompMode, EnableVerboseLogging, EnableWhitelist, PauseMatch, ResetSND, ClearEmptyVehicles, RefreshList, ShutdownServer, Disconnect, TTT*: TTTAlwaysEnableSkinMenu, TTTEndRound, TTTFlushKarma, TTTGiveCredits, TTTPauseTimer, TTTSetKarma, TTTSetRole. Parameter details: wiki page `Rcon_Overview_and_Commands`.
- Most RCON commands have a Blueprint equivalent for mods, for example `GiveItem` → **Spawn Item** [?] (Modkit Wizard, Pavlov Discord #shack-modding, 2026-06; Added 2026-12-22). Look up the node in the [API reference](../scripting/pavlov-api-verified-from-editor.md).
- More community statements [?] (Modkit Wizards and moderators, Pavlov Discord #ue5-help or #shack-modding; Added 2026-12-22):
  - There are no Blueprint nodes for the server password, the server's maximum player count, or most built-in Pavlov commands (2026-04..2026-07, 2026-07..2026-12).
  - Custom RCON commands (handled by the GameLogic's custom RCON command event) show "fail" in Arctic's RCON tool, because a custom command cannot return a result (2026-03..2026-06).
  - Map rotation from inside a mod: call RCON over HTTP, as the source mod `DarkAt26/RconInteractionForMods` does; commands stop working once the round state is Ended (2026-06..2026-09). HTTP needs a community server ([HTTP](../scripting/pavlov-api-verified-from-editor.md#http-jsonutils-plugin)).
  - No RCON command moves a player to another server; a console command run from Blueprint reportedly can (2025-06..2025-08).
  - A limited-ammo option that limits only special ammo (RPG, .50) reportedly exists (2025-08..2025-09).

## Pavlov TV API
Custom OBS/stream overlays: wiki page `Pavlov_TV_API` (PC spectate/PAV TV); not Shack-specific [not read in depth].

## Server browser API
`https://prod2-shack-pavlov-ms.vankrupt.net/servers/v2/list/<version>/oculus/0/0/0/all` returns the Shack server list for one game version (wiki).
