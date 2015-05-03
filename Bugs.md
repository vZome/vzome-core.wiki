[Bug Fix - Started] Zomic scripts allow invalid tokens to terminate processing with no warning. Two possibly distinct cases exist:
	(e.g. "red 1 asdfg yellow 1" draws the red but no yellow and no error.) 
	(e.g. "red 1 blue1 yellow 1" draws the red but no yellow and no error.) 
	Note that asdfg  is not a valid token. The blue1 token has no space between the two valid tokens blue and 1. A warning is shown if blue1 is the first command parsed, but not if it's later in the input stream.

[Bug Fix] The SEMI ';' and STAR '*' tokens are lexically valid but unused and behave similar to prior items by terminating the execution. Should it be removed from the language definition?

These next two happened while playing with afine pentagons and brown struts switched to octahedral symmetry. Not sure if I can recreate them.

[Bug Fix] java.lang.NullPointerException 
	at org.vorthmann.zome.ui.PartsPanel$PartsTableModel.propertyChange(PartsPanel.java:165). 
		See the whole stack trace in vZomeLog2.log.31.

[Bug Fix] Exception in thread "AWT-EventQueue-0" java.lang.IndexOutOfBoundsException: Index: 23, Size: 0
        at java.util.ArrayList.rangeCheck(Unknown Source)
        at java.util.ArrayList.get(Unknown Source)
        at org.vorthmann.zome.ui.PartsPanel$PartsTableModel.getValueAt(PartsPanel.java:110)
		See the whole stack trace in vZomeLog2.log.31.

