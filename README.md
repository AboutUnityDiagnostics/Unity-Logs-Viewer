# Unity-Logs-Viewer

## Safe area support · 1.9.0 (Fork)

Use the `Reporter` folder from the `fix/safe-area` branch and follow the setup steps below.
Compared with [upstream 0bf98ef](https://github.com/aliessmael/Unity-Logs-Viewer/tree/0bf98ef454e042a2f65ba601c21287cba5c3bfe9), [Reporter.cs](Reporter/Reporter.cs)
is the only runtime script that changed. No scene or Inspector changes are required.

On Unity 2017.2 and later, the overlay uses `Screen.safeArea` to keep the
toolbar, logs, stack trace and graph clear of display cutouts and system
insets. It reads the bounds on each visible GUI pass so the layout follows
rotation and window resizing. Older Unity versions and empty or out-of-bounds
safe areas fall back to the full screen.

### Verification

The runtime scripts compiled against Unity 2018.4.13 assemblies. Six isolated
layout checks covered full screen, unequal top and bottom insets, left and
right cutouts, invalid bounds after rotation, and insets on all four sides.
Physical device testing is still pending.

To check on a device, open the overlay with a circle gesture and rotate it
from portrait to both landscape orientations. Check that the toolbar and
bottom controls stay visible. Drag the log and stack panels separately,
then tap near the left edge of the graph to verify the selected sample
lines up with the touch point.

## Getting started


Please note with new unity you can view device logs on editor console window, check the new attach menu in editor console window.


Using this tool you can easily check your editor console logs inside the game itself! 
All what you have to do is to make a circle gesture using your mouse (click and drag) or your finger (touch and drag) on the mobile screen to show all these logs! 

You can download also from unity asset store
https://www.assetstore.unity3d.com/en/#!/content/12047


#### To setup log viewer do the following
    1 - create reporter from menu (Reporter->Create) at first scene your game start.
    2 - then set the ” Scrip execution order ” in (Edit -> Project Settings ) of Reporter.cs to be the highest.

## Version history

### Version 1.9.0 (Fork)

Based on upstream 1.8. This version applies to the `fix/safe-area` branch.

#### Added

- Keep the log viewer inside the safe area on screens with cutouts or system insets.
- Refresh the layout when the device rotates or the window changes size.

#### Fixed

- Align touch and mouse hit tests with the toolbar, logs and stack trace when the top and bottom insets differ.
- Account for the left inset when selecting a sample on the graph.

#### Compatibility

- Use `Screen.safeArea` on Unity 2017.2 and later.
- Fall back to the full screen on older versions or when the reported bounds are invalid.

### Version 1.8
    - Add Copy to clipboard.
	- Merge Fix for Unity 2019.
	- Fix ReporterModificationProcessor is annoying.
	- Fix waste ram.
    
### Version 1.7
    - Add Save logs button( thanks for Ahmed Shbli ).
    - Fix deprecated code for new unity.
    - Fix Warnings.
    - Fix loading scene from asset bundle error.



    
    
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=J9MX5C6Q7B2NY">
    <img src="https://www.paypalobjects.com/webstatic/en_US/btn/btn_donate_cc_147x47.png">
    </img>
</a>
