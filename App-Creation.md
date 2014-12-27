Creating an application for the gPhone will be easy for anyone with a knowledge of Derma and Lua. Create a Lua file in garrysmod/lua/gphone/apps and give the file a unique name then paste the example code into the file and get to work! You can find resources and documentation for Derma on the Garry's Mod Wiki

## Example App
Copy this to create your own app

    local APP = {}

    APP.PrintName = "App Name"
    APP.Icon = "vgui/gphone/app_image.png"
    APP.Gamemode = nil
    APP.AllowedUsergroups = nil

    -- Called when your App opens
    function APP.Run( objects, screen )
	
    end

    -- Called when the phone screen's Think function is called
    function APP.Think( screen )
	
    end

    -- Overrides the phone screen's Paint function
    function APP.Paint( screen )
	
    end

    -- Adds this application to the phone
    gPhone.AddApp(APP)


## App Format explained

    local APP = {} -- Creates the app table, this should be local

    -- Name that appears on the home screen
    APP.PrintName = "App Name"
    -- Path to the icon (materials/vgui/gphone/….)
    APP.Icon = "vgui/gphone/app_image.png"
    -- (optional) Gamemode in which this app can be run, only use if the app has gamemode-specific functions or variables
    APP.Gamemode = "DarkRP"
    -- (optional) Usergroups which can use this app, all others will be directed to a denial screen. 
    APP.AllowedUsergroups = {}

    -- Called when your App opens
    function APP.Run( objects, screen )	
	-- 'screen' is gPhone.phoneScreen, it’s easier to write this way
	
	-- 'objects' is the table in which all app-related screen elements are stored
	-- Create your parent panels in the table.
	--[[ ex:
		objects.Panel = vgui.Create("DPanel")
		
		local button = vgui.Create("DButton", objects.Panel)
	]]
    end

    -- Called when the phone screen's Think function is called
    function APP.Think( screen )
	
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