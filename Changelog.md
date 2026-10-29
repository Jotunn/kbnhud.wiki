## This is the changelog for the HUD, going back to v1. All versions on GitHub now link to their release or commit, and all Edition names have been added as of 1/23/23, when I recovered the full archives of every HUD version. All known release dates are also listed.

## Current release is at the top; KBNHud has had 120 releases to date.

### [KBNHud v519 - Down On The Riverbed Edition](https://github.com/Jotunn/kbnhud/releases/tag/v519) (October 29, 2026)

* Added new Main Menu background, as well as matching loading screen background a photo taken by myself on 35mm slide film, chosen from 10 options by the HUDS.tf discord community. Come the next Smisssmas update, a more winter-y themed photo will go up in its place.

* Added background to the main menu rank panel, as the new main menu background image is bright and makes the white text impossible to read without this rank background.

* UNDOCUMENTED IN CHANGELOG FILE: Added missing team swap buttons to the war paint preview window

**Special Thanks to:** The HUDS.tf community discord for the background voting.

[Full changelog in commit](https://github.com/Jotunn/kbnhud/commit/daeda0c20310a54646253f7dfdc9536ae7acdfb6)

### [KBNHud v518 - Long As I Can See The Light Edition](https://github.com/Jotunn/kbnhud/releases/tag/v518) (March 20, 2026)

* Added new Main Menu background, as well as matching loading screen background a photo taken by myself on 35mm slide film, chosen from 10 options by the HUDS.tf discord community. Come the next Smisssmas update, a more winter-y themed photo will go up in its place.

* Added background to the main menu rank panel, as the new main menu background image is bright and makes the white text impossible to read without this rank background.

* UNDOCUMENTED IN CHANGELOG FILE: Added missing team swap buttons to the war paint preview window

**Special Thanks to:** The HUDS.tf community discord for the background voting.

[Full changelog in commit](https://github.com/Jotunn/kbnhud/commit/daeda0c20310a54646253f7dfdc9536ae7acdfb6)

### [KBNHud v517 - Stoyat Devchonki Edition](https://github.com/Jotunn/kbnhud/releases/tag/v517) (March 9, 2025)

* Fixed fonts being completely broken since the SDK update, my bad for not getting off my ass on this. Please report any missed spots.

[Full changelog in commit](https://github.com/Jotunn/kbnhud/commit/d2c81fbc72f29f0006f8d0ddc43d0bc31d6eb199)

### [KBNHud v516 - Miami Disco Edition](https://github.com/Jotunn/kbnhud/releases/tag/v516) (October 27, 2024)

* Fixed font scaling post Scream Fortress 2024

* Removed 1112e's class portraits from the overrides folder as it was never fixed for the current preloading methods and I personally doubt anyone using this HUD still uses them. They will be available via previous HUD versions.

**NOTE:** To fix font scaling in chat, server browser, console, etc, you must run the console command `vgui_ui_scale_factor`. Default is 1, which on displays 1080p or less will be normal. On displays over that, ie 1440p, those will be scaled up massively. To have these be normal as before, run the command with 0.5. I will be adding this to the Woolen's configs but commented out by default.

### [KBNHud v515 - Optimist Edition](https://github.com/Jotunn/kbnhud/releases/tag/v515) (February 25, 2024)

* Split the DemoUI button on the main menu to make one for DemoUI 2, allowing for better preference with users

* Fixed MMPH and Gas Passer overlap

* Fixed Competitive round counters being covered by KOTH timers, also generally neatened up their placement and alignments, as well as shrinking them to a much more reasonable size to fit neatly into the margins of both KOTH and CP modes

* Fixed with prior GitHub merge: fixed war paint mouseover panel in inventory to not cut names off, thanks to  impale1

### [KBNHud v514 - Supercell Edition](https://github.com/Jotunn/kbnhud/releases/tag/v514) (November 12, 2023)

* Updated VSH HUD to use a custom health bar for Saxton Hale

**NOTE:** Hypnotize and m0rehud for the base VSH HUD file, techno on the HUDS.TF Discord for pointing me to resources, and to [Squid Eevee](https://gamebanana.com/mods/460590) on Gamebanana for sorting out the file locations to make this work, see [their mod here.](https://gamebanana.com/mods/460590)

### [KBNHud v513 - Shaktar Donetsk Edition](https://github.com/Jotunn/kbnhud/releases/tag/v513) (July 18, 2023)

* Moved KOTH timers to an acceptable location to work in regular KOTH but also in the new cp_sulfur map with its three capture points and KOTH style D point

**NOTE:** No custom cp_sulfur D objective icon yet, as I have yet to locate the material sprite for it. Will update when I do.

### [KBNHud v512 - Common Disaster Edition](https://github.com/Jotunn/kbnhud/releases/tag/v512) (April 10, 2023)

* Removed the bulk of the loading screen customization due to a recurring error of displaying that users had encountered VAC errors.

### [KBNHud v511 - Empire Ants Edition](https://github.com/Jotunn/kbnhud/releases/tag/v511) (February 6, 2023)

* Added main menu quickstart button for a local server running tf_newbots next to the existing one for tr_walkway as well as a unique icon for the button.

* Added the new form of the huds.tf link button, the Mastercomfig HUD DB link button. The teal one.

* Changed tr_walkway main menu icon.

* Overhauled loading screen dialog.

* Removed unused closed caption variants.

* Removed unused font files.

**Special Thanks to:** [Peach](https://github.com/PapaPeach) and [Xhud](https://github.com/PapaPeach/xhud) for the base of the overhauled loading dialog.

### [KBNHud v510 - Oulhin Edition](https://github.com/Jotunn/kbnhud/releases/tag/v510) (January 30, 2023)

* Added stub 'huditemeffectmeter_action.res' to fix console errors.

* Added band-aid fix for MvM HUD elements getting messed up by having minmode (competitive scoreboard) enabled in the form of large red text telling the user to click the relevant main menu button to fix.

* Fixed console errors related to 'huditemeffectmeter.res' and 'huditemeffectmeter_killstreak.res'.

* Removed a great many unused minmode flags, as minmode is only used for switching scoreboards in KBNHud.

### [KBNHud v509 - The River Edition](https://github.com/Jotunn/kbnhud/releases/tag/v509) (January 29, 2023)

* Added two lines to chat_english.

* Cleaned up chat_english.

* Changed to new Menu Background to match updated banners.

* Darkened Main Menu buttons to work better with the higher contrast background.

* Removed all references and links to huds.tf due to the site sadly having to shut down.

* Removed the file from v5 stating that HUD crosshairs have moved to the ^customizations folder from the scripts folder, as this should no longer be necessary after two years going by.

**Special Thanks to:** Alena Aenami for the new menu BG. Piece name is 'Stardust' and can be found on her ArtStation page, will be linked in the readme and wiki

### [KBNHud v508 - Riders on the Storm Edition](https://github.com/Jotunn/kbnhud/releases/tag/v508) (January 22, 2023)

* Added smaller size (7px) of the Maven Pro Medium font to facilitate the second fix below.

* Fixed an error I made last April with v504 that caused the button to join a party's match to do nothing.

* Fixed font sizes on the queue popup box.

* Removed several unnecessary files.

### [KBNHud v507 - Cross-Eyed Mary Edition - 11th Anniverssary](https://github.com/Jotunn/kbnhud/releases/tag/v507) (December 13, 2022)

* Moved MvM currency counter to hudlayout to fix after the Decmber 6 game patch. 

Apologies about the delay for this fix.

KBNHud is now 11 years old as of two days ago.

### [KBNHud v506 - Hollis Brown Edition](https://github.com/Jotunn/kbnhud/releases/tag/v506) (August 12, 2022)

* Updated to comply with the August 11, 2022 TF2 update

### [KBNHud v505 - Reef Edition](https://github.com/Jotunn/kbnhud/releases/tag/v505) (July 9, 2022)

-Updated to comply with the June 21 TF2 update

### [KBNHud v504 - Selig Edition](https://github.com/Jotunn/kbnhud/releases/tag/v504) (April 28, 2022)

* Fixed inconsistencies with the Mann Co. Store tabs

* Ironed out items clipping on the main menu, namely the Queue popup and other popups relating to party matches

Thanks to lozangle for helping fix two of the mentioned menu popups 

### [KBNHud v503 - Langsam-Ruhevoll-Empfunden Edition - 10th Anniverssary](https://github.com/Jotunn/kbnhud/releases/tag/v503) (December 11, 2021)

**ADDITIONS**

* Added more unique icons to the main menu, as too many had a similar look of three horizontal lines.

* Added link buttons on the main menu that open the following in your default browser: KBNHud's GitHub repo, KBNHud's HUDS.TF site, and my own Discord server.

* Added color customization for the dropshadows of the ammo counters

* Added voice chat toggle to the main menu (this is a little iffy. It shuts off voice just fine but re-enabling it is a bit wonky)

* Added transparent viewmodels customization at long last. Will work if you have the proper mods installed to enable it.

* Added a button to the main menu that automatically launches a local server running tr_walkway_rc2 if the user has the map installed/downloaded

* Added more abbreviations to chat_english.txt

**CHANGES**

* Added two commented lines to the hitmarkers animations file (/custom/kbnhud/scripts/animations/hitmarkers.txt), which when uncommented, cause the HUD crosshairs to blink as hitmarkers in place of separate ones. (For Malik794)

* Updated class selection to display class limits as a fractional; eg. before it would say 2(3), now it will say 2/3. X meant either full or that that class was not allowed; full will say 3/3, and if the class is banned, it will say 'Banned'. (Thanks Uncletopia)

* Changed queue popup to have expanded exit/manage button at the bottom of the popup, this is to prevent interference with the KBNHud button.

* Overhauled the customizations (again) in order to make the HUD compatible with the TF2 HUD Editor, the spiritual successor to the failed multi-installer from over half a decade ago. This requires a simplified customizations folder. To combat any confusion, I finally made a complete Wiki on the GitHub repo page, and an .html file in ^customizations links to this index with screenshots and instructions for those not using the Editor. (#IF CONFUSED, CLICK THIS#.html)

* As part of the above, I changed the 4x3 fixes to an uncommentable. In the ^customizations/#resolutions folder, 16x9 is uncommented, and _4x3 is commented. By changing them to _16x9 and 4x3, the menus will be changed to fit on non-widescreen aspect ratios.

* Disabled the team colored bar under player health by default instead of it being enabled by default. The customization that hid it before now activates it: player_health_teamcolor_hudplayerhealth.res

* Made the damage indicators that show where you were hit from less obtrusive (Thanks Horse)

* Changed the default HUD crosshair color to bright green (0 255 0 255)

* Changed default damage numbers/metal spent color to fuschia (255 0 255 255)

* Changed low health and low ammo blink #2 colors to be more different from the initial #1 blink colors, this makes being at low health or low on ammo much more obvious and eye-catching

* Changed destroy menu to no longer use icons, merely say "Destroy (building)" in red text, this allowed me to bring the vertical height of the destroy menu down to match the footprint of the build menu, because I'm obsessive like that.

* Changed build menu to use the same metal color as the main indicator when able to build a building. It still displays red when you're short on metal.

* Updated Player Destruction elements to fit the general styling of objective displays

* Reverted back to older, non-centered TargetID due to numerous unfixable issues with centered TargetID. This also allows health to be displayed in disguise status, and for floating health to function. Rejoice, MvM players. Added a dropshadow to the text displaying the name of who/what you are looking at to improve general visibility versus the version found in v5.

* Changed Fighter Pilot Crosshairs to a single, universal file that works no matter what aspect ratio and resolution you are using. (about damn time) This was done to simplify and un-cramp the KBNHud page in the HUD Editor. It also allows for simplifying the associated Wiki page for the HUD and greater ease of use for less experienced users.

**FIXES**

* Fixed remaining issues with the symbol fonts used for the menus in Linux. Also renamed the symbol font file to match kbn as it is "custom" enough for me to be good with calling it my own.

* Fixed inconsistencies with kerning of the HUD crosshairs in Linux. I feel this is prudent given the coming advent of the Steam Deck. Some were working out of the box, but very few. Most were very much out of alignment as compared to when the HUD is run in Windows, and impossible to align with xpos and ypos. Pushed these changes to the core version of Hypnotize's crosshairs pack on GitHub for all to use.

* Fixed inconsistencies with Demoman charge meters

* Fixed main menu background being blurry at low settings

* Fixed MvM Upgrades summary not showing for selected item

* Fixed the popup for healing and damage not moving with KNEdit mode

* Fixed several halloween things

* Fixed Hitmarkers not actually being disabled (Hotfix 1)

**SPECIAL THANKS**

A big thanks to everyone else not mentioned here who lent a hand or maybe some code over these 10 long years, whether you're still around in this or not. It's been an honor and a pleasure, and I wish all of you the best on your continuing paths; while I walk mine. Let's see if TF2 lives for another 10 years.

### [KBNHud v502A1 - Harvest Home Edition](https://github.com/Jotunn/kbnhud/releases/tag/v502A1) (October 25, 2021)

* Fixed map pd_farmageddon not using custom player destruction HUD, thanks CriticalFlaw.

### [KBNHud v502 - Harvest Home Edition](https://github.com/Jotunn/kbnhud/commit/f65782d76363ea968d4cb93e91b5000768b2ff6b) (February 18, 2021)

* Changed TargetID to use a centered placement system a la MagnumHUD at the request of several users

* Moved disguise status to sit just next to the player model/icon

* Removed disguise health indicator

* Fixed issues with custom color settings

### [KBNHud v501 - Arlington Edition](https://github.com/Jotunn/kbnhud/commit/4498fedcd06e22e0a16eaa21749640aa2d40867b) (December 29, 2020)

* Added the "Call Vote" button back to the main menu after I removed it during the final rework of the menu, and subsquently forgot to add it back before releasing v5. Sorry about that!

### [KBNHud v5 - Drums of Heaven Edition - 9th Anniverssary](https://github.com/Jotunn/kbnhud/commit/aa1d8c42ca071fd0a991081af16a9c93a12c2df9) (December 11, 2020)

**ADDITIONS**

* Added a "knedit" mode, with health and ammo displays (and their hangers-on) moved to be more widely spaced out on the horizonal axis; this mimics the KN Edit HUD often used by 6s players. - b1_rc7

* Added a fully functional set of replacement files to fix the loadout menus for 4:3 aspect ratios - b1_rc7

* Added a streaming mode similar to FlawHUD, budhud, flarepunch, and sunsetHUD - b1_rc4

* Added a whole new menu UI, main menu, backpack, loadout, store, and everything in between. - b1_rc1, finished v5_final

* Added color customization back to the new crosshair and hitmarker system - v5_final

* Added custom CP icons - b1_rc1

* Added custom chat_english.txt file that makes several game messages more concise - b1_rc10

* Added custom player panels for the match status panel - b1_rc3

* Added custom targetID health value color customization line - b2_r1

* Added customization that disables the black background on the targetID - b1_rc7

* Added customized SourceScheme file, now the menu windows will match the overall theme - b1_rc6

* Added dropshadows to team names in all scoreboards - b1_rc11

* Added health value shadow color customization - b2_r1

* Added new mini Ubercharge bar customization - b1_rc4

* Added new, super minimal Payload and Payload Race progress bars - b1_rc6

* Added opaque killfeed background customization - b1_rc4

* Added override that moves the killstreak counter to the popular spot of over the killfeed, works with or without the kn edit mode. - b1_rc11

**CHANGES**

* Adjusted Spy disguise status for better visibility of information as well as not overlapping with gravelpit C point icons - b1_rc6

* Adjusted TargetID elements for easier readability and better use of screen space - b1_rc6

* Changed CP icons to a flat color, in line with the new pastel shades - b1_rc9

* Changed CTF HUD to be more minimal, with new flag icons and more - b1_rc1

* Changed MvM sapper meter from the broesel meter style to the kn style (finally) - b1_rc9

* Changed Special Delivery HUD to be in line with the new CTF HUD - b1_rc1

* Changed most/all team colored panels to use new pastel shades of blue and red - b1_rc9

* Cleaned up MvM elements as a whole - b1_rc6, b2_r2, v5_final

* Cleaned up look of player health elements - b1_rc7
	
        └──Changed max health customization to read vertically and moved it to sit just right of the main health value
	
        └──Moved status effect icons, resistance icons, and mannpower powerup icons to sit below the health value
	
        └──Switched default states of the health meters across the board to not having crosses, just text. 
           Player health cross can be re-enabled with a customization file.

* Compressed and simplified the player destruction and robot destruction objective meters to no more than 40px tall to fit new height restrictions due to the timers being on the bottom. - b1_rc9

* Increased size of canel labels in the engy build/destroy menus - b3_rc2

* Made the code of several files make more sense - all, finished v5_final

* Moved all timers to the bottom of the screen above the objective meters, shrank them to not interfere with scoped view as sniper - b1_rc3
	
        └──Increased size of timer per request of a user - b1_rc5
	
        └──KOTH timers now look more like evehud in design, which KBN had
	   years ago - b1_rc5
	
        └──Round counter lights are above the KOTH timers and the CP icons - b1_rc5
	
        └──Shifted C objective of Gravelpit and Degroot Keep to above the timer, janky but works. 
           Plus, only three maps use this setup. - b1_rc5

* Moved comp/casual player panels to the bottom of the screen - b1_rc3
	
        └──Added override that puts them back at the top of the screen - b1_rc3
	
        └──Changed health bars for friendly team to be the full height of the panel - v5_final

* Moved HUD crosshairs to use Hypnotize's updated crosshair font, which has the best of the crosshair packs KBN was already using. - b3

* Moved vaccinator resistance icons next to the crosshair for Medic - b1_rc4

* Overhauled Disguise menu to a far more minimal style - b1_rc10

* Overhauled Engy build, destroy, and eureka effect menus into the hyperminimal style. Pip boy stuff is still there though. - b1_rc10

* Overhauled many customization systems: -b1_rc6, finished v5_final
	
        └──All customization options are now in the ^customizations directory, including the ones below
	
        └──Color customizations are now in the "Colors" directory
	
        └──Crosshairs are simplified and now, guide images are in the directory with the crosshairs 
           file to help you choose the one you want, all in the eponymous directory
	
        └──Hitmarkers now use a material file, which should save on some framerate for the game. 
           Borrowed from Hypnotize; the file to edit these as well as a guide is in the eponymous directory
	
        └──The old hitmarker/aim guide is now off by default, and can be enabled with the file in the "Aim Guide" directory, 
           though this can also be accomplished with the included KonrWings crosshairs
	
        └──Unified the directory naming scheme. # directories are actively read by the game, 
           _ directories are for bulk overrides, those being knedit mode and streamer mode. 
           Updated the basefiles directory to be unique against those two other types.
	
        └──Updated directory names to better describe what the contained overrides actually do - b1_rc11

* Overhauled taunt menu alongside the build, destroy, and disguise menus. - b1_rc10

* Reduced opacity of engy and spy building panels and meters - b3_rc2

* Reduced opacity of metal meter and moved it closer to the crosshair, added custom color customization to it - b2_r3

* Reduced size of disguise status team color BG - b2_r3

* Reduced height of both the regular and arena winpanels - v5_final

* Removed the animated doors from the beginning and ending of matches - b1_rc3

* Set all Halloween minigames to consistent style - b1_rc9

* Set closed captions to disabled by default - b3_rc2

* Set TargetID to not have a background - v5_final
	
         └──Added customization for full BG and BG for the health only - v5_final

* Shrank some parts of the building panels, as well as added color customization to them - b2_r3

* Simplified the team selection menu - b1_rc9

* Updated Arena mode player counters for you deathrun nerds - b1_rc4

* Updated chat to use larger font and have a generally more modern look - b1_rc9

* Updated match summary screen to be more consistent - b1_rc2

* Updated readme files for both the GitHub and GB mirrors to be more in line with each other, and with informtation that has changed since they were last edited. - b1_rc5, finished v5_final

**FIXES**

* Fixed added time popup to not overlap with the main timer value - b2_r1

* Fixed custom health base colors in the animations files - b2_r1

* Fixed game crashing when changing classes with the closed captions disabled - b3_rc2

* Fixed issues with symbol and low weight fonts between Linux and Windows; KBN is authored in Linux and as such, I had it configured for Linux's janky font system. I have added flags for the game to use different files between both versions and separate size and weight for certain fonts. - b2_r2 (linux), b2_r3 (OSX)

* Fixed map voting panel on the end of round screen - b1_rc2

* Fixed numerous small tournament/pro league and comp MM issues - b1_rc3

* Fixed overlapping money and canteen elements - b1_rc9

* Fixed overlapping of charge meters for the Loose Cannon and demo shield charges - b1_rc1

* Fixed overtime line overlapping certain round timers. - b2_r2

* Fixed uncountable general font errors caused by me being lazy about adding fonts to clientscheme for previous updates. Also fixed a bunch of font weights and scoreboard fonts. -b1_rc1, b1_rc10

**REMOVALS**

* Removed old, now unused HUD crosshair fonts - b3_rc1

* Removed some unnecessary main menu buttons - b1_rc1

* Removed spy disguise outline animation - b2_r3

**KNOWN BUGS**

* Post-mortem freezeframe not showing data properly on first death after joining game/server, works on second death

### [KBNHud v450 - Further in Time Edition](https://github.com/Jotunn/kbnhud/commit/7edf3747c97e4ddd5ffec2cc0ff7c30bf47ad856) (October 1, 2020)

* Updated main menu with Scream Fortress XII promotions

### [KBNHud v449 - No Future Edition](https://github.com/Jotunn/kbnhud/commit/4ab09a867f22aed9a36ba18fcc64cf3c0dc75961) (September 1, 2020)

* Added customizations for the Uberchage display that move the percentage and vaccinator count below the crosshair a la MrSlin's HUD, and another that hides the charge meter for both types of medigun

* Changed HUD Crosshairs to use cs style placement, which allows for decimal control of location for better accuracy

* Moved MvM currency counters to the opposide end of the main HUD to make room for the fixed status effect icons

* Fixed v448 payload icons not loading properly, updated main menu for the summer crate and key

* Fixed two crosshair fonts having non-matching names in clientscheme

* Fixed display of status effects and buffs, shrunken but still easily visible, now below player health

Thanks to the HUDS.TF Discord for help and advice!

### [KBNHud v448 - No Future Edition](https://github.com/Jotunn/kbnhud/commit/4ab09a867f22aed9a36ba18fcc64cf3c0dc75961) (August 27, 2020)

* Updated payload and payload race progress bars to a more minimal design

* Updated CTF flag compasses to be less obnoxiously large

Thanks to Whisker and budhud for the workaround to the payload cap icons!

### [KBNHud v447 - Rüzgarın Akışı Edition](https://github.com/Jotunn/kbnhud/commit/bfcbcc74b572ae4da608dbb6139bdbba8fb3e9df) (October 12, 2019)

* Updated for Scream Fortress 2019

### [KBNHud v446 - Levee Edition](https://github.com/Jotunn/kbnhud/commit/a799e84910320107750b22873d40d75b907b02aa) (June 22, 2019)

* Added color line for base health color, thanks davidera on discord

* Narrowed the "Resume" button on the top bar in menu to prevent it covering the button for exiting queue on 4:3 displays, thanks to Cok on Discord.

* Reset all files in github repository to force all filenames to use lowercase only to ensure linux compatibility

### [KBNHud v445 - Nànnuflày Edition - 7th Anniverssary](https://github.com/Jotunn/kbnhud/commit/34ced56ecdd40828f87a6821a3a13c96db74c805) (December 19, 2018)

* Updated for Smissmass 2018

* Thanks again for these seven years!

### [KBNHud v444 - Shi Edition](https://github.com/Jotunn/kbnhud/commit/935b7753ba03a62e2ee7f6fd708feea4006471c9) (November 5, 2018)

* Added override to enable the maximum health indicator to the main player health element

* Shifted killstreak counter and damage popup to not overlap max health indicator

* Changed all weapon kill count meters to right side justification to match killstreak counter's left side justification and aligned them with the particular class' ammo counters

* Moved MvM money display to below health indicator

* Moved MvM remaining money display to above and to thr right of the main money display

* Moved the Halloween spells counter to the right of ammo and shrank the overall element

### [KBNHud v443 - Zehn Edition](https://github.com/Jotunn/kbnhud/commit/cfb2975cf8b43aae3f16efd4e47a63ee190561fd) (October 20, 2018)

* Changed to Halloween 2018 promos

### [KBNHud v442 - LX5 Edition](https://github.com/Jotunn/kbnhud/commit/b3d3c8ae6436ae3024e593bdf3cf4b3ea2a450fa) (September 19, 2018)

* Fixed store stamp popup

September quarterly check, nothing new, just a fix for something annoying, thanks CriticalFlaw. Next update will more than likely be next month for the Halloween event.

### [KBNHud v441 - 4x6DJ8 Edition](https://github.com/Jotunn/kbnhud/commit/e186fe70fd9fb8c6f7f6757b7bfae0dbde36b029) (August 3, 2018)

* Changed all but one customization option to use the #base system, so installation of overrides is simpler than it ever has been since the HUD was released.

* HUD crosshairs are now in a similar state as the customizations, though not exactly so. Fighter pilot crosshairs are packed with the other drag and drop customizations, but the KONR wings and other HUD crosshairs are now controlled from the "crosshairs_hudlayout.res" file in the scripts folder.

* Changed main HUD folder to all lowercase lettering for total linux compatibility.

* Changed all files relating to the #base system to use consistent naming scheme

* Fixed consistency errors in readme files

### [KBNHud v440 - Kosciuszko Edition](https://github.com/Jotunn/kbnhud/commit/4a3bc045ff32885c72b8be28763e323130af5455) (July 25, 2018)

* Moved new killstreak counter to sit above health after realizing it clips with ubercharge meter.

* Changed the Revenge Crits/Diamondback crits/Manmelter crits to use the new icons and placed it above the ammo counter

* Increased kill feed font size by 2 to compensate for thinner lettering

* Changed all file names to lowercase so the HUD can function in linux

* Fixed the size and placement of the Demoman shield charge meter to be consistent with the sticky charge meter.

* Fixed placement of "MMPH" meter

* Fixed health gained popup to be above the player health at all resolutions

* Minor updates to comply with small HUD changes made since last KBNHUD version

* Removed an excess font file

**NOTE:** Starting in September of this year, I will be doing checks to see if the HUD needs updating every three months. If it needs updating, I will do so. The exceptions are any major patches and holiday patches, which will warrant an update ASAP.

### [KBNHud v439 - Levels Edition](https://github.com/Jotunn/kbnhud/commit/bbd29e257b9e38e0eda70107cb234114381b1a86) (April 20, 2018)

* Changed killfeed font for better legibility at low resolutions

* Changed killstreak counter to use an icon instead of a text label to make it more compact, moved to below ammo counter

* Changed Bazaar Bargain/Eyelander/Air Strike counter to use an icon instead of a text label to make it more compact, moved to top of ammo counter

* Shifted metal counter to just below the crosshair, given the popularity of this placement

* Shifted sticky counter to just below the crosshair, same reason as for the metal counter

* Moved main TargetID down to allow metal counter and sticky counter some breathing space

* HUD now uses split animation files to simplify future updates, with all custom KBNHud animations being in "HudAnimations_custom.txt," and any new animations VALVe adds will not break the HUD

* Fixed longtime issue of demoman sticky counter showing random text, by way of removing the counter when no stickies are present

* Fixed Sticky launcher/Huntsman charge meter cutting off before full charge

NOTE: A lot of quality of life fixes that I should have made ages ago. The HUD is finally coming up to a "standard of quality" that I feel many users have come to expect from a custom HUD, but that KBNHud never really met before either due to my own laziness or just not paying enough attention.

### [KBNHud v438 - 2000 Boxes Edition](https://github.com/Jotunn/kbnhud/commit/a24e4b9dedc52e60fb76a81a4819d64cd3dd68d5) (April 13, 2018)

* Updated visual style of the playlist panel

* Download size has been massively reduced

* Fixed several issues relating to MvM HUD elements

### [KBNHud v437 - White Pine Edition](https://github.com/Jotunn/kbnhud/commit/ab35a22a9578349000ee86d8c3acfe087a05a035) (April 2, 2018)

* **MAJOR CHANGE:** HUD installation is simpler now, just copy the unzipped folder directly to tf/custom.

* Fixed several leftover issues from the previous version

* Fixed minor positioning issues with KOTH timers in the comp/casual HUD

NOTE: Still work to be done in fixing the HUD for comp mode, would appreciate volunteer testers to help fix this.

### [KBNHud v436 - Morning Light Edition](https://github.com/Jotunn/kbnhud/commit/888db276bf9a09c2677c36abfc679bad51962c5c) (March 31, 2018)

* Added the fighter pilot crosshairs (Thanks RaysHud!)

* Added KonrWings at long last.

* **MAJOR CHANGE:** HUD now uses split scheme files a la rayshud, this is to simplify future updates on my end, readmes will be updated to reflect this.

* Revised font titling for crosshair fonts to reflect who made them

* Made the map time counter less obtrusive in the casual HUD given that
it is now the default for all community servers.

NOTE: Still work to be done in fixing the HUD for comp mode, would appreciate volunteer testers to help fix this.

### [KBNHud v435 - VGA Edition](https://github.com/Jotunn/kbnhud/commit/c3ca746b2dd6bc5b4e1e1aa17949ea20b1c67992) (March 29, 2018)

* Fixed for Easter Update, will actually run the HUD when the game starts.

* Removed file causing broken options to appear in keybinding menu

NOTE: Still work to be done in fixing the HUD for comp mode, would appreciate volunteer testers to help fix this.

### [KBNHud v434 - Girders Edition](https://github.com/Jotunn/kbnhud/commit/879acc2add596755ef3572c6db3bce176d313b20) (March 8, 2018)

* Added back the custom main menu background. To disable, delete KBNHud/materials/console from the installed folders.

* Overhauled the TargetID system to fit the HUD theme better, took notes from the RaysHUD TargetID

* Simplified the necessary commands in autoexec.cfg by moving the commands for Clovervidia's captions to a seperate .cfg in the HUD files, see the readme for what to put in your autoexec.cfg, both in the download and on the GitHub readme.

* Made health indicators have a right justification to match ammo counter (when health is in double or single digits, it will appear closer to center)

* Fixed tournament mode stopwatch, should no longer conflict with in-game comp mode timer and player panels

* Fixed minor alignment issues on the scoreboards

* Removed several unnecessary files from the HUD

NOTE: The removal of excess scripts and config files has reduced the size of the download and install, so yay for that.

NOTE: Still work to be done in fixing the HUD for comp mode, would appreciate volunteer testers to help fix this.

### [KBNHud v433 - Boxes Edition](https://github.com/Jotunn/kbnhud/commit/da5d8081d37045548e82a4a153d4a49e3c9017f7) (February 18, 2018)

* Reset menu image and TF2 logo to default following end of the Jungle Inferno campaign, along with other related elements

* Fixed backgrounds on the stat panels that pop up when choosing an item in loadout screens

* Fixed XP bar not appearing at end of match in comp/casual games, this still needs some work, but at least it appears

**HOTFIX:**

* Disabled HUD crosshair that was enabled for some reason

### [KBNHud v432 - Still not spooky Edition](https://github.com/Jotunn/kbnhud/commit/979f56edb52ecbc32eb3b825699cc695a26affd8) (October 26, 2017)

* Added ConTracker elements for Halloween missions

* Added functional player destruction elements, for real this time

* Added functional RD elements to match, even though nobody plays that, for real this time

* Cleaned up main menu, all elements now use unified styling

* Fixed alignment of both sets of crosshairs

* Fixed numerous issues in the backpack and loadout screens

### [KBNHud v431 - Oh god everything is on fire Edition](https://github.com/Jotunn/kbnhud/commit/a6c5a5ed115fc97b30c64585726541e67b12e05b) (October 22, 2017)

* Added proper, customized meter for the Thermal Thruster

* Fixed lingering ClientScheme issues, which solved font and color issues in the ConTracker

* Fixed some alignment issues in Comp that messed up the round timer panels\

**HOTFIX:**

* Fixed new item panel being unclickable

### [KBNHud v430 - Wide Edition](https://github.com/Jotunn/kbnhud/commit/09fe3f9d728707f0a097f2ab90cdb3169596bec2) (October 21, 2017)

* Added new party dashboard. Invite friends from main menu, party chat is included

* Main menu includes casual level tracker panel

* Main menu now uses the playlist seen in the default HUD menu, as Valve deprecated the old method for the main menu to run commands

* Changed several minor bits that will allow the HUD to work at all resolutions

* Removed simple main menu due to deprecation of how it ran commands

* Main menu is still left-aligned

* Fonts in ConTracker still not working, not sure why, will investigate when not mired in class-related stuff

### [KBNHud v426 - Brot, Eier, und Bier Edition](https://github.com/Jotunn/kbnhud/commit/5031517de2da7b0ca079c70e4304f0d72f84aab8) (April 1, 2017)

* Added full support for PASS Time with customized UI elements.

* Added full support for Mannpower mode.

* Added preliminary support for PD and RD gamemodes, as dead as they are.

* Added all new engineer building panels, with full transparency and reduced size of the sentry panel.

* Updated some colors.

* Shifted player class figure to the left to stop majority of clipping with PASS Time elements.

* Fixed clipping of high ammocount weapons (i.e. Engy pistol) and the killstreak counter.

* Fixed some navigation by arrow key setup on the default main menu for what few steam controller uses may pick this HUD up.

* Fixed notifications button not appearing on the simple list main menu

### [KBNHud v425 - Andere Länder, andere Sitten Edition](https://github.com/Jotunn/kbnhud/commit/013557d7edae415956e66e2b7134657aad447846) (March 20, 2017)

* Updated casual/comp timer panels to not use default TF2 BG, instead it now uses custom one that fits the HUD better.

* Minor fixes and changes to the MvM (does anyone even still play that?) elements

* Considered shrinking objective based elements such as the CP/KOTH indicators, CTF indicators, and Payload indicators and then placing them at the top of the screen, but decided it would use up too much of the upper view and leave the bottom of screen underutilized, creating obstuctions at one part of the screen unnecessarily.

### [KBNHud v424 - Another year Edition](https://github.com/Jotunn/kbnhud/commit/69f4cda9c37118519be66832a4e2afed5f615f3e) (December 24, 2016)

* Updated menu for Smissmas 2016

* Late as hell (almost two weeks :/), but thanks for another amazing year of KBNHud, this is now five years in, and still going. Hell, I made this HUD on my dad's old iMac, which has since died, worked on it on my old PC build, and that too has died and been replaced with my current monster. Jeez man. Never thought a HUD would outlive two computers.

### [KBNHud v423A1 - Honeymoon Edition](https://github.com/Jotunn/kbnhud/commit/73571e751a10f65afe1db61efa9babc2324c59a8) (November 29, 2016)

* Actually fixed FPS drops with the damaged player event

### [KBNHud v423 - Honeymoon Edition](https://github.com/Jotunn/kbnhud/commit/2179ff542e261b7167be3bd17f28fd78f97dbd0a) (November 29, 2016)

* Added newer version of better advanced options menu

* Fixed FPS drops with the damaged player event

* Fixed end of match survey screwing up

* Fixed most other glaring issues

### [KBNHud v422 - Mad Phone Bill Edition](https://github.com/Jotunn/kbnhud/commit/6b92b1059eec82f83f86e1103e2b57c99a0707db) (July 20, 2016)

* Removed fat borders from most default backgrounds to bring a large majority of the HUD elements in line with KBNHud styling

* Almost totally replaced use of default TF2 font with KBNHud font, Maven Pro. TF2 font is now a fairly rare thing to see. (Bigger change than you may think it is.)

* Fixed team names on scoreboard, removed team icon overrides for better competitive mode compatibility and visual simplicity, team names are now given more space on scoreboard.

* Updated visual design and placement of the tournament mode player panels

* Made color of casual/comp player panel health bars more visible

* Cleaned up disjointed versions of the same thing, ie the inspect panel being different in the killcam, the button activated panel, spectator, and tournament spectator

### [KBNHud v421A4 - Lonely Robots Edition](https://github.com/Jotunn/kbnhud/commit/7fbc38c7bfd5ff93cda31c588aaeaf5cbea8c72a) (July 9, 2016)

* Fixed error in hudlayout.res that was causing the HUD to be non functional

* Fixed remaining casual and comp display errors

### [KBNHud v421A3 - Dying of Heat Edition](https://github.com/Jotunn/kbnhud/commit/93423f28e5cfdf43123728e4b8c285866ad31d0b) (July 8, 2016)

* Fixed minor errors due to internal code batch identifiers changing in the last update, causing competitive elements to not display properly

### [KBNHud v421A2 - Farm Edition](https://github.com/Jotunn/kbnhud/commit/6df9219fbe6badf5e960937510f10758fbdd9709) (July 7, 2016)

* Fixed main menu buttons not functioning

* Removed tile main menu due to needing extended fixing

### [KBNHud v421 - Farm Edition](https://github.com/Jotunn/kbnhud/commit/a3fc0fe065e8ae7aa69a088f71e1fa53a3dfbc5c) (July 7, 2016)

* Fixed HUD not loading due to new versioning system, along with some main menu issues

### [KBNHud v420A6 - компот Edition](https://github.com/Jotunn/kbnhud/commit/149dc90c5d0a04275808843c1326e40198647c93) (June 9, 2016)

* Fixed missing demo options in advanced options menu.

* Fixed Ammo counters having pink and cyan shades and made them show up white again after three years of this issue persisting.

### [KBNHud v420A5 - Chicken Fried Rice Edition](https://github.com/Jotunn/kbnhud/commit/8ca0380cd2e8e4193c3a7522e8248e57921295f5) (May 12, 2016)

* Fixed broken winpanel. Unfortunately, the existing winpanel could not be fixed, and so I made a new one, and with it, a matching Arena winpanel.

* Fixed team coloring on KOTH round timers.

* Fixed arena team counters

### [KBNHud v420A4 - Not what you think it is Edition](https://github.com/Jotunn/kbnhud/commit/1ccbb587b166bf46e70c774c84a6a8b97a88373a) (March 25, 2016)

* Added new main menu Streamer button, see people currently streaming TF2 on Twitch.tv to all main menus.

* Changed custom main menu background to one of my hometown, the game is to see who knows what town it is and its historical significance.

* Fixed round timers not appearing in and out of comp mode.

* Fixed missing animation for in game player icons at the top of the screen.

### [KBNHud v420A3 - Not what you think it is Edition](https://github.com/Jotunn/kbnhud/commit/706491a5b4491d898ca88261e301ace0fb1bc2d9) (March 18, 2016)

* Added new player panels for comp mode at the top of the screen, compatibility for stress test 8+9

* Moved chatbox to top left corner to prevent overlapping with tournament spectator panels

### [KBNHud v420A2 - Not what you think it is Edition](https://github.com/Jotunn/kbnhud/commit/2125267ed30d6de957a5e8c92d315ffa57a86572) (March 12, 2016)

* Added [Clovervidia's](https://steamcommunity.com/sharedfiles/filedetails/?id=167785751) captions to the HUD as a default part of the package. To make them work (on any OS), you must add the following to your autoexec.cfg:
				
				closecaption 1
				cc_subtitles 0
				cc_lang "clovervidiar"
				cc_predisplay_time 0

* Fixed Main menu Stress test icons

* Fixed issues in ClientScheme and Hudlayout

* Fixed issue with main HUD font and all other custom fonts not loading properly unless the fonts were installed to your computer.

Special thanks to [Clovervidia](https://steamcommunity.com/sharedfiles/filedetails/?id=167785751) for the captions

### [KBNHud v420A1 - Not what you think it is Edition](https://github.com/Jotunn/kbnhud/commit/46cbd8f10fd1ea348888adc29246309dd8cfb327) (March 5, 2016)

* Fixed error with advanced options menu where FPS cap could be set resetting itself to 30 from 300. (Removed option entirely)

### [KBNHud v420 - Not what you think it is Edition](https://github.com/Jotunn/kbnhud/commit/b8acd8183aa2156404881dcfa5531c261eee2884) (March 4, 2016)

* Added new, tile main menu, based off the guts of the RevHUD menu, with multiple modifications to improve aesthetics and layout, added as an override.

* Added improved advanced options menu, with game settings autoloader, i.e it autoloads max fps config when selected, with no need of restarting the game, and the setting will persist after a game restart.

* Added classic KBNHud class selection screen, complete with "E" for loadout and "R" for random class keyboard shortcuts as override.

* Added custom main menu background, a lovely picture of my home.

* Added keyboard shortcuts to the default class selection menu, cleaned up the file.

* Changed Default Main menu to Maven Pro font and added DemoUI button, also changed some icons.

* Fixed for compliance with competitive beta.

* Fixed simple main menu, internally overhauling it in the process.

* Fixed all current console errors pertaining to issues in HUD files after putting it off for literal years, HUD should cause exactly ZERO console errors now.

* Fixed duel status panel in highlander mini-scoreboard.

*Special thanks to [Dave|7corners](http://steamcommunity.com/profiles/76561198115498092/) for helping me fix the dueling stats panel, and to Decimation for the basis of the advanced options menu, and to [ZHnecc](http://steamcommunity.com/id/ZHnecc) for helping design the new tile menu.

### [KBNHud v419A2 - Inconceivable Edition](https://github.com/Jotunn/kbnhud/commit/8fa428729e7bff1bbc0490f441096d6ca1becea3) (February 2, 2016)

* Fixed new team icons (eeugh) not showing up on scoreboard. Team names will also properly show up when in tournament mode and names are set by the team. 

* Changed default scoreboard to one that has no team icons, enabled by a patch made to the game, and created overrides for either the sixes or highlander boards to not have team icons (default) or to have them. **Note that having the icons significantly reduces the space for competitive team names on all the boards, especially the small boards.** (Hotfix 1)

### [KBNHud v419 - Unemployed Edition](https://github.com/Jotunn/kbnhud/commit/d17a6cf9804116bc07f6461ec737fc0fbd6d87cd) (February 1, 2016)

* Fixed scoreboard cutting off player names. Done by reducing space between other elements. Names will still be cut off on the sixes and highlander scoreboards due to the reduced overall width, but it is far less obnoxious than before. If the Ping value is cut off in the minmode scoreboards, disable and re-enable minmode. Did the trick for me.

* Fixed overlapping of item meters, and in the process, standardized the design of all the item effect meters to the same style, wide and thin instead of a mix of that and thick, short ones. To tell the difference, simply remember that the order in which the meters are stacked corresponds to which weapon slot they read from. If a scout has the Soda Popper/Baby Face's Blaster, Mad Milk/Cleaver, and the Sandman/Wrap Assassin equipped, the Soda Popper/Blaster meter will be on top, Milk/Cleaver in the middle, and Sandman/Assassin at the bottom. Same for Soldier's Grordbort weapons, Focus meter over Jarate, Loose Cannon over Shield charge/Sticky carge, etc.

### [KBNHud v418A2 - Where is my damn snow?! Edition](https://github.com/Jotunn/kbnhud/commit/7db7950abbf4b07b8c26f4a4733cc6aa0c8ea9f9) (December 20, 2015)

* Fixed animations file issue that prevented access to new missions

### [KBNHud v418 - Forgot how to Human Edition](https://github.com/Jotunn/kbnhud/commit/7f024e4a0345bd12389ac1d526d5bca3c34cc1e4) (December 20, 2015)

* Added Tough Break stuff

* Fixed more random small things

Sorry I took two days to realize that a major update happened.

### [KBNHud v417A2 - Nuka-Cola Quantum Edition](https://github.com/Jotunn/kbnhud/commit/1a93e16d50324a9621e6fbbe70ef17673c359473) (November 20, 2015)

* Added preliminary support for new Steam Controller HUD elements, however, testing and refining these requires me to have a steam controller, and that requires money that I don't have

* Disabled Scream Fortress 2015 stuff

Took a while to realize that I had to disable Halloween 2015 stuff because of Fallout 4; hence the name of the update.

### [KBNHud v417 - Some Quality Drugs Edition](https://github.com/Jotunn/kbnhud/commit/68c130b3b5befb1dae5719a8647b363996f767a2) (October 29, 2015)

* Added Mannpower PowerUp icons

* Fixed stuff for Scream Fortress 2015

* Fixed font issues in all overrides

### [KBNHud v416 - Learnding Edition](https://github.com/Jotunn/kbnhud/commit/891f2a839c3dddb468a396ffebc5799bb5efc147) (October 13, 2015)

* Renamed all instances of the main font from kbn to actual font name, MavenPro (i.e kbnBlack12 is now MavenProBlack12)

* Changed placement of MvM power canteen counter to be below currency numbers

* Moved some parts of MvM scoreboard (move and enlarged map name and campaign name)

* Removed yellow background from missed currency counter

* Fixed most of Robot Destruction HUD, further modification would require me making whole new images and sprites to work with, so this is unlikely

* Other minor edits to robot destruction HUD

* Made edits to Player Destruction that are very similar to edits to RD mentioned above

* Fixed numerous minor things, too many to list here

* Fixed most, if not all issues caused by invasion update

### [KBNHud v415 - I live in a Bag Edition](https://github.com/Jotunn/kbnhud/commit/925e3b946efba49873e4ef7fd96ed1b251648b04) (September 10, 2015)

* Changed to a custom-ish Pass Time HUD

* Fixed green numbers on all scoreboards: big board, sixes, and highlander

* Fixed Backpack panels

* Fixed Gun Mettle rarity colors

### [KBNHud v414A2 - All these colors Edition](https://github.com/Jotunn/kbnhud/commit/fd0893d945d2db73108f0a6dc2e7179ca2d5390f) (July 5, 2015)

* Changed HUD update numbering scheme. A2, A3, and onward indicate a mini patch to the latest update. It is also faster to type, and easier for the Gamebanana mirror. LAZINESS INBOUND!

* Fixed new spectator information

* Removed custom Tournament mode spectator panel placements. Valve broke the two panels being moved independently of each other, so no point in custom placements

Special thanks to my mixtape

### [KBNHud 4.1.4 - Mun Gettle Edition](https://github.com/Jotunn/kbnhud/commit/37c4e5675ac9b9b69b568a584c27f7d7563be629) (July 2, 2015)

* Added scoreboard override that changes the 6v6 (sixes) minmode scoreboard to a highlander 9v9 

* Added Gun Mettle Update Scoreboard changes (coins)

* Renamed CUSTOMIZATIONS folder to Overrides

* Renamed "Damage Circle" to "Hit marker" everywhere it is mentioned to be more general, given the ease of customizing the shown shape

* Switched off all-caps in the overrides stuff

* Note: Have a good one everybody! Enjoy spy not smacking his face with his own gun!

Special thanks to Delfy for the new hitmarker code and stuff, and 1112e for the edition name

### [KBNHud 4.1.3 - Target Sorta Locked Edition](https://github.com/Jotunn/kbnhud/commit/c024c68140807fc3380a9353952fdf4d92d4b7b8) (October 30, 2014)

* Fixed all the crap Valve broke

* The TargetID is sorta transparent because it's opacity is now linked to a client-side (your computer) ConVar. I don't know the exact command to change the opacity as I write this, but I will find it. The Health showing above their heads will jitter and flash a crapton because of how Valve rigged it to attach to the playermodels, and when they go up stairs, it will be near impossible to read. I disagree with this change personally.

### [KBNHud 4.1.2 - Proteus Edition](https://github.com/Jotunn/kbnhud/commit/cc29d91330c2682f2a99bd633e4a8272a9c42a99) (September 26, 2014)

* Widened server name box on big scoreboard (finally) and cleaned up some other bits on the scoreboard.

* Fixed backpack panels

* Fixed Huntsman showing two arrow meters(this has the side effect of the demoman's sticky launcher charge meter having marker lines)

* Fixed highest killstreak player on the end-of-round winpanel not being shown

* Still haven't figured out why the ammo counters still have the reddish/blue-ish tint to them. Sorry for those whom are annoyed with this problem.

### [KBNHud 4.1.1 - Prowling Panama Edition](https://github.com/Jotunn/kbnhud/commit/743645d4ac780a26acf5436a17ae9b30d9b921b6) (July 1, 2014)

* Added main menu server shortcut buttons

* Fixed MvM scoreboard

* Fixed Blue player panels being cut off in Advanced Spectator

Special thanks to Sinders for server shortcut button code

### [KBNHud 4.1.0 - Wild Whiskey Edition](https://github.com/Jotunn/kbnhud/commit/85411b6dbf6f6c76739f4979daf9ba52b8ac7526) (June 19, 2014)

* Changelog deleted by accident

### [KBNHud 4.0.2 - Finals Edition](https://github.com/Jotunn/kbnhud/commit/050913e4251e0c1db66255eeba0a27535df058b2) (June 11, 2014)

* Added more minimal taunt selection dialog

* Fixed any and all broken pieces of engy build/destroy menus

Special thanks to Sinders for lending me a pip boy to fix the menus

### [KBNHud 4.0.1 - Blood Soup Edition](https://github.com/Jotunn/kbnhud/commit/5548f5bb0ab84a0ee7bca537b355f5bf5cf3e188) (February 7, 2014)

* Fixed changes to loadout panel

* Fixed changes to backpack panels

* Updated to FOG's crosshairs V3 

* Updated crosshair setup and customization system

### [KBNHud 4.0.0 - Birthday V2 Edition - 2nd Anniverssary](https://github.com/Jotunn/kbnhud/commit/f594169581db90b6d03d76a604513d6acd4314a1) (December 11, 2013)

**HAPPY 2nd BIRTHDAY KBNHud!**

* Class image overrides are now on/off settings

* Added advanced color customization in ClientScheme.res

* Added better net_graph and cl_showfps text

* Changed the setup of many lines of code so streamline customization

* Changed design of the disguise status panel slightly

**MAJOR COLOR CUSTOMIZATION CHANGES FOLLOW; SEE README FOR CUSTOMIZATION INSTRUCTIONS**

* Moved damage circle color changing to the Customization section of ClientScheme.res
 
* Moved damage indicator color changing to the Customization section of ClientScheme.res

* Moved Overheal/Low health color changing to the Customization section of ClientScheme.res 

* Fixed overlapping of Spy-Cicle meter and healer ID

* Bypassed placement issues with medic-side vaccinator resistance icons

* Fixed some aspect ratio compatibility issues

* Fixed class images not showing up

* Fixed various things that I really should have fixed a long time ago

* Fixed multiple broken overrides

### [KBNHud 3.7.3 - Two Cities Edition](https://github.com/Jotunn/kbnhud/commit/84eb9cc793ca1550921e6ab86020bd468989286e) (November 22, 2013)

* Added new Killstreak panels

* Switched back to default panels for some Mann Up pop-up menus

* Fixed scoreboard placement

Note: Some things may not be aligned, as this update is mainly to make the HUD function properly again

### [KBNHud 3.7.2 - 3spooky5me Edition](https://github.com/Jotunn/kbnhud/commit/d49252fc48d9ae409ff61e7e8574fa8c2e15288e) (October 29, 2013)

* Added new Main Menu button that toggles VR mode for those using an Oculus Rift

* Fixed Scream Fortress 2013 stuff

### [KBNHud 3.7.1 - Educational Edition](https://github.com/Jotunn/kbnhud/commit/184153741a84cd049fb25324ddee178d52fc2724) (August 28, 2013)

* Removed class image overrides. (Will make an on/off option later)

### [KBNHud 3.7.0 - Boredom Edition](https://github.com/Jotunn/kbnhud/commit/72ffd3be1c6c7a1cbbb31021cb2935bf1d176c60) (July 24. 2013)

* Fixed all the stuff Valve dun borked

### [KBNHud 3.6.9.2 - Scorching Edition](https://github.com/Jotunn/kbnhud/commit/63eff1d12108e4c1133139a438db47aa9a6d609f) (June 6, 2013)

* Added new unusual editing elements to loadout panel

**First release here on Github**

### KBNHud 3.6.9 - Pipe Edition (April 30, 2013)

* Updated install instructions for linux and to comply with Steampipe

* Fixed some MvM stuff (If these don't show up, disable minmode)

* Fixed a small bunch of minor stuff

Thanks to 6000 ANGRY BEES (The Kins) for some info regarding Steampipe and .vpk related stuff

### KBNHud 3.6.8 - Pinpoint Edition (January 12, 2013)

* HUD CROSSHAIRS ARE HERE!

* Made a simpler class selection menu

* Fixed overlapping of tournament player panels and player items panel

* Fixed clipping issues between Loose Cannon Charge meter and shield charge meter

Thanks to -Gov- Fog for the HUD crosshairs, and Pasapeb for the name

### KBNHud 3.6.7 - 2013 Edition (January 1, 2013)

* Added yellow low health and green overheal animations

* Added instructions to make circle white

* Fixed MvM pieces of the Tournament HUD

* Removed override version of the white circle

### KBNHud 3.6.6 - Update at the end of the world Edition (December 21, 2012)

* Added new tournament spectator panels (Thanks Rays!)

* Fixed stuff for vaccinator as best I could while being limited by Valve's fetish for hardcoding stuff

### KBNHud 3.6.5 - Cake Edition - 1st Anniverssary (December 11, 2012)

**HAPPY BIRTHDAY KBNHud!**

*I put this HUD together for the first time on 12/11/11, one year ago from the day I'm releasing this update, and released it after two months of indecision over whether or not to release it at all. I now know I made the right decision to release it. My skills in this field have come such a long way since the first release, and I have to thank so many people for making this possible. I can't believe its already been an entire year.

THANKS FOR ALL THE SUPPORT, FEEDBACK, AND DOWNLOADS GUYS! LET'S KEEP
IT GOING!

* Added Target ID, Healer ID, Heal Target ID, and Disguise status panels now have the target's/disguises's health number turn blue when overhealed, and red when dying

* Added Overrides to turn off all team coloring except for round timers, the disguise status panel, and in spectator.(Overrides for TargetID and health counter)

* Added Override to turn off expanding cross in Target ID, Healer ID, Heal Target ID, and the Disguise status panel.

* Made new, better (IMO) engineer build/destroy menus that have matching pip-boy menus

* Made a new disguise menu to replace the one we had, which had a broken concise mode

* Moved revenge crits, diamondback crits, manmelter crits, and heads counters to just below the ammo count

**Special thanks:**
Quartz for volunteering 2 months of his spare time to help me make 3.0.0

Sinders for help, so many parts over the last year and so much more

Chippy for letting Quartz and I use old KNHUD as a base for this HUD

So many other people who have given feedback, support, help, and suggestions. 

### KBNHud 3.5.5 - Ten Foot Edition (December 5, 2012)

* Added main menu navigation setup for controllers

* Switched back to having 3 layers of buttons on main menu

* Fixed other stuff that Valve broke when updating for Big Picture mode

### KBNHud 3.5.4 - Sleepy Edition (November 30, 2012)

* Added HUD name and current version to both main menus

* Added the new meters from last update

### KBNHud 3.5.3 - Lunchtime Edition (November 26, 2012)

* Added no health cross numbers override back

* Changed Health cross centering, overheal/low health indicator, etc for better centering and less lopsidedness

* Fixed placement of Diamondback crits counter

### KBNHud 3.5.2 - Mind on vacation Edition (November 8, 2012)

* Fixed crashing on joining MvM queue

* Fixed minor parts of the tournament HUD

* Fixed the top panel showing the classes cutting off in Calignous Caper

### KBNHud 3.5.1.2 - Fak u Valve Edition (November 4, 2012)

* Fixed main menu stuff

### KBNHud 3.5.1 - 3spooky Edition (October 31, 2012)

* Added smaller halloween boss health meter

* Added new placements for tournament HUD panels (ExTV style placement and one other

* Made text chat bot not overlap with Tournament HUD panels

* Made simple menu easier to read

* Fixed MvM money counter cutting off after $1000

* Fixed some un-updated overrides

* Fixed fonts and color on new MvM scoreboard

* Fixed some minmode issues

Special thanks to Ap Mana for tournament panel advice

### KBNHud 3.5.0 - 2spooky Edition (October 27, 2012)

* Added Wheel of Fate icons

* Added a whole host of custom MvM panels to fit HUD style

* Fixed haunted item backpack color

* Fixed Halloween MvM stuff

* Fixed kill counter going to "1..." when you have over 100 kills (minmode on and off)

* I still have no idea why it crashes when joining an MvM queue

### KBNHud 3.4.6.2 - VALVE! WHY U BREAK MORE STUFF Edition (October 14, 2012)

* Added a new, fixed simple text menu

* Added previously used class image that shows on all classes, not just showing the disguise you have on

* Fixed backpack item info panel FOR THE SECOND TIME

* Fixed crashing at lobby menus

* Special thanks to Quartz for new text menu

### KBNHud 3.4.6 - To please one's fanbase... Edition (October 7, 2012)

* Added better class images that only show up when using a disguise as a spy to compromise between those who want it for spy and those who don't want default class images at all

* Swapped the backpack color for genuine and self made/community items because they were reversed

* Rebuilt the voice chat name bars

* Fixed minor things pertaining to MvM

* Fixed backpack item info panel

* Fixed issue causing the damage circle to not appear in hudlayout.res

* Removed simple KNHUD text menu due to updating issues and general glitches

### KBNHud 3.4.5.2 - A scoop of fix and a scoop of request Edition (September 21, 2012)

* Added class images in default location at bottom left of screen to aid spies

* Added new counter for MvM money that is still on the ground

### KBNHud 3.4.5 - 1 cup of fix, 1 pinch of request Edition (August 25, 2012)

* Added new round timers

* Added new, fixed item inspect panel

* Went back to old winpanel

* Moved voice chat to middle right of screen to accomodate new inspect panel, also made avatars show on voice chat

* Special thanks to "chaosk | jollyranchers" (steam name) for providing the concept and basis of the new timers and inspect panel.

### KBNHud 3.4.4 - More bug squashing Edition (August 23, 2012)

* Changed MvM scoreboard from stock to fit style and added difficulty text

* Fixed disguise status panel interfering with cloak bar and healer ID panel

* Fixed more tiny bugs

### KBNHud 3.4.3.2 - Micro update number 2 Edition  (August 20, 2012)

* Moved credits counter to left of health to prevent clipping with end of wave winpanel

* Removed help text from canteen counter and moved it to the right of ammo to prevent clipping with end of wave winpanel

* Fixed respawn timer on tournament panels

### KBNHud 3.4.3 - Mental Insanity Edition (August 20, 2012)

* Added better canteen meter

* Moved credits counter to below health

* Added sapper to the label of the hype meter

* Fixed health showing above sentry busters and giants

### KBNHud 3.4.1 - Edge of Insanity Edition (August 18, 2012)

* Added more hidden MvM shit

* Moved tournament respawn timer to top left due to MvM requirements, and made it use a larger font

* Fixed Tournament mode HUD as a whole

* Removed secondary TargetID system due to complications

### KBNHud 3.4.0 - BEEP BOOP Edition (August 16, 2012)

* Added all the MvM stuff

* Added MvM button to main menu

* Thanks to Sinders for help making this update

### KBNHud 3.2.4 - Triad-Ition (August 2, 2012)

* Added Cleaver meter

### KBNHud 3.1.4 - First non broken download Edition (July 29, 2012)

* Added new TargetID panels

* Note: First release on new gaming computer. New download should be free of all the junk folders the ones made on the old Mac had

* Added install instructions for 64-bit windows to readme

Thanks to Sinders for new TargetID panels

### KBNHud 3.1.3 - Pyromania Edition (July 13, 2012)

* Fixed Freezecam panels

### KBNHud 3.1.2 - Pyromania Edition (July 10, 2012)

* Added in old KNHUD text menu as override, modded to include scoreboard switch buttons

* Fixed dueling score panel on scoreboard

* Fixed Special Delivery mode CTF panel (Now just shows pointer)

* Removed broken health cross removal overrides

Special thanks to Sinders and e.v.e HUD for the Special Delivery CTF panel fix code.

### KBNHud 3.1.1 - Pyromania Edition (July 10, 2012)

* Fixed even more stuff from Pyromania update.

### KBNHud 3.1.0 - Pyromania Edition (July 1, 2012)

* Added Focus meter for new Sniper Rifle

* Fixed Marked for Death images and milk images

### KBNHud 3.0.0 - It Should Be Christmas! Edition - First major HUD update - First named update (May 29, 2012)

* Added CUSTOMIZATIONS! (Now you can choose some optional customizations to the HUD to modify it to your liking)

* Added black circle around crosshair that blinks when you damage enemies (Can be enabled or disabled);

* Added Spy disguise outline animation (don't worry its a small one ;])

* Added HP bucket indicator, now can either just be text, text with an outline, or keep the cross and have an outline;

* Added some new minimal animations;

* Changed Player HP cross completely redesigned as well as team indicator;

* Changed Scoreboard now is 16v16 instead of 12v12 (6v6 is still there through mainmenu);

* Changed Mainmenu completely new (thanks Sinders!) Now clean and really stylish;

* Changed TargetUI & HealerUI completely redesigned! Now better visibility and has a HP cross;

* Changed Disguise status also completely redesigned like TargetUI;

* Changed Objective Timers;

* Changed KOTH Timers;

* Changed CTF Objective Panel;

* Changed Every single item meter is now more visible;

* Changed Hud is now 2px more centered, a minor change that was bugging us for some time;

* Changed Winpanel;

* Changed Engineer building status;

* Changed class menu;

* Payload race indicator is now in one track only;

* Changed Freezepanel(thanks Sinders!); 

* Changed Arena winpanel

* Fixed lots of main menu bugs related to replay menu, the item menu and the Mann Co. Store

* Fixed some misplaced HUD elements which were blocking vital information

* Fixed small bugs and misplaced elements

* Fixed haunted item backpack color

Note: The Black circle may need to have its position changed if you aren't using 1920x1080 or 1680x1050 resolution, or haven't disabled it using the override. (See readme for instructions on how to do this)

We would like to thank Summoner for being the first one to show up in the group chat and actually helping us improve by providing feedback as well as his opinions. Also we would like to thank Ryte, Soup8 and Mentlegen for providing continuous feedback on the Alpha and Beta releases as well as everyone who showed up in group chats and helped in testing.

And of course we can't forget our creators: Special thanks to Chippy(the creator of KNHud) and Sinders(the creator of e.v.e HUD) which was responsible for most of the v3 updates. More thanks to Sinders for providing us with help when we needed it.

### KBNHud 2.8.2 (May 3, 2012)

* Fixed main menu in accordance with May 3rd update.

### KBNHud 2.8.1 (April 25, 2012)

* Reverted strange backpack colors and genuine backpack colors to their originals.

### KBNHud 2.8 (April 21, 2012)

* Moved newer meters closer to crosshair. Added a health received notification, team colored bar next to health cross, improved legibility of Target ID health numbers, and reverted to KNHUD 6v6 and 12v12 scoreboards.

### KBNHud 2.6 (April 26, 2012)

* Fixed Spy-cicle meter to not cover the text stating the weapon your disguise is wearing, and added a complex, detailed new menu for those who want it.

### KBNHud 2.4 (April 13, 2012)

* Made an emergency complete rebuild of HUD and HUD elements as I was encountering severe errors; and added the PVHUD end-of-round leaderboard panel as well as getting the health cross to work in player and spectator view. This includes when you look at someone and the disguise status panel when playing spy.

### KBNHud 2.3 (March 26, 2012)

* I like the PVHud alt main menu and scoreboards. I hope you do too. Minmode toggles to 6v6 (12 player) competitive scoreboard. Turning minmode off goes back to 16v16 (32 player). I did this because some of us play on servers with more than 24 slots.

### KBNHud 2.1 (March 1, 2012)

* Added a Building monitor set more characteristic of KNHud, with all but the counters and meters transparent, and kill counters.

### KBNHud 2.0 (February 22, 2012)

* Added engineer building notifications that include sentry kill counters. These are from e.v.e Hud. Credit to Sinders, the creator of e.v.e HUD

### KBNHud 1.2 (February 18, 2012)

* Removed files from scripts folder that applied to some of my own skins/mods

### KBNHud 1.1 (February 13, 2012)

* No Changelog exists

### KBNHud 1.0 (Made on December 11, 2011, released on February 12, 2012)

* No Changelog exists