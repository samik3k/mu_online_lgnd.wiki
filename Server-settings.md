# DB
So all settings stored in `mu_online_game.settings`.\
ServerId = -1 is default servers config.\
So if you need to add new setting to serverId = 2 just add new row in table:
```sql
INSERT INTO mu_online_game.settings VALUES ('serverId', 'key', 'value');
```

# List
<details>
<summary>Account</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Account.ConnectCheckResetOnAction | 0 | |
| Account.ConnectCheckTime | 180 | Timeout before discconect (in seconds) |
| Account.DarkLordCreate | 0 | Min level to create DL |
| Account.DisconnectTime | 0 | |
| Account.GameCloseTime | 0 | |
| Account.GrowLancerCreate | 0 | Min level to create GL |
| Account.MagicGladiatorCreate | 0 | Min level to create MG |
| Account.MaxLoginAttempts | 10 | Maximum login attemps |
| Account.RageFighterCreate | 0 | Min level to create RF |
| Account.ServerMoveKickTime | 0 | (in seconds) |
| Account.Warehouse.GetMoney | 1 | Allow to withdraw money from warehouse |
| Account.Warehouse.Lock | 1 | Allow to lock warehouse |
| Account.Warehouse.MaxMoney | 9999999999 | Max zen in warehouse |
| Account.Warehouse.SaveMoney | 1 | Allow to deposit money to warehouse |

</p>
</details>
<details>
<summary>AntiHack</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| AntiHack.CoordinateAttackCheck | 0 | |
| AntiHack.CoordinateVerify | 0 | |
| AntiHack.CoordinateVerifyTime | 0 | |
| AntiHack.SkillContinue | 0 | |
| AntiHack.SkillCount | 0 | |
| AntiHack.SkillCountContinue | 2 | |
| AntiHack.SkillHeadcodeCheck | 0 | |
| AntiHack.SkillKick | 0 | |
| AntiHack.SkillLogCount | 3 | |
| AntiHack.WalkCheck1 | 0 | |
| AntiHack.WalkCheck2 | 0 | |
| AntiHack.WalkCheck3 | 0 | |
| AntiHack.WalkCheck4 | 0 | |
| AntiHack.WalkCheck5 | 0 | |
| AntiHack.WalkCheckDistance1 | 0 | |
| AntiHack.WalkCheckError1 | 0 | |
| AntiMacro.ComboEnabled | 0 | |
| AntiMacro.ComboTime | 0 | |
| AntiMacro.Enabled | 0 | |
| AntiMacro.Time | 0 | |

</p>
</details>
<details>
<summary>ArkaWar</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| ArkaWar.DamageReductionAlly | 0 | |
| ArkaWar.DamageReductionEnemy | 0 | |
| ArkaWar.MinGuilds | 0 | |
| ArkaWar.RegisterMaxMembers | 0 | |
| ArkaWar.RegisterMinMembers | 0 | |
| ArkaWar.Server | 9999 | ServerId for ArkaWar |

</p>
</details>
<details>
<summary>Barracks</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Barracks.MoveCost | 0 | |
| Barracks.MoveEnabled | 1 | |
| Barracks.MoveMinLevel | 0 | |
| Barracks.MoveParty | 1 | |

</p>
</details>
<details>
<summary>BloodCastle</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| BloodCastle.DeliverWeaponTime | 0 | |
| BloodCastle.Enabled | 0 | |
| BloodCastle.RewardScore | 0 | |
| BloodCastle.SkillRushCheck | 0 | |

</p>
</details>
<details>
<summary>CashShop</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| CashShop.BannerDir | '000.2015.002' | |
| CashShop.BannerDirTest | '' | |
| CashShop.BannerIp | '' | |
| CashShop.BannerMonth | 0 | |
| CashShop.BannerNumber | 0 | |
| CashShop.BannerYear | 0 | |
| CashShop.CoinUpdateTime | 0 | |
| CashShop.DiscountDate | 0 | |
| CashShop.DiscountGP | 0 | |
| CashShop.DiscountWC | 0 | |
| CashShop.Enabled | 1 | |
| CashShop.GiftUpdateTime | 0 | |
| CashShop.ItemDir | '000.2020.001' | |
| CashShop.ItemDirTest | '' | |
| CashShop.ItemIp | '' | |
| CashShop.ItemListMonth | 0 | |
| CashShop.ItemListNumber | 0 | |
| CashShop.ItemListYear | 0 | |
| CashShop.SafeZone | 1 | |
| CashShop.UseJoin | 0 | |

</p>
</details>
<details>
<summary>CastleDeep</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| CastleDeep.Enabled | 0 | |
</p>
</details>
<details>
<summary>CastleSiege</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| CastleSiege.CrownTime | 0 | |
| CastleSiege.Enabled | 0 | |
| CastleSiege.LordMixMax | 0 | |
| CastleSiege.MachineEnabled | 0 | |
| CastleSiege.ParticipantRewardMinutes | 0 | |
| CastleSiege.ReduceDamageDifSide | 0 | |
| CastleSiege.ReduceDamageSameSide | 0 | |
| CastleSiege.RegisterEnabled | 0 | |
| CastleSiege.RegisterMinLevel | 0 | |
| CastleSiege.RegisterMinMembers | 0 | |
| CastleSiege.RegisterSignEnabled | 0 | |

</p>
</details>
<details>
<summary>ChaosCastle</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| ChaosCastle.Enabled | 0 | |
| ChaosCastle.SurvivalMaxPerPC | 0 | |
| ChaosCastle.SurvivalOfTheFittestEnabled | 0 | |

