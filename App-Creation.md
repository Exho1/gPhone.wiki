Creating an application for the gPhone will be easy for anyone with a knowledge of Derma and Lua. Create a Lua file in garrysmod/lua/gphone/apps and give the file a unique name then paste the example code into the file and get to work! You should handle any serverside stuff through a seperate file in lua/autorun using the 'gPhone_ReceivedClientData' hook to track the 'gPhone_DataTransfer' net message.

Note: All custom images should go in the materials/vgui/gphone/apps directory so the gPhone can automatically resource them
Note 2: Apps do NOT run in the background, they stop running after the player jumps to the homescreen

## Example App
Copy this to create your own app:

    local APP = {}

    APP.PrintName = "App Name"
    APP.Icon = "vgui/gphone/app_image.png"
    APP.Author = "Coder Name"
    APP.Tags = {}
    APP.Gamemode = ""
    APP.AllowedUsergroups = {}
    APP.FPS = nil
    APP.Hidden = false

    -- Called when your App opens
    function APP.Run( objects, screen )
	
    end

    -- Called when the phone screen's Think function is called
    function APP.Think( screen )
	
    end

    -- Overrides the phone screen's Paint function
    function APP.Paint( screen )
	
    end


    -- Called when the app is told to close and the app's objects are about to be cleaned up
    function APP.Close()
	 
    end

    -- Adds this application to the phone
    gPhone.addApp(APP)


## App Format explained

    local APP = {} -- Creates the app table, this should be local

    -- Name that appears on the home screen
    APP.PrintName = "App Name"
    -- Path to the icon (materials/vgui/gphone/….)
    APP.Icon = "vgui/gphone/app_image.png"
    -- Your name which can be used to attribute this app to you
    APP.Author = "Coder Name"
    -- Short describing words for your app which may be used to help name a folder containing your app
    APP.Tags = {}
    -- Gamemode in which this app can be run, only use if the app has gamemode-specific functions or variables
    APP.Gamemode = "DarkRP"
    -- Usergroups which can use this app, all others will be directed to a denial screen. 
    APP.AllowedUsergroups = {}
    -- Used ONLY for games to detour the app's Think function into a ticker that attempts to call it X times per second
    APP.FPS = nil
    -- Prevents the app from appearing on the homescreen initially 
    APP.Hidden = false

    -- Called when your App opens
    function APP.Run( objects, screen )	
	-- 'screen' is gPhone.phoneScreen
	-- 'objects' is gApp["_children_"]

	-- Create your parent panels in the objects table so they can be removed when the app closes.
	--[[ ex:
		objects.Panel = vgui.Create("DPanel")
		
		local button = vgui.Create("DButton", objects.Panel)
	]]
    end

    -- Called when the phone screen's Think function is called
    function APP.Think( screen )
        -- Using APP.FPS sets this function to attempt to run X times per second, it detours off the Think hook
        -- Most game logic like moving objects or detecting keys should go in here
    end

    -- Called when the app is told to close and the app's objects are about to be cleaned up
    function APP.Close()
        -- Note: You do NOT have to rotate the phone or hide any panels in the 'objects' table
        -- The phone will automatically remove all app elements to make it presentable for the home screen
    end

    -- You can create your own functions and reference them in the default APP functions
    -- Its just for neatness and the existance of custom functions is entirely optional

    function APP.Paint( screen )
	-- Overrides the phone’s screen’s paint function
	
	-- You will have to draw your own background
	-- draw.RoundedBox(2, 0, 0, screen:GetTall(), Color(0, 0, 0))
	-- Don't put any Derma in here, only surface and draw libraries
    end

    -- Adds the app to the phone
    gPhone.addApp(APP)

## Security
As a rule of thumb, you should never trust the client with anything. Especially not when making apps that deal in money, points, or other items that you would not want players to be able to exploit. You should check values against similar conditions on both the client and server so that any caught on the server could be assumed that the player is cheating. A good example would be the Finances app

