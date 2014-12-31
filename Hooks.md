
## Clientside
--// Called when an application tries to run on the phone and passes the Gamemode check
    hook.Add( "gPhone_ShouldAppRun", "Example_Hook", function( name, data )
    -- name is the key in gPhone.AppBase to access data, its also the lower-case App print name
    -- data is the app table with all the functions and variables inside
        if name == “finances” then 
        return false -- Return false to send the client to the home screen
        end
    end)
