# Global Changes

Contains settings and features that help around the whole website.

# Table of Contents

- [Global Changes](#global-changes-1)
  - [Hide Location](#hide-location)
  - [Easy Cite](#easycite)
  - [User Notes](#user-notes)
  - [Charicter Counter](#caricter-counter)
- [HF Toolbar](#hf-toolbar)
  - [Enable HF Toolbar](#enable-hf-toolbar)
  - [Stick HF Toolbar](#stick-hf-toolbar)
  - [Quick Links](#quick-links)
- [Rep Changes](#rep-changes)
  - [Rep Charts](#rep-charts)
  - [Quick Rep](#quickrep)
  - [Clickable Rep Links](#clickable-rep-links)
- [Live Preview](#live-preview)
  - [Live Preview](#live-preview-1)
  - [Collapse By Default](#collapse-by-default)

# Global Changes

## Hide Location

Hides your location from the 'Who's Online List'.

Example of a user browsing The Lounge without the feature enabled. "The Lounge" changes on what the user is previewing, and clicking it brings you to what they are looking at.

<img src="http://i.imgur.com/aJAKO3l.png">

After the feature is enabled, browsing a new page will show this on your profile instead of the page you are viewing:

<img src="http://i.imgur.com/tQUwabC.png">

"Unknown Location" will point to https://www.hackforums.net/misc.php. Instead of the page you are viewing at that moment.

*(Original Author: [Emylbus](https://hackforums.net/member.php?action=profile&uid=956054))*

## EasyCite

Adds `cite` button to every page for quick and easy reference.

When the cite button is clicked, a dialogue box will come up, allowing you to easily copy the citation to your clipboard (CTR+C).

<img src="http://i.imgur.com/2JIImbM.png">

- Cite threads, sections, and other pages by using the cite button next to the navigation bar.

<img src="http://i.imgur.com/psl9bkA.png">

- Cite posts by using the cite button in the postbit options.

![](http://i.imgur.com/vVUpOu3.png)

- Cite Thread with Author using the cite button on the first post of a thread.

<img src="http://i.imgur.com/GXuccSs.png" width="450">

---

Having [this](https://hackforums.net/showthread.php?tid=5696924) thread/post cited will give you this text to copy:

```
[url=https://hackforums.net/showthread.php?tid=5696924&pid=55642596#pid55642596][b][Release] HFX: Native Web Extension for Hack Forums [Chrome/FF][/b][/url] by [b][url=https://hackforums.net/member.php?action=profile&uid=1306528]xadamxk[/b][/url]
```

Resulting in something similar to this:

**[[Release] HFX: Native Web Extension for Hack Forums ](https://hackforums.net/showthread.php?tid=5696924)** by **[xadamxk](https://hackforums.net/member.php?action=profile&uid=1306528)**

That was an example output of the script.

## User Notes

User Notes Allows custom profile notes for other users. 

Notes are shown next to the username on threads and profiles in a bubble:

<img src="http://i.imgur.com/Sus1zUB.png">

Click the note label to edit. Only you can see the edits you make to other users.

## Character Counter

Character Counter Adds intelligent character counter to replies.

Counter changes colors based on how many characters you have in the text box.

Color can be sorted by:

- Too low (Red, Less than or equal to 34 characters.)
- Good (Green, 35 Characters or more)
- Clover (Purple, 100 Characters or more)
- Too high (Green, 12000 Characters or more)
- Too high (Blue, 18000 Characters or more)
- Too high (Orange, 24000 Characters or more)

Too low, Good, and Clover is all desired lengths to obtain. Too low is not the minimum or a number of characters you need to have for a post, however, this will help you stop from getting accused of having too short of a message. 

- ![](http://i.imgur.com/nLWajO2.png)

Good is a good starting point for having a what seems like a long post. Some people attribute quantity with quality, so having a longer post than Good will help you out. 

- ![](http://i.imgur.com/nYkhAQn.png)

Lastly, Clover is an award you can obtain in hackforums randomly by posting. To be eligible for the award you need to have a minimum of 100 characters or more. HFX tells you when you reach this threshold for being eligible.

- ![](http://i.imgur.com/svL9WyJ.png)

On the other hand, the Too high thresholds are limits that you want to stay under. There are three limits, L33t (green), ub3r (blue), and Ep1c (orange). Each can be visible by users using the script, however, you should only take account of the warnings that relate to you. 

- ![](http://i.imgur.com/TdXb7Vd.png)

- ![](http://i.imgur.com/ifb7fN8.png)

- ![](http://i.imgur.com/lNS0zrW.png)

Too Low, Good, Clover, Too High ( L33t, Ub3r, Ep1c )

# HF ToolBar

## Enable HF ToolBar

Adds a toolbar with various options to the top of HF. Including the following:

Left side:
- User panel Links
- Top and bottom scroll links

Center:
- Quick PM access
- Custom links (up to 7)

Right side:
- New posts
- Your threads
- Your posts

Example of the Toolbar:

<img src="http://i.imgur.com/duFBEV0.png" width="600">

*click the image to expand, or view the full-sized version [here](http://i.imgur.com/duFBEV0.png)*

## Stick HF ToolBar

The Stick HF ToolBar Sticks the toolbar to the top of the screen, so you'll always have access to your shortcuts.

<img src="http://i.imgur.com/tR1xVB7.png" width="600">

*click the image to expand, or view the full-sized version [here](http://i.imgur.com/tR1xVB7.png)*

## Quick Links

Allows you to add shortcuts to the top of HFTB for quick access to the forum. You can edit the links through the plugin's menu.

<img src="http://i.imgur.com/d1CXzPj.png" width="400">

The name column determines what the text is going to display as on the overlay, while the link column is what the matching name will refer to.

# Rep Changes

## Rep Charts

Display graphical information based on the users shown rep. 

<img src="http://i.imgur.com/R99gRur.png" width="600">

The chart works on any page of the user's reputation and displays charts for

- Overall reputation percentage
- A timeline for all of the user's reputation. Sorted by the past week, the past month, and the past 6 months.

## QuickRep

Allows you to give users reputation from a post or private message by using a button. The button is located at the users postbit and looks really similar to a [Pm From Post](https://github.com/xadamxk/HFX/wiki/Private-Message-Changes#pm-from-post).

<img src="http://i.imgur.com/tXXAlL0.png" width="400">

*Fullsized version [here](http://i.imgur.com/tXXAlL0.png)*

Uses the notification API to display alerts when you rep'd a user from QuickRep.

![](http://i.imgur.com/YFcX6Ro.png)

## Clickable Rep Links

When people leave reputation on someone's page with a link, it will hyperlink it to the link specified if this feature is enabled. 

# Live Preview

## Live Preview

A live WYSIWYG viewer for threads and posts.

Supported Pages: 

- Quick Reply
- Full Edit
- New Reply
- Thread Compose
- PM Reply

<img src="http://i.imgur.com/SBPsjmW.png" width="600">

Collapsable View: Allows you to hide the Live Preview output via a small button. You can find the small button in the top right corner of the box. 

![](http://i.imgur.com/mby64lV.png "Collapsable view")

## Collapse By Default

If enabled, the Live Preview will collapse by default upon loading.

Visibility can be toggled by clicking the collapse icon.