[Issue #7]: Automatic axes can be shown on the strut direction control when none exist in the model. 
If any automatic axes are created and then removed with "undo" during the making of the model, I suspect that they are not removed from the model when they are no longer used, such as when an undo removes the last one. 
As related consideration, even if some struts using automatic axes exist in the model, but are all hidden, then they probably should not be shown in the strut direction control. 
$GhostAutomaticDirections.vZome exhibits the problem.
Regression consideration: If a vZome file which was created before this bug is fixed, is opened having unused automatic axes, then the unused automatic axes should be omitted if the file is subsequently saved, even if nothing else in the file is edited. Besides resulting in a cleaner file, the bug will be avoided when the file is subsequently opened in an earier version.

[Bug Fix] Canceling out of File|Open Url shows "malformed URL: null" and then opens a new window anyway.

[Bug Fix] blueGreenHex.zomic has missing curly brace at end which is found. ... or it could be an intentional regression failure test.

[Bug Fix] greenStrutWork.zomic & snowflake.zomic have extra curly brace(s) at end - not detected and hides subsequent commands (if added end)

[Bug Fix] Main panel often needs repaint after top level or context menus or other apps cover it.

[Bug Fix] Vzome starts in nearly full screen size, but is not actually maximized so the Windows task bar covers it until it is resized or maximized.

[Bug Fix] When vzome is run on a dual monitor W7 platform, the width is larger than either individual screen. It's about the size of the main screen plus ~half of the extended screen. The default window size shouldn't default to a larger width or height than the maximized size. This also applies to subsequent windows when additional files are opened.

[Bug Fix] When vzome is run on a dual monitor W7 platform and maximized on the non-primary screen, error messages (dialogs) are still shown on the main screen. (e.g. "Affine pentagon command requires two selected struts.") 

[Bug Fix] "Affine pentagon command requires two selected struts." should be changed to say "Affine pentagon command requires two selected struts that shave a common vertex.".

[Bug Fix] File|Open... won't open some (zomic or vZome? I forgot which.) files in Windows. Maybe because the path or filename has embedded space encoded as %20. 


[Bug Fix] Title bar shows name of file that was unsuccessfully opened.

[Bug Fix] Title bar shows a leading "/" before the filespec. Also, slashes are backward for Windows but are probably OK since they are being opened as a file:// url.(e.g. file///C:/Users/DHall/Documents/vZome/zomic%20Scripts/yellowAxisSaddleWeb.zomic)

[Bug Fix] When file is opened unsuccessfully as in prev item, then run zomic script "blue 2 blue 5 blue 13" in main window, it is incorrectly drawn in the unsuccessful file opened window. Then ^Z several times to undo, exception is thrown and logged. Closing the second window still does not allow it to run in main window.

[Bug Fix] Zomic Save... doesn't auto append .zomic file extension.

[Bug Fix] IndexOutOfBoundsException: Index: 0, Size: 0 at at org.vorthmann.zome.ui.PartsPanel$PartsTableModel.getValueAt(PartsPanel.java:110). I think it was immediately after I saved a file while javax.swing.RepaintManager was repainting the place where the file save dialog had previously covered the main panel. Probably of no concern, but the file is a mix of zomic (at the begining) followed by UI edits. ($CubeWithKnot.zomic). 

[Bug Fix] Can't reload a saved .vZome file if the zoom is out farther than the trackball zoom sliders' max limits.

[Bug Fix] Can't reload a saved .vZome file in some cases if it includes zomic script (Maybe related to comments or line ending issues)

[Bug Fix] Can't load a .zomic file in some cases although pasting it into the zomic script window words fine. (yellowAxisSaddleWeb.zomic)

[Bug Fix] Zomic command 'from size -99 black +0' used at start of vzome-core\src\main\java\com\vzome\core\parts\vienne\blackStrut.zomic throws a divide by 0 exception when run in the zomic window. 
	This seems intentional based on the comments at the ZomicPolyhedronModelInterpreter constructor
		and at com.vzome.core.zomic.program.Move: int[] VARIABLE_SIZE = { 99,0, 0,0 };  // zero divisors to make sure it is never used
	It's used in ZomicPolyhedronModelInterpreter.step(), but not in ZomicVirtualMachine.step() or Recorder.step().
	I think ZomicPolyhedronModelInterpreter.step() is used by ZomicStrutGeometry and ScriptedShapes to draw internal components of the UI.
	I think that ZomicVirtualMachine.step() is used by the Zomic and Python Scripting windows and so there it should probably default to a valid value of -99,1, 0,1 as specified.
	I'm not sure yet where Recorder.step() is used. I need to trace thru the code, but I suspect that it too should default to a valid value of -99,1, 0,1 as specified.
	I think this kludge should eventually be removed, and handled differently, but I'll need to pick Scott's brain on this one.

[Bug Fix] Running Zomic script with no code or just a comment generates a warning. Either remove the warning altogether or else provide an option to ignore it. (saved in settings).

[Bug Fix] No struts get selected when SelectSimilarSizeStruts selects all struts similar to one with a non-standard axis.

[Bug Fix] "Deselect struts" command shouldn't also deselect panels.

[Bug Fix] Panel color is darker when first created than after subsequent repaint (e.g. bump trackball)

[Bug Fix] No struts except red and blue have "ends". This makes them appear hollow and also makes their "far sides" disappear when their connectors are hidden. Is that related to the inside-out issue or is it a separate problem?

[Bug Fix] The parts tab doesn't show length for named length struts. (e.g. script "red 1 scale 1 blue 1 scale 1 (1) yellow 1" only shows length for yellow strut)

[Bug Fix] The parts tab incorrectly lists custom sizes as "short".

[Bug Fix] The parts tab incorrectly sorts the sizes by length alphabetically so 21+sqrt(2)*0 is listed before 3+sqrt(2)*0. They should be sorted by OrbitSet (a.k.a. Axis color), then by length.

[Bug Fix] The color selector has a "recent colors" control which is not working. It could be populated either with colors used in the model and also in this session, or it could be renamed and populated just with colors of unhidden balls, struts and panels in the current model.

[Bug Fix] Tool bar in RootTwo and RootThree documents are missing the icon for the second tool (Repeat selection with chiral octahedral symetry)

[Bug Fix] The noTwist connector script is missing a few (about 3 to 5) struts similar to the Vienne connector described next. It displays OK, but the display resulting from running the script directly is incomplete when run stand-alone in the zomic window.

[Bug Fix] Vienne connector script should have "branch long yellow -8" (at least as a comment) after label purple_3 (between blue +12 and long yellow -8). Some struts should also be hidden. (use zomic move instead of build command)
* Note that somehow the noTwist and Vienne connectors still render correctly, even though the scripts omit some edges when run in zomic script window. I suspect the connector may be wrapped in a convex hull, so the actual struts are unnecessary. 

[Bug Fix] Open Defered - Padovan.vzome - Redo several steps (maybe 5) - Redo to edit #100 - Redo repeatedly until step 110 gives a ConcurrentModificationException at com.vzome.core.editor.EditHistory.addEdit(EditHistory.java:65). Can't redo any more after that. See vZomeLog0.log.31.

[Bug Fix] Inconsistent behavior with Open Defered - Padovan.vzome - Immediately Redo to edit #100 - Redo repeatedly until steps are no longer applied. Sometimes onlt a few steps, 3 to 10. Sometimes continues longer. May be related to how quickly Ctrl+Y is pressed. Slower seems to work more reliably sometimes. Quicker causes it to stop prematurely and blank out the red status info at the top. Redo All does nothing. Sometimes holding down Ctrl Y during all of the redos works OK. Zooming out or switching to another app (losing focus) and back may be a factor, but still inconsistent.

[Bug Fix] Padovan.vzome - Last biggest square isn't drawn, but subsequent color changes of the balls are done.

[Bug Fix] In a model with automatic axes, the Direction Configuration dialog shows the automatic directions in the "snap directions", but not in the "available directions". This may be by design, or may be an oversight

[Bug Fix] Auto strut shows named length in parts panel. It should always show as "auto" and should show the actual length in the length column. See $AutomaticStrutExample.vZome.

[Bug Fix] Tau divide menu item should be renamed to Phi divide. Other UI and code references to Tau including wherever the leter is used in strings as unicode throughout project should be changed to Phi for consistency, except where needed for backward compatibility in vZome file format or other import/export formats.

[Bug Fix] Construct Centroid of Points tool throws "IndexOutOfBoundsException: 0" when a single strut is selected. It should either use the two end points, or warn that it doesn't operate on struts.

[Bug Fix] Strut Size control is inconsistent from icosa to octal symm. Icosa labels are b0, b1, b2, b3. Octal is long, medium, short, shorter. 
