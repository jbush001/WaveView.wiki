# User Guide

## Overview

The main view looks like this.  On the left are names of currently visible nets.  The blue text under each net  displays the value of the signal at the cursor position.  The cursor is a vertical red line.  Clicking anywhere in the waveform area will move the cursor to that position.

![empty](https://github.com/jbush001/WaveView/wiki/screenshot.png)

## Opening a file

A file can be opened from the command line by using the 'wv' command line tool:

`wv trace.vcd` 

It can also be opened by selecting the file menu and clicking 'open'.  View settings for an open file are stored in a hidden file called .<filename>.traceconfig.

##  Managing which nets are visible

When you open a file, the view will initially be blank. 

![empty](https://github.com/jbush001/WaveView/wiki/empty-window.png)

You can bring up a pane to show available signals by clicking the signal toolbar button ( ![search](https://github.com/jbush001/WaveView/wiki/net-search.png) ).  A pane will be displayed on the left.There are two tabs at the top of the window.  The first selects a tree view, which gives a hierarchical view of the design.  Each part of the hiearchy can be opened.  
![search pane](https://github.com/jbush001/WaveView/wiki/treeview.png)


If you want to make signals visible, simply drag them to to the view area on the left. Note that you can select multiple items by holding down alt/command and clicking.  If you drag a parent node of the hierarchy, all children will be dragged as well.

![search pane](https://github.com/jbush001/WaveView/wiki/signals-added.png)

You can also select the search tab.  If you type into the blank, the list will be pared down to show only signals that match some part of the string:

![search pane](https://github.com/jbush001/WaveView/wiki/searchview.png)

These can be dragged as with the other view.

To remove signals from the view, right click and select the delete item _todo: add ability to remove by dragging_



