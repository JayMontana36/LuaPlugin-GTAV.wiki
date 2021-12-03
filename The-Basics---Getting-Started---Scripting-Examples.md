# Function - loop
The `loop()` function is what's run on every game frame; be careful of what you put here as you can potentially freeze or crash your game, but such is life - trial and error, live and learn. You can actually be(come) quite creative here, skipping a few frames if you don't want or need your code to be run on every frame, by utilizing a counting/number variable and an if statement for example.

### Example #1 (Very Basic And Barebones):
```Lua
--[[ (Optionally) Localize the print function for faster access ]]
local print = print
return {
    loop = function()
               print("Hello World!")
           end
}
```

### Example #2 (Basic/Wait):
```Lua
--[[ (Optionally) Localize the print function for faster access aka lower latency and etc. ]]
local print = print

--[[ Create an integer number variable to store the time in for when your script should run next ]]
local TimeToWaitUntil = 0 -- Default to 0 on script startup

return {
    --[[ Info - a table variable containing various common information from within the game ]]
    loop = function(Info)
               --[[ If it is time for the script to run again then ]]
               if Info.Time >= TimeToWaitUntil then
                   --[[ Do Stuff ]]
                   print("Hello World! 5 seconds or 5000 milliseconds have passed!")
                   --[[ Update the integer number variable with the current time and the amount of time to wait for next run ]]
                   TimeToWaitUntil = Info.Time + 5000
               end
           end
}
```

## The "Info" variable (1st argument sent to loop functions) and game native function call examples:
### Structure/Layout:
```
{
    Time	--[[ integer number ]]
    Player	{
		    Id		--[[ Id/Handle ]]
		    Ped		--[[ Ped/Entity Id/Handle ]]
		    Coords	--[[ Vector3 ]]
		    Vehicle	{
				    IsIn	--[[ boolean - Is Player In The Vehicle ]]
				    IsOp	--[[ boolean - Is Player Operating The Vehicle ]]
				    Id		--[[ Vehicle/Entity Id/Handle ]]
				    NetId	--[[ integer Network Id/Handle ]]
				    Model	--[[ hash ]]
				    Name	--[[ string ]]
				    Type	{
						    Bicycle		--[[ boolean ]]
						    Bike		--[[ boolean ]]
						    Boat		--[[ boolean ]]
						    Car			--[[ boolean ]]
						    Heli		--[[ boolean ]]
						    Jetski		--[[ void - nothing ]]
						    Plane		--[[ boolean ]]
						    Quadbike		--[[ boolean ]]
						    Train		--[[ boolean ]]
						    AmphibiousCar	--[[ void - nothing ]]
						    AmphibiousQuadbike	--[[ void - nothing ]]
						}
				}
		}
}
```
### Usage Examples:
```Lua
return {
    loop = function(Info)
               --[[ Get the player's ped entity ID ]]
               local PlayerPed = Info.Player.Ped

               --[[ FiveM style game native function call ]]
               SetEntityInvincible(PlayerPed, false)

               --[[ Older/Legacy style game native function call ]]
               ENTITY.SET_ENTITY_INVINCIBLE(PlayerPed, false)

               --[[ Check if the player is in a vehicle and if the player is the operator of a vehicle ]]
               if Info.Player.Vehicle.IsIn and Info.Player.Vehicle.IsOp then

                   --[[ Get the player's vehicle entity ID ]]
                   local PlayerVeh = Info.Player.Vehicle.Id

                   --[[ FiveM style game native function call ]]
                   SetVehicleNumberPlateText(PlayerVeh, "0  HI  0")

                   --[[ Older/Legacy style game native function call ]]
                   VEHICLE.SET_VEHICLE_NUMBER_PLATE_TEXT(PlayerVeh, "0  HI  0")
               end
           end
```