</p>
</details>
<details>
<summary>Character</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Character.AGAutorecuperationCount | 0 | |
| Character.AGAutorecuperationCountRest | 0 | |
| Character.AGAutorecuperationEnabled | 0 | |
| Character.AGAutorecuperationMaxLevel | 0 | |
| Character.AutoSaveOfflineTime | 0 | |
| Character.AutosaveTime | 0 | |
| Character.DieExperienceDecrease | 0 | |
| Character.DieZenDecrease | 0 | |
| Character.DKDamageModPVE | 100 | DK all damage mod for pve |
| Character.DKDamageModPVP | 100 | DK all damage mod for pvp |
| Character.DLDamageModPVE | 100 | DL all damage mod for pve |
| Character.DLDamageModPVP | 100 | DL all damage mod for pvp |
| Character.DWDamageModPVE | 100 | DW all damage mod for pve |
| Character.DWDamageModPVP | 100 | DW all damage mod for pvp |
| Character.FEDamageModPVE | 100 | FE all damage mod for pve |
| Character.FEDamageModPVP | 100 | FE all damage mod for pvp |
| Character.GCDamageModPVE | 100 | GC all damage mod for pve |
| Character.GCDamageModPVP | 100 | GC all damage mod for pvp |
| Character.GLDamageModPVE | 100 | GL all damage mod for pve |
| Character.GLDamageModPVP | 100 | GL all damage mod for pvp |
| Character.HeroCount | 0 | |
| Character.HeroTime | 0 | |
| Character.HPAutorecuperationCount | 0 | |
| Character.HPAutorecuperationCountRest | 0 | |
| Character.HPAutorecuperationEnabled | 0 | |
| Character.HPAutorecuperationMaxLevel | 0 | |
| Character.MaxAgility | 32000 | |
| Character.MaxAttackSpeedDK | 288 | |
| Character.MaxAttackSpeedDL | 450 | |
| Character.MaxAttackSpeedDW | 284 | |
| Character.MaxAttackSpeedELF | 275 | |
| Character.MaxAttackSpeedGC | 280 | |
| Character.MaxAttackSpeedGL | 273 | |
| Character.MaxAttackSpeedMG | 351 | |
| Character.MaxAttackSpeedRF | 441 | |
| Character.MaxAttackSpeedRW | 274 | |
| Character.MaxAttackSpeedSL | 384 | |
| Character.MaxAttackSpeedSUM | 188 | |
| Character.MaxEnergy | 32000 | |
| Character.MaxExpandedInventory | 2 | |
| Character.MaxLeadership | 32000 | |
| Character.MaxLevelMajestic | 0 | |
| Character.MaxLevelMaster | 0 | |
| Character.MaxLevelNormal | 0 | |
| Character.MaxStrength | 32000 | |
| Character.MaxVitality | 32000 | |
| Character.MaxZen | 9999999999 | |
| Character.MGDamageModPVE | 100 | MG all damage mod for pve |
| Character.MGDamageModPVP | 100 | MG all damage mod for pvp |
| Character.MinMonsterLevelMajestic | 0 | |
| Character.MinMonsterLevelMaster | 0 | |
| Character.MPAutorecuperationCount | 0 | |
| Character.MPAutorecuperationCountRest | 0 | |
| Character.MPAutorecuperationEnabled | 0 | |
| Character.MPAutorecuperationMaxLevel | 0 | |
| Character.MultiAttackFireScream | 0 | |
| Character.MultiAttackPenetration | 0 | |
| Character.MurderCount | 0 | |
| Character.MurderLimitCount | 0 | |
| Character.MurderTime | 0 | |
| Character.OfflineAttack | 0 | |
| Character.OfflineAttackBuffItem | 0 | |
| Character.OfflineAttackCount | 0 | |
| Character.OfflineAttackDetailAutoloot | 0 | |
| Character.OfflineAttackFlag | 0 | |
| Character.OfflineAttackGoblinPointsGain | 0 | |
| Character.OfflineAttackIPCount | 0 | |
| Character.OfflineAttackMaxLevel | 0 | |
| Character.OfflineAttackMinLevel | 0 | |
| Character.OfflineAttackMonsterAICheck | 0 | |
| Character.OfflineAttackOnDisconnect | 0 | |
| Character.OfflineAttackTime | 0 | |
| Character.OfflineAttackZenLoot | 0 | |
| Character.OfflineCloseWhenWrongLevel | 0 | |
| Character.OfflineDieDisconnectTime | 0 | |
| Character.OfflineDisconnectTime | 0 | |
| Character.OfflineMove | 0 | |
| Character.OfflineSkillTime | 0 | |
| Character.PKItemDrop | 0 | |
| Character.PKItemDrop380 | 0 | |
| Character.PKItemDropAncient | 0 | |
| Character.PKItemDropExcellent | 0 | |
| Character.PKItemDropHarmony | 0 | |
| Character.PKItemDropItemMaxLevel | 0 | |
| Character.PKItemDropMinLevel | 0 | |
| Character.PKWarpCostIncrease | 0 | |
| Character.PVPEnabled | 0 | |
| Character.PVPMinLevel | 0 | |
| Character.RepairButton.Enabled | 0 | |
| Character.RepairButton.MinLevel | 0 | |
| Character.RFDamageModPVE | 100 | RF all damage mod for pve |
| Character.RFDamageModPVP | 100 | RF all damage mod for pvp |
| Character.RWDamageModPVE | 100 | RW all damage mod for pve |
| Character.RWDamageModPVP | 100 | RW all damage mod for pvp |
| Character.SD.AttackSuccessRate | 0 | |
| Character.SD.ComboMissInit | 0 | |
| Character.SD.DamageToShield | 0 | |
| Character.SDAutorecuperationCount | 0 | |
| Character.SDAutorecuperationCountRest | 0 | |
| Character.SDAutorecuperationEnabled | 0 | |
| Character.SDAutorecuperationMaxLevel | 0 | |
| Character.SelfDefenseEnabled | 0 | |
| Character.SelfDefenseTime | 0 | |
| Character.SLDamageModPVE | 100 | SL all damage mod for pve |
| Character.SLDamageModPVP | 100 | SL all damage mod for pvp |
| Character.SMDamageModPVE | 100 | SM all damage mod for pve |
| Character.SMDamageModPVP | 100 | SM all damage mod for pvp |

</p>
</details>
<details>
<summary>CheatScan</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| CheatScan.Ban | 0 | |
| CheatScan.Count | 0 | |
| CheatScan.Enabled | 0 | |
| CheatScan.Kick | 0 | |
| CheatScan.Time | 0 | |

</p>
</details>
<details>
<summary>ComboCheck</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| ComboCheck.Count | 0 | |
| ComboCheck.DatabaseLog | 0 | |
| ComboCheck.Enabled | 0 | |
| ComboCheck.Kick | 0 | |
| ComboCheck.Stop | 0 | |
| ComboCheck.TimeDiff | 0 | |

