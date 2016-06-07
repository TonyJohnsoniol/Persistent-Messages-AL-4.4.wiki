# Persistent Messages for AL v4.4

## Introduction
Persistent Messages is a script made for Altis Life to save messages received from players to the database which can be pulled out and put into the messages UI. This means the messages will save so when you leave the server then join back the old messages you had received will be in you're messages. It will also tell you when you received the message at the exact time and date.

## Setup
The setup for persistent messages is very easy you just need to follow every step carefully.
Be sure to make a backup of you're missions files, such as Altis_Life.Altis and life_server.


### Step 1

Download the zip of the repositry. [Here](https://github.com/GetSomePanda/Persistent-Messages-AL-4.4/archive/master.zip)

### Step 2

Execute the addCellPhone.sql thats inside the zip file on you're altislife database.
This will create a cellphone table which will save all messages.

### Step 3 (Adding Client Scripts)

Open my persistent messages Altis_Life.Altis, also open you're current Altis_Life.Altis,
Now basically what you will be doing is adding / chaging what I have done to you're current mission.

Go to you're CFGRemoteExec.hpp and add these lines under the class functions make sure there near the end of the list.
`F(DB_fnc_cellPhoneRequest,SERVER)
F(DB_fnc_saveCellPhone,SERVER)	
F(DB_fnc_getRealTime,SERVER)
F(life_fnc_setupCellPhone,CLIENT)` 
https://gyazo.com/d4e5636f3e29282b8cddc7fe8540d067

Now open my Config_SpyGlass.hpp then open you're Config_SpyGlass.hpp
Add the functions inside the arrays to your existing arrays. The arrays are the {}.
Make sure you add them to the list already made, do not overwrite.

Now go to the Functions.hpp and copy the class Cellphone and put it under your Life_Client_Core.
https://gyazo.com/c18c0f6163063aab00509075d71eea18

Now go into the core folder and copy the cellphone folder and put it in your core folder in your .Altis folder.
https://gyazo.com/bd51c1bb3d6af6e338c746d15a03d1b1

Then go into my pmenu folder and copy the file and put it in your pmenu folder.
https://gyazo.com/bd8b243f802d4997d6c38ac7ece47c82

Then go to the session foldder, open the file copy and paste all of the text in the file and add it to your fn_updateRequest.sqf.
https://gyazo.com/01c08687bb676ec388a98b8a76dc21a2

Then go to my init file inside the core folder, open it, then copy the line and put it under [] call life_fnc_setupEVH; in you're init file that is located in the core folder of your mission.
https://gyazo.com/5519f9dece57cd28b257ab366f3c3468

Now go back to my Altis_Life.Altis folder then go into the dialog folder, copy the cell_phone + oldmessages file into your dialog folder.
https://gyazo.com/51859878edb9b867330795abbc1b82c5
Then open the masterhandler and copy the line and put it in your masterhandler at the bottom.
https://gyazo.com/413c6b2bdec70d6f6ece3d7b8c6315fd

Now you are finished with the client stuff. You are pretty much nearly done just the server stuff and you are ready.

### Step 4 (Adding Server Scripts)

Go to your life_server and my life_server.

Copy my functions file and paste it in your life_server, make sure you click replace.
https://gyazo.com/238ac9b607fc8dad7dc0380f3658d0a0

Then open the config file and copy the 3 lines under the class MYSQL, paste these lines under the existing lines under you're class MYSQL.
https://gyazo.com/76dce3e42da83cd7deabcae0e4d28cb8

Now the last step is to go into the functions folder then into the MYSQL folder, copy all the files in there and put it in you're functions\MySQL folder.
https://gyazo.com/a4b95a1f768156bc2778df4144f8ed0f

Now you are done and able to use it.
If you have any issues click [HERE](https://github.com/GetSomePanda/Persistent-Messages-AL-4.4/issues/new).

Hopefully I explained it well enough for you to get it working :D.