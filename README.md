FEAR THE SPOTLIGHT VR  v0.1.5   (OpenXR, BepInEx 5, 32-bit / x86)

<img width="1086" height="1448" alt="Fear the Spotlight" src="https://github.com/user-attachments/assets/82bf602d-7f22-4921-825a-c5cf8965651f" />


INSTALL
  1. unzip to game folder, only tested with virtual desktop with SteamVR
  

WHAT IT DOES
  - Stereo 3D, head tracking, snap / smooth turning.
  - FIRST PERSON (default): you are Vivian / Amy's eyes, the arms follow your controllers, the head is hidden.
    Right stick click = first / third person (hold = game camera / follow behind).
    Walking goes where you look. The game's own camera turns with your head, so walking, the interaction prompts and
    the HUD match where you look.
  - Menus, inventory, options and the phone are shown on a big floating screen; the right controller is the mouse
    there (right trigger clicks, A still works). The HUD in play floats see-through.
  - Close-up puzzles (display case, locks ...) stay in the 3D world, seen from the game's camera; the captions show
    on the see-through HUD. Point the laser at the thing (blue dot), right trigger clicks.
  - Cut-scenes: the game's camera view (3D).
  - VR fixes:
      * the game kept pausing its controls when its window was not in front (headset dashboard): it now keeps
        reading the controllers ([Game] KeepPlayingWhenWindowLosesFocus)
      * PS1 polygon wobble, TV filter and camera wobble off in VR (NoPolygonWobble, NoTvFilter, NoCameraWobble)
      * the game's 30 fps / v-sync cap is not used, the headset sets the frame rate (NoFrameRateCap)

VR CONTROLS
-
  Left stick              move (walks where you look)
  
  Right stick             left / right = turn;  click = 1st / 3rd person (hold = game camera / follow)
  
  Y = Start (inventory) 
  
  left grip + Y = Back
  
  Triggers                LT (run)/ RT
  
  Grips: left = LB (held + left stick = d-pad), right = RB
  
  Hold right grip 1.2 s   the **mod's own VR flashlight on / off, in your right (or left) hand**
  <img width="500" height="500" alt="VirtualDesktop Android-20261222-164634" src="https://github.com/user-attachments/assets/79da5bd6-38cc-4077-badf-2ceebb5c1d45" />

  
  Left stick click        LS
  
  Both stick clicks = re-centre (hold = VR settings menu)
  
  Menus                   laser mouse with the right controller, right trigger clicks
  
  Close-up puzzles        (display case, locks ...) point the laser into the world = the game's cursor goes there,
                          right trigger clicks (= A, [Controls.Pad] PuzzleTrigger); the left stick also moves it
                          
  Every button can be swapped: VR settings menu or BepInEx\config\kingej.fearthespotlightvr.cfg [Controls.Pad].

SETTINGS  (BepInEx\config\kingej.fearthespotlightvr.cfg, [Game] section)
-
  KeepPlayingWhenWindowLosesFocus = true   NoPolygonWobble = true   NoTvFilter = true   NoCameraWobble = true
  NoFrameRateCap = true   GameCameraFollowsHead = true
  PuzzlesOnFlatScreen = false (true = puzzles on the flat screen)   HideGameCursorIn3DPuzzles = true

  PlayerSpeed = 1 (1.5 = half again as fast)
  -
  [Flashlight] (the mod's own VR flashlight, not the game's) Hand = Right / Left   HoldRightGripToToggle = 1.2
  (seconds, 0 = off)   Brightness = 2.5   Range = 20   BeamAngle = 45   Shadows = true   ShowFlashlight = true
  (also in the VR settings menu: both stick clicks held)


LICENCES  OpenXR loader: Apache 2.0 (LICENSES\OpenXR_loader_LICENSE.txt). The 32-bit bridge (OpenXR.dll, source in
  source\bridge) and the mod: MIT, King EJ mods.


