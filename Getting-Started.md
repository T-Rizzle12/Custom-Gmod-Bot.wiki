# Intro

You install the addon and don’t know what to do. Well you came to the right place. Here I will talk about to how create and customize your bot. What are you waiting for let’s start.

# Creating the bot

Ok, first things first, you need to create a multiplayer game, with at least 2 player slots, “1 for you and 1 for the bot.” Once you have done that and you have loaded into the server you are ready for the next part.

Now that you have loaded in, it’s time to create your bot. First, you should open your developer console. Second, enter <code>TRizzleCreateBot</code> into the console. Now before you send the command you need to give your bot a name. If you don’t name your bot, nothing will happen. For tutorial purposes I will set the name of my bot to Bot. Your command should like something like this <code>TRizzleCreateBot Bot</code>, there is more arguments for the TRizzleCreateBot command but for this tutorial you should only specify the bot’s name.

If you haven’t noticed already, after entering the command a “player” has joined your server. This is your bot. The bot should follow you wherever you go. If the bot gets stuck on walls then the map your are on might not have any navigation mesh. You should generate some so the bot can follow you properly. 

# Changing the bot’s player model 

Time for some customization. For this tutorial, I only show the <code>TBotSetPlayerModel</code> command. There will be more pages for each command that will explain what they do in detail and how to use them. 

TBotSetPlayerModel will set the player model of specified bot. If no player model is given or the player model given is invalid. It will default to kleiner.

Lets change your bots player model to Alyx. Open the developer console and enter <code>TBotSetPlayerModel</code> <code>botname</code> <code>alyx</code>. Here is an example: <code>TBotSetPlayerModel Bot alyx</code> 

If you did this correctly your bot should of swapped its player model to Alyx. If you haven’t noticed already that I put in alyx lowercase. That is the model’s simple name. My addon will convert the simple name into a model path and apply it on the bot. Most of the time the player model selector should give you the simple name when hovering your mouse over a model. If it doesn’t work contact the owner of the addon for the simple name of the model.

# Outro

That’s all folks. There will be other pages explaining the other console commands, but until then enjoy your bot.