</p>
</details>
<details>
<summary>Command</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Command.AddStat.Cost | 0 | |
| Command.AddStat.Enabled | 0 | |
| Command.AddStat.MinLevel | 0 | |
| Command.Gold.Enabled | 0 | |
| Command.Gold.MaxDays | 0 | |
| Command.Gold.Price | 0 | |
| Command.Master | 0 | |
| Command.Post.Cost | 0 | |
| Command.Post.Delay | 0 | |
| Command.Post.Enabled | 0 | |
| Command.Post.Head | $name: [POST][$server]: $message | |
| Command.Post.MinLevel | 0 | |
| Command.Post.Type | 0 | |
| Command.Refresh.Enabled | 0 | |
| Command.Refresh.Time | 0 | |

</p>
</details>
<details>
<summary>Common</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Common.FenrirRepairRate | 0 | |
| Common.ItemDrop.ExeMaxOption | 2 | |
| Common.ItemDrop.ExeMinOption | 1 | |
| Common.ItemDrop.LuckRateExe | 0 | |
| Common.ItemDrop.LuckRateNormal | 0 | |
| Common.ItemDrop.RateExe | 0 | |
| Common.ItemDrop.RateNormal | 0 | |
| Common.ItemDrop.SkillRateNormal | 0 | |
| Common.ItemDrop.Socket1RateExe | 0 | |
| Common.ItemDrop.Socket1RateNormal | 0 | |
| Common.ItemDrop.Socket2RateExe | 0 | |
| Common.ItemDrop.Socket2RateNormal | 0 | |
| Common.ItemDrop.Socket3RateExe | 0 | |
| Common.ItemDrop.Socket3RateNormal | 0 | |
| Common.ItemDrop.Socket4RateExe | 0 | |
| Common.ItemDrop.Socket4RateNormal | 0 | |
| Common.ItemDrop.Socket5RateExe | 0 | |
| Common.ItemDrop.Socket5RateNormal | 0 | |
| Common.ItemDurationTime | 0 | |
| Common.JewelOfLife.Enabled | 0 | |
| Common.JewelOfLife.Max | 0 | |
| Common.JewelOfLife.MaxRate | 0 | |
| Common.JewelOfLife.RateAncient | 0 | |
| Common.JewelOfLife.RateExe | 0 | |
| Common.JewelOfLife.RateNormal | 0 | |
| Common.JewelOfLife.RateSocket | 0 | |
| Common.JewelOfLife.Reset | 0 | |
| Common.JewelOfLife.ResetRate | 0 | |
| Common.JewelOfLife.ResetWarning | '' | |
| Common.JewelOfSoul.Enabled | 0 | |
| Common.JewelOfSoul.Rate | 0 | |
| Common.JewelOfSoul.RateLuck | 0 | |
| Common.LootingTime | 0 | |
| Common.PersonalMerchantShop | '' | |

</p>
</details>
<details>
<summary>Crywolf</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Crywolf.AIChange.Time | 0 | |
| Crywolf.Altar.ContractValidationTime | 0 | |
| Crywolf.Altar.ContractWaitTime | 0 | |
| Crywolf.Altar.MaxContract | 0 | |
| Crywolf.Altar.MinLevel | 0 | |
| Crywolf.Altar.Score | 0 | |
| Crywolf.Balgass.StartTime | 0 | |
| Crywolf.Benefit.Apply | 0 | |
| Crywolf.Benefit.KundunRefill | 0 | |
| Crywolf.Benefit.MonsterHp | 0 | |
| Crywolf.Benefit.PlusRate | 0 | |
| Crywolf.Enabled | 0 | |
| Crywolf.Penalty.Apply | 0 | |
| Crywolf.Penalty.DropGem | 0 | |
| Crywolf.Penalty.ExpGain | 0 | |

</p>
</details>
<details>
<summary>CustomBoss</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| CustomBoss.SummonCount | 0 | |
| CustomBoss.SummonDespawnTime | 0 | |
| CustomBoss.SummonTime | 0 | |

</p>
</details>
<details>
<summary>DevilSquare</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| DevilSquare.Enabled | 0 | |

</p>
</details>
<details>
<summary>Doppelganger</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Doppelganger.Enabled | 0 | |
| Doppelganger.MonsterSpeed | 0 | |
| Doppelganger.PKCheck | 0 | |
| Doppelganger.PKLevelMax | 0 | |

</p>
</details>
<details>
<summary>Duel</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Duel.BuffDisabled | 0 | |
| Duel.Classic | 0 | |
| Duel.Damage | 0 | |
| Duel.Duration | 0 | |
| Duel.Enabled | 0 | |
| Duel.MaxWaitInterval | 0 | |
| Duel.MinLevel | 0 | |
| Duel.MuunDisabled | 0 | |
| Duel.PentagramDisabled | 0 | |
| Duel.RequiredZen | 0 | |
| Duel.RoundStandby | 0 | |
| Duel.StandByTime | 0 | |
| Duel.TestLevel | 0 | |

</p>
</details>
<details>
<summary>Dungeon</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Dungeon.Duration | 0 | |
| Dungeon.Enabled | 0 | |
| Dungeon.EndGate | 0 | |
| Dungeon.GAP | 0 | |
| Dungeon.MaxPerPC | 0 | |
| Dungeon.MinParty | 0 | |
| Dungeon.SilverChestMonster | 0 | |
| Dungeon.SimpleTrapDamage | 0 | |
| Dungeon.SimpleTrapTime | 0 | |
| Dungeon.WaitTime | 0 | |

</p>
</details>
<details>
<summary>DungeonRace</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| DungeonRace.Enabled | 999 | |
| DungeonRace.Reward | '' | |

</p>
</details>
<details>
<summary>Event</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Event.KillRankingEnabled | 0 | |
| Event.TimeRankingEnabled | 0 | |
| EventInventory.Enabled | 0 | |

</p>
</details>
<details>
<summary>Evomon</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Evomon.Enabled | 0 | |
| Evomon.PartyReward | 0 | |
| Evomon.PartySpecialReward | 0 | |
| Evomon.Send | 0 | |

</p>
</details>
<details>
<summary>Friend</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Friend.AddMinLevel | 0 | |
| Friend.Enabled | 0 | |
| Friend.MailCost | 0 | |
| Friend.MailEnabled | 0 | |
| Friend.MailUpdateInterval | 0 | |

