# Intro
Welcome to the registering weapons page, you are probably here because you want to register a weapon so the bots know how to use them.

# The ways to register a weapon
There are three ways to register a weapon
1. Using the TBotRegisterWeapon console command
2. Using the TRizzleBotRegisterWeaponMenu console command [**Recommended**]
3. You create an addon and use the RegisterTBotWeapon function

# Registering a weapon using TBotRegisterWeapon
To register a weapon using the TBotRegisterWeapon console command you need the weapon you are trying to register's class name. You can get this by right-clicking the weapon in the spawn menu and selecting the copy option. This should add the weapon's class name to your clipboard. Now there are two required arguments to the console command, after that, the addon will assume the default parameters. The first parameter is the class name all you would have to do is type or paste in the class name. The second parameter is the weapon type there are currently 7 available weapon types, Rifle, Melee, Pistol, Sniper, Shotgun, Explosive, and Grenade. Just type in the weapon type based on the type of weapon you are registering. The third parameter is if the weapon has a scope, you should either enter 1 [Yes] or 0 [No]. The fourth parameter is if the weapon has a secondary attack, once again you should either enter 1 [Yes] or 0 [No]. The fifth parameter is the time before the bot can use the secondary attack again, by default this is 30 seconds, you can set this to any valid number. The sixth parameter is the maximum stored ammo, if you set this to 0 the default is 6 clips of ammo, if you choose a number greater than 0 that will be the **total amount of ammo carried**. The seventh and final parameter is if the bot should ignore the automatic range system, if you set this to 1 [Yes] then the bot will always press and hold its attack button when firing this weapon if it is automatic. If you set it to 0 [No] then the bot will fire in bursts if the enemy is far away. The bot will always press and hold if an enemy is close. You can now hit enter and the weapon will now be registered.
