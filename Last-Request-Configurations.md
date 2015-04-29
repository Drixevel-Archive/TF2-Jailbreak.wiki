	"X" -- ID Key - Try to keep this in order.
	{
		"Name"				"HHH Kill Round" -- Name of the Last Request.
		"Description"		"Turns all players into Horseless Headless Horseman next round." -- Description of the Last Request.
		"Handler"			"LR_HHHKillRound" -- Handler (Future Native Support).
		"Queue_Announce"	"%M has chosen Horseless Headless Horsemann Kill Round next round." -- Messages given to all clients when this Last Request has been chosen.
		"Activated"			"Horseless Headless Horsemann Kill round has been activated." -- Messages given to all clients when the Last Request has been activated/executed.
		"Execute_Cmd"		"sm_behhh @all" -- Server Command to execute when Last Request is executed. (0.5 Delay)
		"Ending_Cmd"		"" -- Server Command to execute when Last Request has ended. (0.5 Delay)
		"WeaponsConfig"		"default" -- Configuration file to use for weapon restrictions on Last Request start.
		
		"Parameters" -- Parameters section - Some of these options are optional, some are required.
		{
			"Disabled"			"0" -- Is Last Request Disabled? (1 = On, 0 = Off)
			"IsSuicide"			"0" -- Does client Suicide when Chosen? (1 = Yes, 0 = No)
			"IsFreedayType"		"0" -- (0 = N/A, 1 = Yourself, 2 = Other Clients, 3 = All)
			"ActiveRound"		"0" -- Active LR as soon as it's chosen or next round? (0 = Next Round, 1 = Current Round)
			"OpenCells"			"1" -- Open Cells when Chosen. (If they're closed)
			"VoidFreekills"		"1" -- Void all Freekill Detections. (1 = Void, 0 = Normal)
			"IsVIPOnly"			"0" -- Can only clients with VIP flags choose this Last Request? (1 = Yes, 0 = All)
			"TimerStatus"		"1" -- Enable timer during start/execute? (1 = Yes, 0 = No)
			"LockWarden"		"1" -- Lock Warden during Last Request round? (1 = Yes, 0 = No)
			"EnableCriticals"	"1" -- Criticals enabled for teams based on ConVars? (1 = Yes, 0 = No)
			"KillWeapons" -- Section to manage weapons during Last Request round.
			{
				"Red"			"0" -- Strip Red Weapons to Melee.
				"Blue"			"0" -- Strip Blue Weapons to Melee.
				"Warden"		"0" -- Strip Warden Weapons to Melee.
				"Melee"			"0" -- Strip All to no weapons.
			}
			"FriendlyFire" -- Section to enable Friendly Fire during Last Request round.
			{
				"Status"		"1" -- Enable Friendly Fire enable timer? (1 = Yes, 0 = No)
				"Timer"			"10.0" -- Seconds after Last Request is executed to enable Friendly Fire? (1.0 = Minimum)
			}
			"UsesPerMap"	"3" -- The amount of users per-map for all players.
		}
	}