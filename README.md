# FluentBird
> [!NOTE]
> **Also check out [🦊FluentFox](https://github.com/Deathbyteacup/fluentfox)**: Fluent Design and Mica / Acrylic for Firefox.
<p align="center">
  <picture>
    <source srcset="https://www.dannyking.co.uk/github/fluentbird-logo-dark-2.png?cb=1" media="(prefers-color-scheme: dark)">
    <source srcset="https://www.dannyking.co.uk/github/fluentbird-logo-light-2.png?cb=1" media="(prefers-color-scheme: light)">
    <img src="https://www.dannyking.co.uk/github/fluentbird-logo-light-2.png" alt="FluentBird Logo" style="width:50%;">
  </picture>
</p>

FluentBird is a userChrome.css theme for Mozilla Thunderbird, that implemenets Windows 11 Fluent Design and Mica / Acrylic transparency materials.

Created by Danny King - www.dannyking.co.uk

Released under the MIT License

<p align="center">
  <img src="https://www.dannyking.co.uk/github/fluent-preview-2a.png" alt="FluentBird Screenshot" style="width:90%;">
</p>

---------------------------------------------------------------

Features
--------
- Implements Fluent Design styling in Thunderbird
- Supports both dark and light modes (system theme)
- Enhances and highlights Mica transparency on Windows 11 systems

There may be some bugs and issues, specifically when using operating systems other than Windows 11. 
If reporting an issue, please use the report templates, including the OS and version you're using, the version of Thunderbird, and any specific settings related to the bug. 
Thanks!

2.0.1 Release Notes
--------
- NEW: Added dynamic loading animation and graceful fade-in on app start, hiding various window-redraws, using Windows 11 loading throbber.
- Fixed: Add Account button in Account Settings now shows a white icon
- Added: Fluent icons for the remaining menu bar items, including the Events and Tasks and Help menus
- Added: Fluent icons for Customize in the message header More menu and Hide Message List Header

2.0.0 Release Notes
--------
FluentBird 2.0 has arrived, this is a major update to the theme with brand new icons and deeper styling that goes further than the previous versions. It now includes Fluent styling app-wide.
As this is a major update, please download all icons, and note there is now a new userContent.css file that must also be included.

- Added: Fluent icons in right-click menus across Thunderbird, including mail, folders, compose, address book, calendar, tasks, chat and the menu bar
- Added: On/off menu items like Favourite Folder and Menu Bar show a Fluent icon that turns blue and filled when on
- Added: Acrylic right-click menus and drop-downs (Windows 11)
- Added: Mica on the folder list and the Calendar, Tasks and Chat sidebars (Windows 11)
- Added: Fluent icons replace Thunderbird's built-in icons throughout the app
- Added: Full-colour Fluent tab icons
- Added: Fluent icons on the Account Central page
- Added: Fluent styling for Settings, Account Settings and Add-ons
- Improved: Right-click menus redesigned with rounded corners, roomier items, subtle hover and cleaner dividers
- Improved: Unread emails now have a blue sender name, blue accent bar and bold subject and date
- Improved: The message list now has full-width white rows, single dividers and a soft grey background
- Improved: The message counter at the top of the current folder / inbox is now a small, stylish pill beside the folder name
- Improved: Quick Filter design refined, now shows when it's on with a filled blue icon instead of a seperate indicator
- Improved: New mail window redesigned with Fluent icons, Fluent text fields, tidier spacing, an a minimalist header area and a filled blue Send button
- Improved: Address book now uses Fluent icons, with rounded rows and a selection marker
- Improved: Calendar has a Fluent Day/Week/Month switcher, rounded events and Fluent icons
- Improved: Tasks restyled with round completion circles, larger rows and better spacing
- Improved: Task filters are better spaced
- Improved: Chat has rounded rows, a subtle selection and a Fluent message box
- Improved: Segoe UI Variable font and Fluent's text sizes have been applied throughout
- Improved: Fluent blue accent, neutral greys, consistent rounded corners, smooth hover effects and keyboard focus rings across the app
- Improved: Selected folders show a Windows 11-style blue marker
- Improved: Notice bars above emails (like the privacy notice) now have fluent icons, and the appearence refined
- Improved: Dark mode improved - icons are bright and readable, and sidebars stay distinct from the rest of the window when it isn't focused
- Fixed: Text in the main window no longer looks faded

Credits
--------
FluentBird uses Fluent Design icons provided by Microsoft, licensed under the MIT License. 
Copyright (c) Microsoft Corporation.


---------------------------------------------------------------

Setup Instructions
------------------

1. Copy the included files to the `chrome` folder in your Thunderbird profile directory:
   - Click on Help > Troubleshooting information
   - Scroll down to "Profile Folder" under "Application Basics" and click "Open Folder"
   - Create a new folder named `chrome` inside this folder, if it does not already exist
   - Place the userChrome.css file and all folders into the 'chrome' directory
   
2. Enable custom CSS themes
   - Open Thunderbird  
   - Go to **Tools** > **Account Settings**
   - Scroll to the bottom of the **General** tab
   - Scroll down to the bottom and click the **Advanced** button  
   - Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`
   - Search for `widget.windows.mica` and set it to `true` (Windows 11 ONLY)
   - Search for `widget.windows.mica.popups` and set it to `2` (Windows 11 ONLY)

3. Make sure no other theme is selected in Thunderbird settings.
   *Do not* select Light, Dark, or any theme from the Thunderbird extension store.
   The theme must be set to "System Theme" or simply unselected.
   
4. Restart Thunderbird.

---------------------------------------------------------------

Known Issues
------------
- Untested on Mac and Linux (should work, but without Mica).
- Report issues via the GitHub repository.

Also, note that some areas of ThunderBird are rendered outside of the influence of userChrome.css in a "Shadow DOM" - as such, it is not possible to fully theme all elements of Thunderbird.

- The mail section is fully themed, as is the general window chrome. The Contacts, Calendar, Tasks and Chat functions have limited themeing in some areas.
- It isn't possible to style the new message / reply message window, or any other pop-up windows.
- As they are entirely contained within a Shadow DOM, it is also not possible to theme the settings areas.

---------------------------------------------------------------

Questions?  
Check the GitHub repo or open an issue there. Enjoy!
