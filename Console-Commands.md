# Intro

Welcome to the console command page. Here you will find every command for this addon. Each section will explain what each command does and an example. Every command on this page is subject to change as this addon gets updated. Be sure to check back here often after downloading a new update. 

# TODO: add more information for each command
# TRizzleCreateBot
- <code>TRizzleCreateBot</code> <code>botname</code> <code>followdist</code> <code>dangerdist</code> <code>meleedist</code> <code>pistoldist</code> <code>shotgundist</code> <code>rifledist</code> <code>healthreshold</code> <code>combathealthreshold</code> <code>playermodel</code> <code>spawnwithpreferredweapons</code>
  - TRizzleCreateBot Bot 200 300 80 1300 300 900 100 25 alyx 1
# TRizzleBotCreateMenu
- <code>TRizzleBotCreateMenu</code>
  - Opens a derma menu that assists with creating a TRizzleBot.
# TRizzleBotRegisterWeaponMenu
- <code>TRizzleBotRegisterWeaponMenu</code>
  - Opens a derma menu that assists with registering a weapon.
# TBotSetFollowDist
- <code>TBotSetFollowDist</code> <code>targetbot</code> <code>followdist</code> 
  -  TBotSetFollowDist Bot 200
# TBotSetDangerDist
- <code>TBotSetDangerDist</code> <code>targetbot</code> <code>dangerdist</code> 
  - TBotSetDangerDist Bot 300
# TBotRegisterWeapon
- <code>TBotRegisterWeapon</code> <code>targetbot</code>  <code>weapon</code> <code>weaponType</code> <code>hasScope</code> <code>hasSecondaryAttack</code> <code>SecondaryAttackCooldown</code> <code>maxStoredAmmo</code> <code>ignoreAutomaticRange</code> <code>reloadsSingly</code>
  - TBotRegisterWeapon Bot weapon_crossbow Sniper true false 30.0 12 false false
# TBotAddPreferredWeapon
- <code>TBotAddPreferredWeapon</code> <code>targetbot</code> <code>weapon</code>
  - TBotAddPreferredWeapon Bot weapon_crossbow
# TBotRemovePreferredWeapon
- <code>TBotRemovePreferredWeapon</code> <code>targetbot</code> <code>weapon</code>
  - TBotRemovePreferredWeapon Bot weapon_crossbow
# TBotClearPreferredWeaponList
- <code>TBotClearPreferredWeaponList</code> <code>targetbot</code>
  - TBotAddPreferredWeapon Bot
# TBotSetMeleeDist
- <code>TBotSetMeleeDist</code> <code>targetbot</code>  <code>meleedist</code>  
  - TBotSetMeleeDist Bot 80
# TBotSetPistolDist
- <code>TBotSetPistolDist</code> <code>targetbot</code>  <code>pistoldist</code>  
  - TBotSetPistolDist Bot 1300
# TBotSetShotgunDist
- <code>TBotSetShotgunDist</code> <code>targetbot</code>  <code>shotgundist</code>  
  - TBotSetShotgunDist Bot 300
# TBotSetRifleDist
- <code>TBotSetRifleDist</code> <code>targetbot</code>  <code>rifledist</code>  
  - TBotSetRifleDist Bot 900
# TBotSetHealThreshold
- <code>TBotSetHealThreshold</code> <code>targetbot</code>  <code>healthreshold</code>  
  - TBotSetHealThreshold Bot 100
# TBotSetCombatHealThreshold
- <code>TBotSetCombatHealThreshold</code> <code>targetbot</code>  <code>combathealthreshold</code>  
  - TBotSetCombatHealThreshold Bot 25
# TBotSetPlayerModel
- <code>TBotSetPlayerModel</code> <code>targetbot</code>  <code>playermodel</code>  
  - TBotSetPlayerModel Bot alyx
# TBotSpawnWithPreferredWeapons
- <code>TBotSpawnWithPreferredWeapons</code> <code>targetbot</code>  <code>1 or 0</code>  
  - TBotSpawnWithPreferredWeapons Bot 1
# TBotSetModelSkin
- <code>TBotSetModelSkin</code> <code>targetbot</code>  <code>desiredskin</code>  
  - TBotSetModelSkin Bot 0
# TBotSetModelBodyGroup
- <code>TBotSetModelBodyGroup</code> <code>targetbot</code>  <code>row</code>  <code>number</code>
  - TBotSetModelBodyGroup Bot 0 0
# TBotSetDefault
- <code>TBotSetDefault</code> <code>targetbot</code>  
  - TBotSetDefault Bot