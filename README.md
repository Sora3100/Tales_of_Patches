# Tales of Patches
 
 ## Rebirth (PS2)
Available for SLPS25450.
 
Features:
 - Increased field run speed
 - Hitstop disabled in solo
 - Hitstop enabled in multiplayer

 ## Graces f (PS3)
Available for:
 - BLUS30903
 - NPUB31133
 - BLES01617
 - NPEB01288
 - BLJS10093

Features:
 - Save Anywhere
 - Have all difficulties
 - No Encounters
 
 ## Xillia 1 (PS3)
 Available for:
 - BLUS31006
 - NPUB31136
 - BLES01815
 - NPEB01310
 - BLJS10120
 
Features:
 - No party lock
 - Disable party checks
 - Disable party changes
 - Disable hitstop
 - Have all difficulties
 - Disable OVL requirement for Mystic Artes
 
 ## Xillia 2 (PS3)
 Available for:
 - BLUS31397
 - NPUB31443
 - BLES01962
 - NPEB01858
 - BLJS10188
 
Features:
 - No linking requirement in EX Dungeon
 - Disable party checks
 - Disable hitstop
 - Ludger's Voice always changable
 - Have all difficulties
 - World Map always filled
 - Disable OVL requirement for Mystic Artes
 - Return Xillia 1 character switch in fights
 
 ## Symphonia - Dawn of the New World (PS3)
 Available for:
 - NPUB31194
 - BLUS31172
 
Features:
 - Unlock Lloyd & Co. for leveling
 
 ## Vesperia (PS3)
Available for BLJS10053.

Features:
 - Save Anywhere
 
 ## VS (PSP)
Available for ULJS00209.

Features:
 - Freeze battle timer

 ## Narikiri Dungeon X (PSP)
Available for ULJS00293.

