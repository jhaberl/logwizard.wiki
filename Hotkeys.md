## Navigating within the current pane
**Ctrl-Tab**, **Ctrl-Shift-Tab** - Move between views (tabs)  
**Ctrl-T**, **Ctrl-W** - New view/Close view  
**Home**, **End**, **PgUp**, **PgDown**, **Up-arrow**, **Down-arrow** - Move within the current view (tab).  
**Ctrl-Up**, **Ctrl-Down** - scroll up/down  
**Shift-Up**, **Shift-Down** - Select multiple lines  

## Searching
**Ctrl-F** - Start searching for a text within the current view (tab). Note: once you search for a text, by default, we mark all the lines that contain that text  
**Escape** - Ends the search. All lines that were marked as "containing text", are now unmarked.  
**F3**, **Shift-F3** - These are context dependent: If there is a Search running (you end a search by pressing Escape), it  will continue to search for that text within the current view (tab), by going Next/Prev. If there is no Search running, they will navigate through the selected Filter (in the filter pane), showing exactly the lines that match that specific filter.  
**Search as you go** - Just type something and it will be highlighted in the view!

## Go to Line/Time
**Ctrl-G** - Allows going to a the closest line or time. Allows for offsets (+/-) to make the distance relative to your selected line, such as +10 (add ten lines), -1:10:05 (before 1h 10mins 5 secs), +7m (add 7 minutes), etc.

## Clipboard
**Ctrl-C** - Copy selection to the clipboard  
**Ctrl-Shift-C** - Copy entire line(s) to the clipboard

## Font
**+**/**-** - Increase/Decrease the current font size

## View
**Alt-F** - Toggle Filters Pane.  
**Alt-O** - Toggle Source Pane.  
**Alt-S** - Toggle Status  
**Alt-L** - Toggle current View/full log (switch between CV <-> CV/FL <-> FL)  
**Alt-T** - Toggle Title  
**Alt-V** - Toggle View Tabs  
**Alt-H** - Toggle View Header  
**Alt-D** - Toggle Details Pane  

## Miscellaneous
**Ctrl-N** - New Log Wizard window  
**Ctrl-O** - Open Log  
**Ctrl-Shift-O** - Open current log in Windows Explorer  
**Ctrl-P** - Open the Preferences Window  
**Ctrl-H** - Toggle History dropdown (show/hide the history of all loaded logs)  
**Ctrl-E** - Export Log + Notes (to .LogWizard file)  
**F5** - Refresh current view  

## Save/Toggle Positions
For the purpose of Saving/Toggling positions, the "position" now encompases:

Application position + size
Whether app was maximized or not
Last selected view
Last selected line
Splitter position (between Current View and Full Log)
All Toggles
By default, you're in the "Default" position (you can also call it, position zero). Anything you do is automatically saved.

At any time, you can switch to another to another position (1 to 9). To switch to another position, press **Ctrl-1** to **Ctrl-9**. To switch back to the default position (position zero), just press the hotkey again.

When going to position 1-9:

If you're going there for the first time, the existing position is copied. This works even if you're in another position. So, if you're going to position 2, and you were in the default position, the default position is copied into position 2. If you're going into position 2 from position 1, the position 1 is copied into position 2.
From there on, anything you do is saved within this position. To go back to the default position, just press the **Ctrl-1** to **Ctrl-9** hotkey again.
Note that in the Status pane (Alt-S), if you're in a Custom location, LogWizard will show you that in the status message

## Column Formatting Toggles
**Ctrl-Shift-B** - Toggle numbers base. By default, this is 10. It then goes to 16, 8, 2, and back to 10. This will instantly show the numbers in a different base.  
**Ctrl-Shift-A** - Toggle abbreviations ON/OFF. When ON, text is abbreviated according to the abbreviation rules (the abb format). When OFF, text is not abbreviated