</p>
</details>
<details>
<summary>GameServer</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| GameServer.Active | 0 | |
| GameServer.AdministratorAuthorization | 0 | |
| GameServer.AntiDupeBlock | 0 | |
| GameServer.AntiDupeBoxCheckTime | 0 | |
| GameServer.AntiDupeBoxEnabled | 0 | |
| GameServer.AntiDupeBoxRemove | 0 | |
| GameServer.AntiDupeBoxServer | 9999 | |
| GameServer.AntiDupeKick | 0 | |
| GameServer.AntiFloodCount | 0 | |
| GameServer.AntiFloodKick | 0 | |
| GameServer.AntiSpam.Count | 0 | |
| GameServer.AntiSpam.Enabled | 0 | |
| GameServer.AntiSpam.MuteTime | 0 | |
| GameServer.AntiSpam.Time | 0 | |
| GameServer.AttackDebuffFirstHit | 0 | |
| GameServer.AttackSafeCount | 0 | |
| GameServer.AttackSafeEnabled | 0 | |
| GameServer.AttackSafeKick | 0 | |
| GameServer.AttackSafeTime | 0 | |
| GameServer.AttackSpeedBan | 0 | |
| GameServer.AttackSpeedCheck | 0 | |
| GameServer.AttackSpeedCount | 0 | |
| GameServer.AttackSpeedKick | 0 | |
| GameServer.AttackSpeedRange | 0 | |
| GameServer.AttackSpeedSendTime | 0 | |
| GameServer.AttackStunCheck | 0 | |
| GameServer.AuthServerReconnectEnabled | 0 | |
| GameServer.AuthServerReconnectTime | 0 | |
| GameServer.AutoLoginEnabled | 0 | |
| GameServer.AutoLoginRandomTime | 0 | |
| GameServer.AutoLoginTime | 0 | |
| GameServer.BossStackCheck | 0 | |
| GameServer.ChannelChangeEnabled | 0 | |
| GameServer.ChaosMachineSafeItemMove | 0 | |
| GameServer.CharacterOnlineOnLogin | 0 | |
| GameServer.ConnectServerReconnectEnabled | 0 | |
| GameServer.ConnectServerReconnectTime | 0 | |
| GameServer.ConnectTimeKick | 0 | |
| GameServer.CriticalDamageRateLimit | 0 | |
| GameServer.DarkRavenAutorepair | 0 | |
| GameServer.DebuffStopCheck | 0 | |
| GameServer.Debug | 0 | |
| GameServer.DecreaseDamageRateLimit | 0 | |
| GameServer.DobleFrustrum | 0 | |
| GameServer.DupeCompleteBan | 0 | |
| GameServer.DuplicatedCharacterCheck | 0 | |
| GameServer.ElfSkillWeaponCheck | 0 | |
| GameServer.ElfSoldierMaxLevel | 0 | |
| GameServer.ElfSoldierRemoveOnDie | 0 | |
| GameServer.ElfSoldierUpdate | 0 | |
| GameServer.ExcellentDamageRateLimit | 0 | |
| GameServer.FereaBossHPRecoveryCount | 0 | |
| GameServer.FereaBossHPRecoveryTime | 0 | |
| GameServer.FullInventoryToGremoryCase | 0 | |
| GameServer.GateHandle | 1 | Allow server to teleport user |
| GameServer.HackCheckBan | 0 | |
| GameServer.HackCheckCount | 0 | |
| GameServer.HackCheckEnabled | 0 | |
| GameServer.HackCheckFrameCount | 0 | |
| GameServer.HackCheckFullBan | 0 | |
| GameServer.HackCheckKick | 0 | |
| GameServer.HackCheckLoopTime | 0 | |
| GameServer.HackCheckResetTime | 0 | |
| GameServer.HackCheckTime | 0 | |
| GameServer.HostilCancelCommand | 0 | |
| GameServer.IgnoreDefenseRateLimit | 0 | |
| GameServer.InactiveTime | 0 | |
| GameServer.InventoryMountTime | 0 | |
| GameServer.ItemBuffCheck | 0 | |
| GameServer.ItemBuyLogDB | 0 | |
| GameServer.ItemDropLogDB | 0 | |
| GameServer.ItemLootLogDB | 0 | |
| GameServer.ItemSellLogDB | 0 | |
| GameServer.ItemSplitEnabled | 0 | |
| GameServer.JoinItemsWithExpireTime | 0 | |
| GameServer.LogDB.PersonalStore | 0 | |
| GameServer.LogDB.Trade | 0 | |
| GameServer.LoginDiskSerialMacCheck | 0 | |
| GameServer.LogRecvPacket | 0 | |
| GameServer.LogSendPacket | 0 | |
| GameServer.LuckyItemMixCheck | 0 | |
| GameServer.MajesticExperienceRate | 0 | |
| GameServer.MajesticZenRate | 0 | |
| GameServer.MasterExperienceRate | 0 | |
| GameServer.MasterZenRate | 0 | |
| GameServer.MaxMonsters | 999999 | |
| GameServer.MaxPlayers | 1000 | |
| GameServer.MaxSocketWear | 0 | |
| GameServer.MonsterAttackWallCheck | 0 | |
| GameServer.MonsterStopAction | 0 | |
| GameServer.MonsterTeleportOutOfRange | 0 | |
| GameServer.MonsterViewportControl | 0 | |
| GameServer.MultiAttackSkillCheck | 0 | |
| GameServer.NormalExperienceRate | 0 | |
| GameServer.NormalMonsterMovement | 0 | |
| GameServer.NormalZenRate | 0 | |
| GameServer.PentagramErrtelFix | 0 | |
| GameServer.PersonalStoreLockSamePC | 0 | |
| GameServer.PetComboExperience | 0 | |
| GameServer.PKBossServer | 9999 | |
| GameServer.PKBossTime | 0 | |
| GameServer.PostManager.Count | 0 | |
| GameServer.PostManager.Enabled | 0 | |
| GameServer.PostManagerMAC.Count | 0 | |
| GameServer.PostManagerMAC.Enabled | 0 | |
| GameServer.RecvPacketQueueKick | 0 | |
| GameServer.RecvPacketQueueMax | 0 | |
| GameServer.ReflectDamageRateLimit | 0 | |
| GameServer.ReflectFix | 0 | |
| GameServer.ReservedMonsters | 500 | |
| GameServer.ReservedPlayers | 500 | |
| GameServer.SecurityCode | 0 | |
| GameServer.Serial | jw45af7xf4wxj198 | |
| GameServer.ServerLinkServerReconnectEnabled | 0 | |
| GameServer.ServerLinkServerReconnectTime | 0 | |
| GameServer.ServerWarpTransactionCheck1 | 0 | |
| GameServer.ServerWarpTransactionCheck2 | 0 | |
| GameServer.ServerWarpTransactionCheck3 | 0 | |
| GameServer.SessionTimeout | 0 | |
| GameServer.ShieldDefenseRateLimit | 0 | |
| GameServer.ShutdownCheck | 0 | |
| GameServer.SkillBlessStrenghtenerFix | 0 | |
| GameServer.SkillCheckEnabled | 1 | |
| GameServer.SpawnMonsterTime | 0 | |
| GameServer.StackExpirableItemsOnLoot | 0 | |
| GameServer.TempDualWeaponDmg1 | 0 | |
| GameServer.TempDualWeaponDmg2 | 0 | |
| GameServer.TestEnabled | 0 | |
| GameServer.TestKey | 0 | |
| GameServer.TestKickTime | 0 | |
| GameServer.TimeCheck | 0 | |
| GameServer.TimeCheckLevelMax | 0 | |
| GameServer.TimeCheckLevelMin | 0 | |
| GameServer.TimeCheckTime | 0 | |
| GameServer.TradeInterfaceCancelBan | 0 | |
| GameServer.TransactionRollbackCurrency | 0 | |
| GameServer.Version | 1.07.17 | |
| GameServer.ViewportFrustrum | 0 | |
| GameServer.WalkSpeedBan | 0 | |
| GameServer.WalkSpeedCount | 0 | |
| GameServer.WalkSpeedDistance | 0 | |
| GameServer.WalkSpeedFix | 0 | |
| GameServer.WalkSpeedKick | 0 | |
| GameServer.WelcomeMessage | '' | |
| GameServer.WelcomeNotice | 0 | |
| GameServer.WhisperLog | 0 | |
| GameServer.WrongDecryptCount | 0 | |
| GameServer.WrongDecryptTime | 0 | |
| GameServer.WrongSerialCount | 0 | |
| GameServer.WrongSerialTime | 0 | |

