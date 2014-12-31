
## Clientside

****gPhone_ShouldAppRun****
Called when an application tries to run on the phone and passes the Gamemode check

    hook.Add( "gPhone_ShouldAppRun", "Example_Hook", function( name, data )
        if name == “finances” then 
            return false -- Return false to send the client to the home screen
        end
    end)