Features:
 - Walk through walls
 - Debug menu
 - An unfinished 60 fps mod (this is obsolete now, use the one [here](https://github.com/guidocella/tales-patches) instead)
 
 ## Innocence R
Available for PCSG00009.

Features:
 - Difficulty value modifiers
 - Guard counter volume modifier (intended for co-op, but can be used without, co-op also does not require using this)
 - Multiplayer patch (up to 4 players)
   - Player 2-4 can open the field menu and control it
   - Each player gets to control a character in battle, with every mechanic fully functional
   - Player 2-4 can also open and control the battle menu, while locking out other players
   - Player 1 can press Triangle + START while another player opened the battle menu to take back control
   - The arte menu now has the ability to change control mode
   - Character cycling in battle takes into consideration whether a character is auto or not
   - Camera takes focus of every non auto character (and stops focusing if they are dead)
   - Audio is now played from every non auto character
   - Each player gets their own target indicator
   - Stage edge is displayed for every non auto character
   - A character's HUD elements will now go semi-transparent if a player would be occluded behind them
   
 
 ### Installation guide for the VitaCheat database files:
    Edit the file according to your needs. The file shows which lines and what to edit.

  **Vita and Vita TV**:
    
	  Install and setup VitaCheat (https://github.com/r0ah/vitacheat/wiki/Quick-Start)
      Place the files into ux0:vitacheat/db/
      Enable it on the overlay (or edit _V0 to _V1)
  
  **Vita3K**:
    
	  Place the files into Vita3K/cheats/
      Enable it in Manage -> Cheats (or edit _V0 to _V1)

 ### Installation guide for the multiplayer patch:
  **Vita, Vita TV and Vita3K**:
  
    Place the files into ux0:tai/
  
  **Vita**:
  
    Install and setup MiniVitaTV (https://github.com/TheOfficialFloW/MiniVitaTV) and pair your controllers.
	
  **Vita3K**:
  
    Enable PS TV mode.
  
  **Vita and Vita TV**:
  
    Edit the config.txt in ux0:tai/ with the following: (create it if it doesn't exist)
    ux0:tai/toir_hr_ctrl.skrpx goes below *KERNEL
	
	*This is required because otherwise controller 2 won't work.
  
  **Vita, Vita TV and Vita3K**:
  
    Edit the config.txt in ux0:tai/ with the following: (create it if it doesn't exist)
    ux0:tai/toir_hr_coop.suprx goes below *PCSG00009. (if it's not in the config, add it)
	
  **Vita, Vita TV**:
    
	Reboot the system.
	
Once in-game, player 2-4 can either change their control mode from the field arte menu, or in battle with select.
  
 #### Troubleshooting:
   If all controllers control slot 1, MiniVitaTV hasn't been setup properly or PS TV mode hasn't been enabled.
   
   If the button hint doesn't appear in the arte menu, the patch isn't loaded. Check if you put the patch in the correct place, and if you setup your config.txt properly.

Thanks to Kevan for testing the multiplayer patch on a real PS Vita.

 ## Hearts R
Available for PCSG00125 (JP), PCSE00429 (US) and PCSB00550 (EU).

Features:
 - Difficulty value modifiers
 - Guard counter volume modifier (intended for co-op, but can be used without, co-op also does not require using this)
 - Multiplayer patch (up to 4 players)
   - Player 2-4 can open the field menu and control it
   - Each player gets to control a character in battle, with every mechanic fully functional
   - Player 2-4 can also open and control the battle menu, while locking out other players
   - Player 1 can press Triangle + START while another player opened the battle menu to take back control
   - The arte menu now has the ability to change control mode
   - Character cycling in battle takes into consideration whether a character is auto or not
   - Camera takes focus of every non auto character (and stops focusing if they are dead)
   - Audio is now played from every non auto character
   - Each player gets their own target indicator
   - Stage edge is displayed for every non auto character
   - When more than 1 player is active, Chase Link stops and camera changes are disabled to make it a smoother experience
   - Cross Chase Charge is now bound to a button combo, Chase Link is still required to execute
   - A character's HUD elements will now go semi-transparent if a player would be occluded behind them
 
 ### Installation guide for the VitaCheat database files:
    Edit the file according to your needs. The file shows which lines and what to edit.

  **Vita and Vita TV**:
    
	  Install and setup VitaCheat (https://github.com/r0ah/vitacheat/wiki/Quick-Start)
      Place the files into ux0:vitacheat/db/
      Enable it on the overlay (or edit _V0 to _V1)
  
  **Vita3K**:
    
	  Place the files into Vita3K/cheats/
      Enable it in Manage -> Cheats (or edit _V0 to _V1)
	  
 ### Installation guide for the multiplayer patch:
  **Vita, Vita TV and Vita3K**:
  
    Place the files into ux0:tai/
  
  **Vita**:
  
    Install and setup MiniVitaTV (https://github.com/TheOfficialFloW/MiniVitaTV) and pair your controllers.
	
  **Vita3K**:
  
    Enable PS TV mode.
  
  **Vita and Vita TV**:
  
    Edit the config.txt in ux0:tai/ with the following: (create it if it doesn't exist)
    ux0:tai/toir_hr_ctrl.skrpx goes below *KERNEL
	
	*This is required because otherwise controller 2 won't work.
  
  **Vita, Vita TV and Vita3K**:
  
    Edit the config.txt in ux0:tai/ with the following: (create it if it doesn't exist)
    ux0:tai/toir_hr_coop.suprx goes below your game region's code *PCSG00125 (JP), *PCSE00429 (US), *PCSB00550 (EU). (if it's not in the config, add it)
	
  **Vita, Vita TV**:
    
	Reboot the system.
	
Once in-game, player 2-4 can either change their control mode from the field arte menu, or in battle with select.
  
 #### Troubleshooting:
   If all controllers control slot 1, MiniVitaTV hasn't been setup properly or PS TV mode hasn't been enabled.
   
   If the button hint doesn't appear in the arte menu, the patch isn't loaded. Check if you put the patch in the correct place, and if you setup your config.txt properly.

Thanks to Kevan for testing the multiplayer patch on a real PS Vita.