</p>
</details>
<details>
<summary>Gen</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Gen.ChangeFamilyTime | 0 | |
| Gen.JoinMinLevel | 0 | |
| Gen.Penalization | 0 | |
| Gen.PenalizationCount | 0 | |
| Gen.PenalizationTime | 0 | |

</p>
</details>
<details>
<summary>GoblinPoint</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| GoblinPoint.Enabled | 0 | |
| GoblinPoint.KillTime | 0 | |
| GoblinPoint.RequiredTime | 0 | |
| GoblinPoint.RequiredTimeOffline | 0 | |

</p>
</details>
<details>
<summary>Guild</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Guild.Alliance.CastleSiegeCheck | 0 | |
| Guild.Alliance.Gens | 0 | |
| Guild.Alliance.Max | 0 | |
| Guild.Alliance.MinMembers | 0 | |
| Guild.BattleSoccer.Duration | 0 | |
| Guild.BattleSoccer.Enabled | 0 | |
| Guild.BattleSoccer.GoalPoints | 0 | |
| Guild.BattleSoccer.KillAssistantPoints | 0 | |
| Guild.BattleSoccer.KillBattlePoints | 0 | |
| Guild.BattleSoccer.KillMasterPoints | 0 | |
| Guild.BattleSoccer.KillPoints | 0 | |
| Guild.BattleSoccer.MaxScore | 0 | |
| Guild.CreateGens | 0 | |
| Guild.CreateMinLevel | 0 | |
| Guild.Delete | 0 | |
| Guild.Enabled | 0 | |
| Guild.Hostil.EventKill | 0 | |
| Guild.JoinGens | 0 | |
| Guild.MaxWaitInterval | 0 | |
| Guild.War.Enabled | 0 | |
| Guild.War.IntervalTime | 0 | |
| Guild.War.KillAssistantPoints | 0 | |
| Guild.War.KillBattlePoints | 0 | |
| Guild.War.KillMasterPoints | 0 | |
| Guild.War.KillPoints | 0 | |
| Guild.War.Max | 0 | |
| Guild.War.MaxPoints | 0 | |
| Guild.War.MaxWaitInterval | 0 | |
| GuildScore.ArkaWar | 0 | |
| GuildScore.CastleSiege | 0 | |
| GuildScore.CastleSiegeMembers | 0 | |

</p>
</details>
<details>
<summary>HappyHour</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| HappyHour.DropAdd | 0 | |
| HappyHour.ExperienceAdd | 0 | |

</p>
</details>
<details>
<summary>Harmony</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Harmony.Enabled | 0 | |
| Harmony.OnAncient | 0 | |
| Harmony.RefineRate | 0 | |
| Harmony.SmeltExeRate | 0 | |
| Harmony.SmeltNormalRate | 0 | |
| Harmony.StrengthenRate | 0 | |
| Harmony.StrengthenUpdateExeRate | 0 | |
| Harmony.StrengthenUpdateNormalRate | 0 | |

</p>
</details>
<details>
<summary>Helper</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Helper.AutoLootEnabled | 0 | |
| Helper.BuffItemUseCheck | 0 | |
| Helper.LootEnabled | 0 | |
| Helper.PotionUseEnabled | 0 | |
| Helper.RepairEnabled | 0 | |

</p>
</details>
<details>
<summary>ImperialFortress</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| ImperialFortress.Day | -1 | |
| ImperialFortress.Enabled | 0 | |
| ImperialFortress.EndTime | 0 | |
| ImperialFortress.InParty | 0 | |
| ImperialFortress.MoveToPrevious | 0 | |
| ImperialFortress.PKCheck | 0 | |
| ImperialFortress.PKLevelMax | 0 | |
| ImperialFortress.PlayTime | 0 | |
| ImperialFortress.StandbyTime | 0 | |
| ImperialFortress.TeleportCheck | 0 | |
| ImperialFortress.TimeZone1 | 0 | |
| ImperialFortress.TimeZone2 | 0 | |
| ImperialFortress.TimeZone3 | 0 | |
| ImperialFortress.TimeZone4 | 0 | |
| ImperialFortress.WalkCheck | 0 | |

