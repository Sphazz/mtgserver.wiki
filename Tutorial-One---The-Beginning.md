**NOTE:** This is a copied entry from an [archive](https://web.archive.org/web/20201117142017/https://github.com/ModTheGalaxy/mtgserver/wiki) of the mtgserver and was not written by me, some directions may be out of date, others may not work. Mtgserver is archived and the source code far behind that of SWGEmu's latest releases.

# Tutorial Screenplay One - The Beginning
Due to many requests for information regarding screenplays and quests, I've put together a small screenplay to show you how a simple screenplay is made and the files needed. The intention is to build on this to make a series of sample quests that can be used to produce your own screenplays and content. More detailed information is commented in the actual screenplay file. I would suggest, if you decide to follow this guide, you do the quest and try to follow the code in each of the files.

So, what's needed for this basic screenplay?
* The NPC files.
* The screenplay file.
* A conversation template.
* A conversation handler.
* Brief overview of the plot.

Screenplay starts in the cantina in Mos Eisley, with Han and Chewie sitting in an alcove at the back of the cantina. It has the Millennium Falcon Parked behind Mos Eisley starport. Han just wants you to check up on the Falcon for him.

Git commit for all the files needed. [https://github.com/ModTheGalaxy/mtgserver/commit/4540aef1d577d130d4001078ec2409a179f123ef](https://github.com/ModTheGalaxy/mtgserver/commit/4540aef1d577d130d4001078ec2409a179f123ef)

So let's run through the files.

# The NPC files
I copied an existing template file of Han Solo and renamed it tutorial_0001_han_solo.lua. Opened it up and changed the template name to tutorial_0001_han_solo. There are three instances in the file. I also added it to the serverobjects file that calls all the template files.

# Screenplay file
This contains all the code functions for everything that happens during the quest. I copied the blank screenplay base file and edited with new name and saved the the custom screenplays folder `/the_tutorial`.

# The Conversation template
This is the file that contains the actual speech and player options you see on screen when talking to an NPC. Each chunk of code in the template is called a screen and must have its own unique ID. It will show what the NPC is saying and any player responses. In this example The NPC dialogue is custom text, but it can use strings as well.

This is the code for the first screen of the conversation.

```
first_screen = ConvoScreen:new {
	id = "first_screen",
	-- leftDialog = "",
	customDialogText = "Listen kid, if you wanna get on around here, you're gonna have to learn to code!",
	stopConversation = "false",
	options = {
		{"Why", "why"},
		{"What if I don't want to?", "exit_one"}
	}
}
tutorial_0001_han_solo_convo_template:addScreen(first_screen);
```

and this is what the player should see for the first screen.

![](https://i.imgur.com/4jQyDfe.jpg)

You can see, the NPC text in the customDialogText line and the player responses in the options line.

The responses have two entries, the first is the speech, the second is the ID of the screen that selecting that options takes you to. So in this case if you click Why, the code for the next screen is:

```
why = ConvoScreen:new {
	id = "why",
	customDialogText = "Because it's where the excitement is kid. Your own custom adventures, your very own story to tell. Sound good to you?",
	stopConversation = "false",
	options = {
		{"It's what i need to do, count me in!", "great_kid"},
		{"Sounds like rubbish to me!", "exit_one"}
	}
}
tutorial_0001_han_solo_convo_template:addScreen(why);
```

And the player will see this.

![](https://i.imgur.com/XSL6LBT.jpg)

If the stopConversation line is false there must be options for the player to select. Correspondingly, if it's set to true, then there can be no player options and the convo will end.

Like this:
```
exit_one = ConvoScreen:new {
	id = "exit_one",
	customDialogText = "Then it looks like you're set for a life cleaning up Ewok Poodoo! Get lost kid!",
	stopConversation = "true",
	options = {}
}
tutorial_0001_han_solo_convo_template:addScreen(exit_one);
```

![](https://i.imgur.com/Y6whFWb.jpg)
This is the basic format for any conversation, which can have as many screens as you need for the quest etc.

# The Conversation Handler
This is the code that specifies what screen the player is shown when you first click a conversable NPC, it then calls the functions in the main screenplay when a player makes a choice during a convo. It can either be written into the main screenplay file, or it's own file. I would only make a seperate file for it if it was a very involved screenplay with lots of functions and tasks as it can make the file very big and harder to read. For this tutorial, it's kept in the screenplay file.

It can be quite a daunting set of code to follow, but just remember it does only the two things mentioned above. what the player sees and what the player does.

In its simplest form it actually is very basic as uses code elsewhere, that at the moment, you wont need to worry about. This is the basic screen handler code.
```
tutorial_0001_han_solo_convo_handler = conv_handler:new {}

function tutorial_0001_han_solo_convo_handler:getInitialScreen(pPlayer, pNpc, pConvTemplate)

	local convoTemplate = LuaConversationTemplate(pConvTemplate)

		return convoTemplate:getScreen("first_screen")
	end
end

function tutorial_0001_han_solo_convo_handler:runScreenHandlers(pConvTemplate, pPlayer, pNpc, selectedOption, pConvScreen)
	local screen = LuaConversationScreen(pConvScreen)
	local screenID = screen:getScreenID()

	return pConvScreen
end
```

So let's start to break it down.

```
tutorial_0001_han_solo_convo_handler = conv_handler:new {}
```

This is the name of the new handler uses the convo handler code located elsewhere. It is also in the used in the template file header. Look for:

```
luaClassHandler = "tutorial_0001_han_solo_convo_handler",
```

The first chunk of code deals with the initial screen the player sees, based on certain criteria set inside it. So our sample is this:
```
function tutorial_0001_han_solo_convo_handler:getInitialScreen(pPlayer, pNpc, pConvTemplate)

	local convoTemplate = LuaConversationTemplate(pConvTemplate)

	if (CreatureObject(pPlayer):hasScreenPlayState(1, "tutorial_one")) then
		
		return convoTemplate:getScreen("task_one_active")
	
	elseif (CreatureObject(pPlayer):hasScreenPlayState(2, "tutorial_one")) then

		CreatureObject(pPlayer):addCashCredits(10000, true)
		CreatureObject(pPlayer):playMusicMessage("sound/ui_npe2_quest_credits.snd")
		CreatureObject(pPlayer):sendSystemMessage(" \\#FFFF00\\Quest completed:  \\#FFFFFF\\Checking the Falcon.")
		CreatureObject(pPlayer):removeScreenPlayState(2, "tutorial_one")
		CreatureObject(pPlayer):setScreenPlayState(4, "tutorial_one")
		return convoTemplate:getScreen("task_one_complete")

	elseif (CreatureObject(pPlayer):hasScreenPlayState(4, "tutorial_one")) then
		return convoTemplate:getScreen("quest_complete")

	else	
		return convoTemplate:getScreen("first_screen")
	end
end
```

This contains three if statements that have the states the player may have in this screenplay. If the player has none of those, it returns the first screen of the conversation.

So in order.
* state 1 - task one active - Returns a task incomplete screen.
* state 2 - task one complete - Here a reward is issued. Returns the task complete screen.
* state 3 - quest has been completed - Returns the quest complete screen.
* If none of the above then the first screen is returned to the player.

The last part deals with what the player does, by using the screen name to start the relevant function in the screenplay.
```
function tutorial_0001_han_solo_convo_handler:runScreenHandlers(pConvTemplate, pPlayer, pNpc, selectedOption, pConvScreen)
	local screen = LuaConversationScreen(pConvScreen)
	local screenID = screen:getScreenID()

	if (screenID == "accept_task_one") then
		CreatureObject(pPlayer):setScreenPlayState(1, "tutorial_one")
		CreatureObject(pPlayer):playMusicMessage("sound/ui_npe2_quest_received.snd")
		CreatureObject(pPlayer):sendSystemMessage(" \\#FFFF00\\Quest received:  \\#FFFFFF\\Checking the Falcon.")
	end
	return pConvScreen
end
```

So this is the actual screen handler chunk. In this short screenplay, the player has only one choice to make, to do the task or not. If you accept, the screen name is "accept_task_one", find it in the template file.

So when that option is clicked, the function does this:

Sets the players screenplay state to accepted_task, plays a music message and sends the player an on screen message.

Follow it as you do the task and see how it works in practice.

All conversation handlers are based on this and range from simple like this one to complex ones for some of the bigger quests.

# The Screenplay Functions
The screenplay spawns the NPC's needed and the Falcon behind the starport. It also spawns an active area. So whats an active area?

Basically it's just a circular area you set the position and radius of, you set up an observer, in this case "ENTEREDAREA" which fires the notifyEnteredAreaOne function when anything enters it. The active area is used extensively in pre existing and now also, custom content so that's why it's being used here.

The notifyEnteredAreaOne fuction then determines the appropriate course of action for the object entering the area.

In our case, if it's anything other than a player it ignores it, if the player does not have the screenplay state, it ignores them too. But, if the player has the correct state, it runs this piece of code:

```
CreatureObject(pPlayer):sendSystemMessage(" \\#FFFF00\\<Communicator>  \\#FFFFFF\\Ok Kid, looks like she's all in one piece, come on back to the cantina.")
CreatureObject(pPlayer):playMusicMessage("sound/ui_quest_waypoint_patrol.snd")
CreatureObject(pPlayer):removeScreenPlayState(1, "tutorial_one")
CreatureObject(pPlayer):setScreenPlayState(2, "tutorial_one")
```

This sends a message, plays some music and removes the original screenplay state. It does this as the active area would trigger every time the player went in and out of the area, which we don't want, it then sets the state to the next so the quest can continue.

Once the player returns to Han in the cantina, that state is removed and the final quest_complete state is set.

Hope you find this useful and if you have any questions, please post on either the forum or consider joining the [MtGServer discord here](https://discord.gg/p9cqCDT).

Any and all feedback is welcome.