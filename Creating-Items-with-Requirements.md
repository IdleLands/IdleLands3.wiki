Syntax:
`aReqGambler=5` in txt files or `"aReqGambler": 5`  in json files (Gambler tier 5 achievement required)
`cReqBasilisk_Scale=2` in txt files or `"cReqBasilisk_Scale": 2` in json files (Basilisk Scale x2 required)
`sReqRegions*Astral_Town=1000` in txt files or `"sReqRegions*Astral_Town": 1000` in json files (1000 steps in Astral Town region required)

In short, all spaces are replaced with underscores, capitalization matters, and statistic levels are separated by *. More examples below:

`sReqBossKills*King_Minotaur=3` or `sReqBoss_Kills*King_Minotaur=3 `(either works)
`sReqCharacter*Choice*Choose*Double_Down=100`
`sReqCombat*Utilize*Digital=50000`
`sReqMaps*Norkos=1000000`
`cReqKey_to_Maeles=1`
`aReqProfessional:_Jester=5`

If an item somehow ends up with `aReqGambler=5` and `aReqGambler=6`, the final outcome is the higher one (requires Gambler tier 6). This applies for all types of requirements.

If an item has a requirement that the player does not meet, the item is not offered as a choice to the player at all 