</p>
</details>
<details>
<summary>ItemUpgrade</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| ItemUpgrade.SuccessRate10 | 60 | |
| ItemUpgrade.SuccessRate11 | 60 | |
| ItemUpgrade.SuccessRate12 | 55 | |
| ItemUpgrade.SuccessRate13 | 55 | |
| ItemUpgrade.SuccessRate14 | 50 | |
| ItemUpgrade.SuccessRate15 | 50 | |

</p>
</details>
<details>
<summary>JewelBingo</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| JewelBingo.Enabled | 0 | |
| JewelBingo.RequiredTicket | 0 | |
| JewelBingo.Reward | 0 | |
| JewelBingo.ScoreD | 0 | |
| JewelBingo.ScoreH | 0 | |
| JewelBingo.ScoreNotMatched | 0 | |
| JewelBingo.ScoreSpecialH | 0 | |
| JewelBingo.ScoreSpecialV | 0 | |
| JewelBingo.ScoreV | 0 | |

</p>
</details>
<details>
<summary>Kanturu</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Kanturu.Enabled | 0 | |
| Kanturu.MaxPlayers | 0 | |
| Kanturu.Maya.IceStormRate | 0 | |
| Kanturu.Maya.SkillTime | 0 | |

</p>
</details>
<details>
<summary>Kick</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Kick.Enabled | 0 | |
| Kick.Type | 0 | |

</p>
</details>
<details>
<summary>Kundun</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Kundun.RefillHp | 0 | |
| Kundun.RefillHpSec | 0 | |
| Kundun.RefillTime | 0 | |

</p>
</details>
<details>
<summary>LabyrinthOfDimensions</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| LabyrinthOfDimensions.DayFirstScore | 0 | |
| LabyrinthOfDimensions.GoblinScore | 0 | |
| LabyrinthOfDimensions.GoblinStage | 0 | |
| LabyrinthOfDimensions.MissionTime | 0 | |
| LabyrinthOfDimensions.MoveBronze | 0 | |
| LabyrinthOfDimensions.MoveGold | 0 | |
| LabyrinthOfDimensions.MoveLegend | 0 | |
| LabyrinthOfDimensions.MoveOnFail | 0 | |
| LabyrinthOfDimensions.MoveSilver | 0 | |
| LabyrinthOfDimensions.RequiredLevel | 0 | |
| LabyrinthOfDimensions.RequiredMaster | 0 | |
| LabyrinthOfDimensions.Server | 9999 | |
| LabyrinthOfDimensions.StateDuration | 0 | |
| LabyrinthOfDimensions.TimeScore | 0 | |

</p>
</details>
<details>
<summary>LastManStanding</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| LastManStanding.Classic | 0 | |
| LastManStanding.DamageReduction | 0 | |
| LastManStanding.Duration | 0 | |
| LastManStanding.HideCharacter | 0 | |
| LastManStanding.KillScore | 0 | |
| LastManStanding.LevelRange | 0 | |
| LastManStanding.MaxPerPC | 0 | |
| LastManStanding.MinLevel | 0 | |
| LastManStanding.Server | 9999 | |
| LastManStanding.WinScore | 0 | |

</p>
</details>
<details>
<summary>Log</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Log.DamagePVP | 0 | |
| Log.DamagePVPToDB | 0 | |

</p>
</details>
<details>
<summary>LosttowerRace</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| LosttowerRace.Enabled | 999 | |
| LosttowerRace.Reward | '' | |

</p>
</details>
<details>
<summary>LuckyItem</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| LuckyItem.Fix | 0 | |
| LuckyItem.FixCount | 0 | |

</p>
</details>
<details>
<summary>Majestic</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| MajesticAddDamageNormal | 1 | |
| MajesticSkillDamageNormal | 1 | |

</p>
</details>
<details>
<summary>MiniBomb</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| MiniBomb.ClearScore | 0 | |
| MiniBomb.Enabled | 0 | |
| MiniBomb.FailScore | 0 | |
| MiniBomb.FoundedBombsScore | 0 | |
| MiniBomb.RequiredTicket | 0 | |
| MiniBomb.RevealScore | 0 | |
| MiniBomb.Reward | 0 | |
| MiniBomb.WrongBombsScore | 0 | |

</p>
</details>
<details>
<summary>Mix</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Mix.GreaterSpellStonePriceDivision | 50000 | |
| Mix.GreaterSpellStoneRate | 0 | |
| Mix.LesserSpellStonePriceDivision | 20000 | |
| Mix.LesserSpellStoneRate | 0 | |
| Mix.MediumSpellStonePriceDivision | 500000 | |
| Mix.MediumSpellStoneRate | 0 | |
| Mix.SealedBloodAngelExcellentMax | 0 | |
| Mix.SealedBloodAngelExcellentMin | 0 | |
| MixRecovery.Enabled | 0 | |
| MixRecovery.ErrtelMixFailCount | 1 | |
| MixRecovery.ErrtelOnFail | 0 | |
| MixRecovery.ErrtelRemoveFailCount | 5 | |
| MixRecovery.FailTime | 0 | |
| MixRecovery.PriceBless | 0 | |
| MixRecovery.PriceWC | 0 | |
| MixRecovery.Time | 0 | |
| MixRecovery.Warning | 0 | |

</p>
</details>
<details>
<summary>MonsterSoul</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| MonsterSoul.DurationTime | 0 | |
| MonsterSoul.PurchaseAmount | 0 | |

</p>
</details>
<details>
<summary>MossMerchant</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| MossMerchant.Enabled | 1 | |
| MossMerchant.ItemBag.Bow | '' | |
| MossMerchant.ItemBag.Scepter | '' | |
| MossMerchant.ItemBag.Staff | '' | |
| MossMerchant.ItemBag.Stick | '' | |
| MossMerchant.ItemBag.Sword | '' | |

</p>
</details>
<details>
<summary>MuRoomy</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| MuRoomy.Enabled | 0 | |
| MuRoomy.RewardMoneyAmount | 0 | |
| MuRoomy.SpecialEnabled | 0 | |
| MuRoomy.TicketRequired | 0 | |

</p>
</details>
<details>
<summary>Muun</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Muun.Attack.Delay | 0 | |
| Muun.Attack.Enabled | 0 | |
| Muun.Attack.HitDelay | 0 | |
| Muun.Attack.Range | 0 | |
| Muun.DurabilityRate | 0 | |
| Muun.EvolveBonus | 0 | |
| Muun.EvolveBonusTime | 0 | |
| Muun.MountTime | 0 | |

