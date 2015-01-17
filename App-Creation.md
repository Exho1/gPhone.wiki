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