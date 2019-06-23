**This manual is for the version: 3.1.7034.22231(ENG)**  
Unless especially pointed out,all the functions following mentiond is available in servers(TShock or not).

# Overlook
This hack is named "QTRHacker" of which the first letter "Q" is from my name.
It has been 4 years since the time I began to make this hack and now the developing is delayed for my busy studying in school.After my college entrance examination next year,I'll back to this again.
In the last 4 years,this hack has been rebuilt several times.Now it's much stronger than other memory hacks of Terraria.

# FaQ & MainPage
* .NET Framework 4.6.2 is needed.
* VC redist is needed.
* Parts of functions aren't supported on 32 bit system.
* If it completely doesn't work,run it as administrator.

**If you've tried all above but it still doesn't work,please report it on github in details.**

For developers,this hack provides a view of some key information of memory of Terraria on the mainpage.  
Drag(hold) the cross to Terraria game window and release it,the hack'll be actived.

# Basic
Parts of functions here is switchable,which has rings following them that will be lighted when enabled.
## Basic-1
Provides some basic functions such as "Infinite Life" and "Infinite Minion".
They are common but useful.
Note that the function "Immune Debuffs" only removes a part of debuffs.
## Basic-2
* "Projectiles Ignore Tiles"/"Grab Items Far Away" is visible only for you,so don't worry about whether others would see it.
* "GoldHole Drops Bags" lets the projectile calld "gold hole"(ID:518) drop teasure bags instead of gold coins.The teasure bag is defaultly set to MoonLord bag,which cannot be modified without the hack being modified.
* "SlimeGun Burns NPCs" lets your slime gun burn all type of NPCs,including friendly or not.
* "Strengthen VampireKnives" let your Vampire Knives throw projectiles in all direction.
## Advanced
		This page provides the functions that others would not have.They are rare and powerful.
* "Burn All NPCs" is more strengthened than "SlimeGun Burns NPCs".
* "Burn All Players" is not available in TShock servers.
* "Pour Lava Onto Players" sometimes does nothing and even causes crashing.
* "Random UUID" allows you to randomly regenerate your Terraria UUID,which can be found in file "config.json" outside your saves directory.This function makes no sense for you if you don't know what it means.
* "Explore The Whole World" trys to reveal the whole world on MAP,just press m then you can see the similar thing you've ever seen in TEdit when you're editing a game-generated map.
* "Right Click On Map To TP" allows you to TP to wherever you want.Just view the MAP(press m in game) and right click the place you want to go.Note that if you jumps a long distance in y-axis,you'll be considered falling down from a high place and be hurt severely.So you'd better enable the function "Infinite Life" beforing using this function.
* "Jigsaw With Pixel Image" transform a pixel image into a architecture in Terraria.Relevant configuration file can be found in configs directory.The pixel image neede must satisfy the following condition:
>1.Filled the wanted pixel with any color.  
>2.Remove the pixel you don't wanted.  
>Paint.NET is lightweight/good tool for this.
* "Harp Left Click To TP" is wasted.Don't ever click it again.
## Event
Some invasion events are provided.
## Builder
Some functions about building is provided.
## Miscs
"Show Invisible Players" only shows parts of body of players.But it's enought.

# Players
There's a list that lists all players actived in game.When someone left the game,the corresponding entrie will be removed.  
**The player you're controlling will have a red name.**  
Once you click one entries in the list,the relevant player information will be shown in the table in the bottom,which shows player's key information such as Life and Mana.  
By clicking "TP" on rightside you can jump to the player selected.  
"Add Buff"/"Set Pet"/"Set Mount" are not available for the players you're not controlling.  
Press "Edit" the Player Editor will be opened.

# Player Editor
It's important to introduce the Player Editor in a new section because this is the core function of this hack.
## Character
Player Editor opened,you will see player information,such as Hair Type,Skin Color,Max Life on the form.You can fill in the textbox then click "Confirm" to apply the change to game.
## Inventory
In this tab,you can see a table contain all the items in your inventory except the coins/ammo/garbage.  
Left click an item then the item will be selected.In the meantime,the information of this item will be filled in the right side form.  
You can modify any property of any item then click "Confirm",the properties will be applied to the item.  
The small slots in the middle is the alternative items,which will give you corresponding items when double-clicked.You can modify the items it hold by right clicking the alternative item slot.  
Click "Save" and select a file you can save your current inventory to a file.Note that this will also save armors/dyes.In a word,it saves everything you're bringing.  
Click "Load" and select a ".inv" file you can load a inventory from a file.The ".inv" file should be generated by the mentioned "Save".  
"Save(P)" and "Load(P)" are similar to the above two.Particularly,it also saves items' properties while the above does not.  

"Initialize" allows you to intialize a item's information.  
1. If you want to get a new item,you should fill the textbox "Type" then click "Initialize" instead of "Confirm".
2. Modifying item's prefix is similar to above.
3. The actual rules of this is:
>Initialize the item with specified Type and Prefix.  
>If the specified Stack is 0,set to 1.

## Armor
Functions here is similar to Inventory's.

# Projectile
This hack allows you to emit custom projectiles in an instant.Just use this function.  
In this page,select a projectile in the list then click "Compile",you'll see the effect.  
Do you want to custom your own projectiles?I'll prepare an introduction for this function later.  

# Scripts
You can program your own hack functions by writing a script for this hack.  
Interested in this,you can read the code on your own and try modifying it.  
I'll prepare an introduction for this.  

# Misc
This page is not so full.  
In my plan,the functions that cannot be classified will be put here.  
So far there're two functions,"Items Wiki" and "Summon NPC".  
"Items Wiki" useful when you don't know the Type ID of an item.  
In the Wiki you can see not only all items in Terraria but also their detail information.  
By double clicking an item you can instantly get a full stack of that item.  
On the right side,you can see two recipe form named "Recipe(From)" and "Recipe(To)",which you can double click to jump to the recipe-relevant item.  
If you're in search of item with its name,you can go to the "Search" tab and type the name of the item you want then click "Search".  
	