Creating an application for the gPhone will be easy for anyone with a knowledge of Derma and Lua. Create a Lua file in garrysmod/lua/gphone/apps and give the file a unique name then paste the example code into the file and get to work! You can find resources and documentation for Derma on the Garry's Mod Wiki and I will be adding documentation on gPhone functions later

Note: All custom images should go in the materials/vgui/gphone/apps directory so the gPhone can automatically resource them

## Example App
Copy this to create your own app:

    local APP = {}

    APP.PrintName = "App Name"
    APP.Icon = "vgui/gphone/app_image.png"
    APP.Tags = {}
    APP.Gamemode = ""
    APP.AllowedUsergroups = {}
    APP.FPS = nil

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
    gPhone.AddApp(APP)


## App Format explained

    local APP = {} -- Creates the app table, this should be local

    -- Name that appears on the home screen
    APP.PrintName = "App Name"
    -- Path to the icon (materials/vgui/gphone/….)
    APP.Icon = "vgui/gphone/app_image.png"
    -- Short describing words for your app which may be used to help name a folder containing your app
    APP.Tags = {}
    -- Gamemode in which this app can be run, only use if the app has gamemode-specific functions or variables
    APP.Gamemode = "DarkRP"
    -- Usergroups which can use this app, all others will be directed to a denial screen. 
    APP.AllowedUsergroups = {}
    -- Used ONLY for games to detour the app's Think function into a ticker that attempts to call it X times per second
    APP.FPS = nil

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
    gPhone.AddApp(APP)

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