# DotaFlow API dumps

[DotaFlow](https://dotaflow.com) collects Steam Web API responses, Steam app metadata, game news and Dota 2 datafeed
snapshots. Paths below are relative to the root
of [DotaFlow/steam_api_dumps](https://github.com/DotaFlow/steam_api_dumps).

## Where to start

| Data                             | Example                                                                                                  |
|----------------------------------|----------------------------------------------------------------------------------------------------------|
| Current Dota 2 client version    | [Dota2/public/GetClientVersion.json](Dota2/public/GetClientVersion.json)                                 |
| Deadlock client version history  | [Deadlock/public/_VersionsHistory.json](Deadlock/public/_VersionsHistory.json)                           |
| Counter-Strike 2 app metadata    | [CounterStrike2/public/730_Client_SteamAppInfo.json](CounterStrike2/public/730_Client_SteamAppInfo.json) |
| Dota 2 patch list                | [web/dota2.com/patches/_PatchesList.json](web/dota2.com/patches/_PatchesList.json)                       |
| Counter-Strike 2 news in English | [web/steamEvents/730/_News_english.json](web/steamEvents/730/_News_english.json)                         |

Changes are published automatically. Each snapshot reflects the latest data recorded for that file. Different sources
have different update schedules. Use the Git history to compare snapshots.

## Steam apps and environments

| Directory                                          | Client app ID | Server app ID |
|----------------------------------------------------|--------------:|--------------:|
| [Dota2/public/](Dota2/public/)                     |           570 |        373310 |
| [Dota2/staging/](Dota2/staging/)                   |       2305270 |       2305290 |
| [Dota2/experimental/](Dota2/experimental/)         |        247040 |        247060 |
| [Deadlock/public/](Deadlock/public/)               |       1422450 |       1422460 |
| [Deadlock/experimental/](Deadlock/experimental/)   |       3488080 |       3488100 |
| [Deadlock/experimental2/](Deadlock/experimental2/) |       3781850 |       3781870 |
| [Deadlock/experimental3/](Deadlock/experimental3/) |       3125160 |       3125180 |
| [CounterStrike2/public/](CounterStrike2/public/)   |           730 |             — |

Each directory contains the following files where available. “All” covers every listed environment of that game.

| File or directory               | Dota 2 | Deadlock | CS2    | Source or contents                      |
|---------------------------------|--------|----------|--------|-----------------------------------------|
| `GetClientVersion.json`         | All    | All      | —      | `IGCVersion_*/GetClientVersion`         |
| `GetServerVersion.json`         | All    | All      | —      | `IGCVersion_*/GetServerVersion`         |
| `_VersionsHistory.json`         | All    | All      | —      | Recorded client version transitions     |
| `GetHeroes.json`                | All    | —        | —      | `IEconDOTA2_*/GetHeroes`                |
| `GetStoreMetaData.json`         | All    | —        | Public | `IEconItems_*/GetStoreMetaData`         |
| `GetSchemaForGame.json`         | All    | All      | Public | `ISteamUserStats/GetSchemaForGame`      |
| `GetSDRConfig.json`             | Public | Public   | Public | `ISteamApps/GetSDRConfig`               |
| `GetAssetPrices.json`           | Public | —        | Public | `ISteamEconomy/GetAssetPrices` snapshot |
| `GetAssetClassInfo/`            | Public | —        | Public | Historical `asset<classId>.json` files  |
| `<id>_Client_SteamAppInfo.json` | All    | All      | Public | Steam client app metadata               |
| `<id>_Server_SteamAppInfo.json` | All    | All      | —      | Steam server app metadata               |

The client version is in `result.active_version` and the server version is in `result.deploy_version`. Each entry in
`_VersionsHistory.json` records `old_version`, `new_version` and `date` (Unix time in seconds). Server-only changes do
not create client history entries.

For Dota 2 console commands and variables,
see [commands.txt](https://github.com/DotaFlow/dota2_client_dump/blob/master/sdk/commands.txt)
and [convars.txt](https://github.com/DotaFlow/dota2_client_dump/blob/master/sdk/convars.txt) in the client dump project.

## Steam news

Each public app has a directory under
`web/steamEvents/` — [Dota 2](web/steamEvents/570/), [Counter-Strike 2](web/steamEvents/730/)
and [Deadlock](web/steamEvents/1422450/).

| File                               | Contents                                       |
|------------------------------------|------------------------------------------------|
| `_News_english.json`               | Steam events in English                        |
| `_News_russian.json`               | Steam events in Russian                        |
| `_News_DumpWithValveEmployee.json` | Historical events with Valve employee metadata |
| `_NewsValveAuthors.txt`            | Historical author summary with names and links |

## Dota 2 datafeed

[web/dota2.com/](web/dota2.com/) contains list and detail responses from
the [Dota 2 datafeed](https://www.dota2.com/datafeed/). The web parser runs twice per hour. Some sources, such as unique
users, are checked less frequently.

| Index                                                                    | List endpoint    | Detail endpoint | Example detail file                                                   |
|--------------------------------------------------------------------------|------------------|-----------------|-----------------------------------------------------------------------|
| [abilities/_AbilityList.json](web/dota2.com/abilities/_AbilityList.json) | `abilitylist`    | `abilitydata`   | [arc_warden_flux.json](web/dota2.com/abilities/arc_warden_flux.json)  |
| [heroes/_HeroesList.json](web/dota2.com/heroes/_HeroesList.json)         | `herolist`       | `herodata`      | [npc_dota_hero_axe.json](web/dota2.com/heroes/npc_dota_hero_axe.json) |
| [items/_ItemsList.json](web/dota2.com/items/_ItemsList.json)             | `itemlist`       | `itemdata`      | [item_blink.json](web/dota2.com/items/item_blink.json)                |
| [items/_NeutralItems.json](web/dota2.com/items/_NeutralItems.json)       | `neutralitems`   | —               | —                                                                     |
| [patches/_PatchesList.json](web/dota2.com/patches/_PatchesList.json)     | `patchnoteslist` | `patchnotes`    | [7.38.json](web/dota2.com/patches/7.38.json)                          |
| [other/_DotaUniqueUsers.json](web/dota2.com/other/_DotaUniqueUsers.json) | `uniqueusers`    | —               | —                                                                     |

## Website assets

[web/dota2.com/static/](web/dota2.com/static/) and [web/playdeadlock.com/static/](web/playdeadlock.com/static/) contain
snapshots of website resources, including `manifest.js`, JavaScript bundles and CSS. Extracted Dota 2 localization files
are in [static/content/](web/dota2.com/static/content/).

## Links

[DotaFlow](https://dotaflow.com) · [Updates](https://t.me/dotaflowupdates) · [News and datamining](https://t.me/dotaflow) · [contact@dotaflow.com](mailto:contact@dotaflow.com)
