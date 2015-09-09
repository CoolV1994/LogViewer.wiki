![LogViewerTabs.json and LogViewerRules.json](http://i59.tinypic.com/2i92w7r.png)

The configuration may seem intimidating at first, but it is pretty simple once you understand.

# Tabs

As seen on the Left side of the image, the Log Viewer tabs file contains a list of tabs and the tab IDs for the default and all tab.

The options for a tab are the Name for the tab and if you want player list in that tab.

```
    {
      "name": "Chat",
      "playerList": true
    }
```

The all tab is the tab that shows the entire server log before sorting.

The default tab is the tab that shows the log that did not match any of the rules.

The numbers shows on the picture represent the tab IDs for the all and default tab, as well as the rules files.


# Rules

The rules file consists of 5 lists of rules in the order by which they will be processed.

These processing lists are Skip, Regex, Index, EndsWith, and Contains.

If a line contains text matching the _Pattern_ of a rule in the Skip list, it will be ignored.

If a line matches a rule in the other lists, it will be sent to the specified tab in that rule.
- Rules in the Regex list will use Regex pattern matching.
- Rules in the Index list will look for text _Pattern_ at the position of _Index_.
- Rules in the EndsWith list will check if that lines ends with _Pattern_.
- Rules in the Contains list will check to see if that line has text _Pattern_ in it.

The setup for a rule is:
```
    {
      "tab": 2,                       <-- Tab ID
      "pattern": "Async Chat Thread", <-- Pattern to look for
      "index": 12,                    <-- If in index list, look for pattern at position
      "colorPlayers": true,           <-- Each player has their own color?
      "usernamePrefix": "<",          <-- Text right before username, skip if not coloring
      "usernameSuffix": ">"           <-- Text right after username, skip if not coloring
    }
```