Here is the client-side portion of the finances app, it checks the basics like sending money to yourself or wiring negative money. The purpose of this is to prevent legitimate players from screwing around with money and it will stop them here.

    if not IsValid(targetPlayer) or targetPlayer == LocalPlayer() then
        gPhone.chatMsg( "Invalid target to wire money to!" )
        return
    elseif moneyAmount == nil or moneyAmount <= 0 or math.abs(moneyAmount) != moneyAmount then
        gPhone.chatMsg( "Invalid amount of money to wire!" )
        return
    elseif moneyAmount > tonumber( LocalPlayer():getDarkRPVar("money") ) then
        gPhone.chatMsg( "You do not have enough money to send!" )
        return
    end

Now we jump the server-side part under sv_phone.lua. Here I run through the same checks as on the client just a little differently before transferring money. The only legitimate catch here would be if the player logged off before the transaction could be completed, besides that everyone who caught here could be considered a cheater. Its not definite as glitches can happen but 9 times out of 10, they will have used clientside files instead of the phone. 

    if not IsValid(target) or target == ply then
        gPhone.chatMsg( ply, "Unable to complete transaction - invalid recipient" )
        return
    end

    -- If a negative or string amount got through, stop it
    if amount < 0 or amount == nil then 
        gPhone.chatMsg( ply, "Unable to complete transaction - nil amount" )
        return
    else
    -- Force the amount to be positive. If a negative value is passed then the 'exploiter' will still transfer the cash 
        amount = math.abs(amount) 
    end

    -- Make sure the player has this money and didn't cheat it on the client
    if plyWallet > amount then 	
        -- Last measure before allowing the deal, call the hook
        local shouldTransfer, denyReason = hook.Run( "gPhone_ShouldAllowTransaction", ply, target, amount )
        if shouldTransfer == false then
            if denyReason != nil then
                gPhone.chatMsg( ply, denyReason )
            else
                gPhone.chatMsg( ply, "Unable to complete transaction, sorry" )
            end
        return
    end

Be careful when dealing with currency, security should be your top priority. 

## Badges
You can add and remove badges on your app's homescreen icon as you please. Using the 'incrementBadge' and decrementBadge' functions to add or subtract 1 notification. As of 1/27/15 these badges do not save over sessions but likely will later on. 

### gPhone.incrementBadge( app, id )
Adds a badge or updates an existing one to the homescreen app. Both arguments are strings; 'app' is the case-insensitive name of the app and 'id' is a unique string which identifies this badge.

### gPhone.decrementBadge( app, id, bAll )
Removes a badge entirely or decreases an existing one. The first two arguments function as the incrementBadge function above but the third (optional) argument is a boolean. On true, it will remove all badges from that app regardless of id

## Notifications

You can also alert your players of app events using the two types of phone notifications available. You have the Alert notification which requires the player to select one of two options to continue or the Banner notification which requires no input to continue.

### gPhone.notifyAlert( tbl, optionFunction1, optionFunction2, bOneOption, bCloseOnSelect )

`tbl = {title="My question", msg="Would you like to continue?", options={"Nope", "Yup"}}`

That is how the table should look for the alert. The two option functions correspond to their key in the tbl.options table and they have two arguments ( pnl, value ) which are the alert panel and chosen value respectively. In this example 'optionFunction1' will be run when the client selects the "nope" button. The standard should be the 'negative' option comes first followed by a 'positive' one. bOneOption means that this alert will only have one choice in which case you don't have to include the second 'options' table entry or a second function. bCloseOnSelect determines if the panel should close when a button is selected, it is true by default.

### gPhone.notifyBanner( tbl, onClickFunc )

`tbl = {msg="Exho wants you to play gPong!", app="gPong"}`

This table example shows how the banner notification should be set up. Its pretty simple where the msg is whatever you want written and app is the name of the app that sends this notification (if any). The app key is also used to get the homescreen icon of that app which when clicked launches the app. The onClickFunc does exactly what it says and runs with one argument ( the app name from your table ), you can use it to launch the notifying app.

## Saving data

The gPhone has a clientside system built in to write and read table saved through a text document. You can use this to save highscores, difficulty, a level, or whatever you need. Its not secure as it is on the client's computer so anyone with a little dedication and knowledge can edit the json string in the text document

`gPhone.setAppData( app, key, value )`

`gPhone.getAppData( app, key )`