</p>
</details>
<details>
<summary>Network</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Network.BindIP | 0.0.0.0 | |
| Network.MaxConnectionPerIP | 10 | |

</p>
</details>
<details>
<summary>NixiesLake</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| NixiesLake.BattleTime | 0 | |
| NixiesLake.BossRecoveryPercent | 0 | |
| NixiesLake.BossRecoveryStandyTime | 0 | |
| NixiesLake.BossRecoveryTime | 0 | |
| NixiesLake.ClosedTime | 0 | |
| NixiesLake.Free | 0 | |
| NixiesLake.ItemBag1 | '' | |
| NixiesLake.ItemBag2 | '' | |
| NixiesLake.ItemBag3 | '' | |
| NixiesLake.ItemBag4 | '' | |
| NixiesLake.ItemBag5 | '' | |
| NixiesLake.Server | 9999 | |
| NixiesLake.StandbyTime | 0 | |

</p>
</details>
<details>
<summary>NumericBaseball</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| NumericBaseball.Enabled | 0 | |
| NumericBaseball.RequiredTicket | 0 | |
| NumericBaseball.Reward | 0 | |
| NumericBaseball.Score1 | 0 | |
| NumericBaseball.Score2 | 0 | |
| NumericBaseball.Score3 | 0 | |
| NumericBaseball.Score4 | 0 | |
| NumericBaseball.Score5 | 0 | |
| NumericBaseball.ScoreBall | 0 | |
| NumericBaseball.ScoreStrike | 0 | |

</p>
</details>
<details>
<summary>Option380</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Option380.Enabled | 0 | |
| Option380.Price | 0 | |
| Option380.RateGrade1 | 0 | |
| Option380.RateGrade2 | 0 | |
| Option380.RateGrade3 | 0 | |

</p>
</details>
<details>
<summary>Party</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Party.AllowDifGens | 0 | |
| Party.AllowPK | 0 | |
| Party.BonusExperience2 | 0 | |
| Party.BonusExperience3 | 0 | |
| Party.BonusExperience4 | 0 | |
| Party.BonusExperience5 | 0 | |
| Party.Enabled | 0 | |
| Party.Experience2 | 0 | |
| Party.Experience3 | 0 | |
| Party.Experience4 | 0 | |
| Party.Experience5 | 0 | |
| Party.InBattlezone | 0 | |
| Party.LeaderChange | 0 | |
| Party.MatchingEnabled | 0 | |
| Party.MatchingLeaderChange | 0 | |
| Party.MaxLevelDif | 0 | |
| Party.MaxWaitInterval | 0 | |
| Party.MemberOfflineInterval | 1 | |
| Party.MoveCost | 0 | |
| Party.MoveEnabled | 0 | |

</p>
</details>
<details>
<summary>PersonalStore</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| PersonalStore.Disconnect | 0 | |
| PersonalStore.Enabled | 0 | |
| PersonalStore.MinLevel | 0 | |
| PersonalStore.Off | 0 | |
| PersonalStore.OffCount | 0 | |
| PersonalStore.OffDuration | 0 | |
| PersonalStore.OffTotalCount | 0 | |

</p>
</details>
<details>
<summary>Radiance</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Radiance.BindingDuration | 5 | |
| Radiance.BleedingDuration | 10 | |
| Radiance.BleedingRate | 5 | |
| Radiance.BlindingDuration | 10 | |
| Radiance.BlindingRate | 5 | |
| Radiance.ParalysisEffect | 90 | |
| Radiance.ParalysisRate | 5 | |

</p>
</details>
<details>
<summary>Raklion</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Raklion.Enabled | 0 | |
| Raklion.FailTimeMax | 0 | |
| Raklion.FailTimeMin | 0 | |
| Raklion.SuccessTimeMax | 0 | |
| Raklion.SuccessTimeMin | 0 | |

</p>
</details>
<details>
<summary>Refuge</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Refuge.MoveCost | 0 | |
| Refuge.MoveEnabled | 1 | |
| Refuge.MoveMinLevel | 0 | |
| Refuge.MoveParty | 1 | |

</p>
</details>
<details>
<summary>SantaVillage</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| SantaVillage.CheckSeason | 0 | |
| SantaVillage.Enabled | 0 | |
| SantaVillage.SantaClaus.Enabled | 0 | |
| SantaVillage.SantaClaus.GiftTime | 0 | |
| SantaVillage.SantaClaus.ItemBag | '' | |
| SantaVillage.Season | 0 | |

</p>
</details>
<details>
<summary>Scramble</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Scramble.Enabled | 999 | |
| Scramble.RepeatWordCount | 0 | |
| Scramble.Reward | '' | |
| Scramble.TotalWordCount | 0 | |

</p>
</details>
<details>
<summary>SecretShop</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| SecretShop.List | '' | |
| SecretShop.WarpTime | 0 | |

