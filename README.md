# ps-plus-games-list

Daily-synced snapshots of the [PlayStation Plus](https://www.playstation.com/en-us/ps-plus/) games catalog.

A scheduled GitHub Actions job fetches the public PlayStation "gameslist"
endpoints once a day and commits the results to [`data/`](./data). Because the
job only commits when something actually changed, the git history becomes a
log of catalog additions and removals over time.

## This month's games

The table below is regenerated from `data/plus-monthly-games-list.json` on each
sync, so it always reflects the current monthly line-up.

<!-- BEGIN MONTHLY GAMES -->

| Cover | Game | Platforms | Genre |
| --- | --- | --- | --- |
| <a href="https://store.playstation.com/en-us/concept/10007451"><img src="https://image.api.playstation.com/vulcan/ap/rnd/202305/1613/9777cf3a37b8f0c06587f69d4385944e9169ec1d433e4c27.png" width="120" alt="Amnesia: The Bunker"></a> | [Amnesia: The Bunker](https://store.playstation.com/en-us/concept/10007451) | PS4 | Horror, Action |
| <a href="https://store.playstation.com/en-us/concept/217012"><img src="https://image.api.playstation.com/vulcan/ap/rnd/202312/2208/e4b4b4b9bba306e560f5ea1a6ea985692cce579f8b826c0b.png" width="120" alt="DRAGON BALL XENOVERSE 2 PS4 &amp; PS5"></a> | [DRAGON BALL XENOVERSE 2 PS4 & PS5](https://store.playstation.com/en-us/concept/217012) | PS4, PS5 | Fighting, Casual, Action |
| <a href="https://store.playstation.com/en-us/concept/10009018"><img src="https://image.api.playstation.com/vulcan/ap/rnd/202502/2100/90881f77d349bee47f6629b340a2b722925975e587c26bd4.png" width="120" alt="Tony Hawk's™ Pro Skater™ 3 + 4 - Cross-Gen Edition"></a> | [Tony Hawk's™ Pro Skater™ 3 + 4 - Cross-Gen Edition](https://store.playstation.com/en-us/concept/10009018) | PS4, PS5 | Sports |

<!-- END MONTHLY GAMES -->

## Tracked categories

| File | Category | Source |
| --- | --- | --- |
| `data/plus-monthly-games-list.json` | Monthly games | [`plus-monthly-games-list`](https://www.playstation.com/bin/imagic/gameslist?locale=en-us&categoryList=plus-monthly-games-list) |
| `data/plus-classics-list.json` | Classics catalog | [`plus-classics-list`](https://www.playstation.com/bin/imagic/gameslist?locale=en-us&categoryList=plus-classics-list) |
| `data/plus-games-list.json` | Games catalog | [`plus-games-list`](https://www.playstation.com/bin/imagic/gameslist?locale=en-us&categoryList=plus-games-list) |

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how the sync works and how to run
it locally.
