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

### Step 3

Open my persistent messages Altis_Life.Altis, also open you're current Altis_Life.Altis,
Now basically what you will be doing is adding / chaging what I have done to you're current mission.

Go to you're CFGRemoteExec.hpp and add these lines under the class functions make sure there near the end of the list.
`F(DB_fnc_cellPhoneRequest,SERVER)
F(DB_fnc_saveCellPhone,SERVER)	
F(DB_fnc_getRealTime,SERVER)
F(life_fnc_setupCellPhone,CLIENT)` 


Now open my Config_SpyGlass.hpp then open you're Config_SpyGlass.hpp
Add the functions inside the arrays to your existing arrays. The arrays are the {}.
Make sure you add them to the list already made, do not overwrite.

Now go to the Functions.hpp and add this under class Life_Client_Core 
`class CellPhone `
`{`
        `file = "core\cellphone";`
	`class cellPhoneCheck {};`
	`class setupCellPhone {};`
	`class messagesMenu {};`
	`class lbChanged {};`
	`class deleteMessage {};`
	`class replyMessage {};`
`};`