</p>
</details>
<details>
<summary>Skill</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Skill.AbsorbHPRate | 0 | |
| Skill.AbsorbSDRate | 0 | |
| Skill.ArchangelWillDamage | 0 | |
| Skill.ArchangelWillDuration | 0 | |
| Skill.ArchangelWillSkillDamage | 0| |
| Skill.BastionRate | 0 | |
| Skill.BastionReduction | 0 | |
| Skill.BastionSD | 0 | |
| Skill.BlindAdd | 0 | |
| Skill.BlindDiv | 0 | |
| Skill.BlindTime | 0 | |
| Skill.BlindValue | 0 | |
| Skill.BloodHowlingDamage | 0 | |
| Skill.BloodHowlingDuration | 0 | |
| Skill.BloodHowlingRate | 0 | |
| Skill.BossDebuffBlow | 0 | |
| Skill.BurstRWDurationAdd | 0 | |
| Skill.BurstRWDurationDiv | 0 | |
| Skill.BurstRWEffect1Div | 0 | |
| Skill.BurstRWEffect2Div | 0 | |
| Skill.CircleShieldDuration | 0 | |
| Skill.CircleShieldReduceAG | 0 | |
| Skill.CircleShieldReduceAGRate | 0 | |
| Skill.CureBuffRate | 0 | |
| Skill.DarkPlasmaAttackDistance | 8 | |
| Skill.DarkPlasmaAttackSpeed | 5 | |
| Skill.DarkPlasmaTargetCount | 5 | |
| Skill.DetectionRange | 0 | |
| Skill.EarthPrisonStunRate | 0 | |
| Skill.ElementalBerserkerI | 0 | |
| Skill.ElementalBerserkerIDamage | 0 | |
| Skill.ElementalBerserkerIDefense | 0 | |
| Skill.ElementalImmuneI | 0 | |
| Skill.ElementalImmuneII | 0 | |
| Skill.EnergyCheck | 1 | |
| Skill.FireScreamExplosionRate | 0 | |
| Skill.FixPowersOnBuff | 0 | |
| Skill.HasteRWDurationAdd | 0 | |
| Skill.HasteRWDurationDiv | 0 | |
| Skill.HasteRWEffect1Div | 0 | |
| Skill.HasteRWEffect2Div | 0 | |
| Skill.IllusionDuration | 0 | |
| Skill.IronDefenseDuration | 0 | |
| Skill.IronDefenseValue1 | 0 | |
| Skill.IronDefenseValue2 | 0 | |
| Skill.LeadershipCheck | 1 | |
| Skill.MagicArrowProjectiles | 0 | |
| Skill.MagicArrowSplashDamage | 0 | |
| Skill.MagicArrowSplashDistance | 0 | |
| Skill.MagicArrowSplashTargets | 0 | |
| Skill.MagicPinExplosionDamage | 0 | |
| Skill.MagicPinExplosionRate | 0 | |
| Skill.ManaShieldCastleSiegeLimit | 0 | |
| Skill.ManaShieldLimit | 0 | |
| Skill.MultiAttackCount | 40 | |
| Skill.MultiAttackNew | 1 | |
| Skill.MultiAttackTime | 100 | |
| Skill.ParalizeDebuffRate | 0 | |
| Skill.PlasmaBallAttackCount | 0 | |
| Skill.PlasmaBallAttackDistance | 0 | |
| Skill.PlasmaBallAttackSpeed | 0 | |
| Skill.PlasmaBallMoveDistance | 0 | |
| Skill.PlasmaBallMoveSpeed | 0 | |
| Skill.PlasmaBallTargetCount | 0 | |
| Skill.PoisonArrowDebuffRate | 0 | |
| Skill.PunishFirstHit | 0 | |
| Skill.PunishFrequencyPVM | 0 | |
| Skill.PunishFrequencyPVP | 0 | |
| Skill.PunishMaxDamage | 0 | |
| Skill.PunishRatePVM | 0 | |
| Skill.PunishRatePVP | 0 | |
| Skill.ReflectLimit | 25 | |
| Skill.SleepLimit | 70 | |
| Skill.SleepLimitTime | 70 | |
| Skill.SleepReuseTime | 1000 | |
| Skill.SplashDamagePercent | 100 | Skill aoe damage mod |

</p>
</details>
<details>
<summary>SkillTeleport</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| SkillTeleport.StateAttack0 | 0 | |
| SkillTeleport.StateAttack1 | 0 | |
| SkillTeleport.StateAttack2 | 0 | |
| SkillTeleport.StateAttack3 | 0 | |
| SkillTeleport.StateRemoveVP0 | 0 | |
| SkillTeleport.StateRemoveVP1 | 0 | |
| SkillTeleport.StateRemoveVP2 | 0 | |
| SkillTeleport.StateRemoveVP3 | 0 | |
| SkillTeleport.StateTime0 | 0 | |
| SkillTeleport.StateTime1 | 0 | |
| SkillTeleport.StateTime2 | 0 | |
| SkillTeleport.StateTime3 | 0 | |

</p>
</details>
<details>
<summary>SpecialMap</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| SpecialMap.CharacterCount | 0 | |
| SpecialMap.PVP | 0 | |

</p>
</details>
<details>
<summary>SwampOfDarkness</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| SwampOfDarkness.BattleTime | 0 | |
| SwampOfDarkness.BossAppearTime | 0 | |
| SwampOfDarkness.ClosedTimeMax | 0 | |
| SwampOfDarkness.ClosedTimeMin | 0 | |
| SwampOfDarkness.Enabled | 0 | |
| SwampOfDarkness.MaxPlayers | 0 | |

</p>
</details>
<details>
<summary>Teleport</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| TeleportCoordinateBuff | 57 241 | |
| TeleportFix | 1 | |
| TeleportRestrictBuff | 61 72 146 147 | |

</p>
</details>
<details>
<summary>SpecialMap</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| TormentedSquare.Enabled | 0 | |
| TormentedSquareSurvival.Enabled | 0 | |

</p>
</details>
<details>
<summary>Trade</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Trade.Enabled | 1 | |
| Trade.MaxWaitInterval | 0 | |
| Trade.MaxZen | 999999999 | |

</p>
</details>
<details>
<summary>Transaction</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Transaction.DuplicatedSerialDelete | 0 | |
| Transaction.SharedDuplicatedSerialDelete | 0 | |

</p>
</details>
<details>
<summary>Transfer</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| Transfer.Enabled | 0| |
| Transfer.PartyServer | -1 | |
| Transfer.Server | -1 | |

</p>
</details>
<details>
<summary>WorldBoss</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| WorldBoss.AOERange | 0 | |
| WorldBoss.Enabled | 0 | |
| WorldBoss.GuildPK | 0 | |
| WorldBoss.IncreaseDamagePerPoint | 0 | |
| WorldBoss.ItemBag | '' | |
| WorldBoss.MaxPKPoints | 0 | |
| WorldBoss.NormalRespawn | 0 | |
| WorldBoss.PKGAP | 0 | |
| WorldBoss.PKRange | 0 | |
| WorldBoss.RequiredPlayer | 0 | |
| WorldBoss.RequiredPointsToAttack | 0 | |
| WorldBoss.StartNotification | 0 | |

</p>
</details>
<details>
<summary>Misc</summary>
<p>

| Key | Default value | Description |
| --- | --- | --- |
| AttackRangeTolerance | 0 | |
| AttackTime.NullKick | 0 | |
| GLElementalDamageFix | 1 | |
| GremoryCase.FreeSpaceCheck | 1 | |
| Guardian.DisassembleItemBag | 0 | |
| HuntingRecord.Clear | 0 | |
| OnlyBaseStatForEquipment | 1 | |
| PlayerWalkSpeed | 400 | |
| ProtectorOfAcheron.Enabled | 0 | |
| QuestMU.Enabled | 0 | |
| RareIceDragonRate | 5 | |

</p>
</details>