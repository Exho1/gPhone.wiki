The gPhone uses hooks to expose phone events to scripts outside of the phone itself, you can use these to deny requests or just keep track of what happens within the phone.

## Clientside

**gPhone_ShouldAppRun**

Called when an application tries to run on the phone and passes the Gamemode check

    hook.Add( "gPhone_shouldAppRun", "Example_Hook", function( name, data )
        if name == “finances” then 
            return false -- Return false to send the client to the home screen
        end
    end)

**gPhone_languageChanged**

Called when the client's language is changed

    hook.Add( "gPhone_languageChanged", "Example_Hook", function( oldLang, newLang )
        if oldLang == "english" then
            print("Hey there foreigner!")
        end
    end)


## Serverside

**gPhone_ShouldAllowTransaction**

Called when the server is about to wire money through the Finances app

    hook.Add("gPhone_shouldAllowTransaction", "Example_Hook", function( sender, receiver, amount )
        if not sender:IsAdmin() or not sender:IsSuperAdmin() then
            return false, “Only Admins and Super Admins can transfer money”
        end

        if amount > 1000 then
            return false, “Too much money to send!”
        end
    end)

**gPhone_Built**

Called when the phone has finished initializing and is on the player's screen

    hook.Add( "gPhone_built", "Example_Hook", function( ply )
        print( ply:Nick().." has opened their phone!" ) 
    end)

**gPhone_ReceivedClientData**

Called when a table has been sent to the server using the "gPhone_DataTransfer" net message

    hook.Add( "gPhone_ReceivedClientData", "Example_Hook", function( ply, header, tbl )
        if header == GPHONE_MONEY_TRANSFER then
            print(ply:Nick().." has transferred money!")
            PrintTable(tbl)
    end)