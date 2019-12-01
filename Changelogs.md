# Version 00120
### Core / Various
    - Added (path) to listfs() - It can now output the contents of a path directly
    - Removed automatic embedding of helper.css through helper.js - Developers are now supposed to embed both
    - Fixed some SVGs
    - Updated preload.html
    - Updated some outdated links
    - Added dark scrollbar to Darkmode

### CMD
    - Removed toggledevmode command

### Soft Excel
    - Added helper.css

### Explorer
    - Added helper.css
    - Changed from unknown_file.png to unknown_file.svg

### Startmenu
    - Added helper.css

### Hype Chat
    - Added helper.css
    - Added Altbar
    - Changes to CSS

### Notepad
    - Added helper.css

### Paint
    - Added helper.css

### Paint32x32
    - Added helper.css

### Settings
    - Added helper.css

### Simple Cookieclicker
    - Added helper.css

***
# Version 00110
### Core / Various
    - Replaced some PNGs with SVGs
    - Changed the MainOS Logo
    - Changed old version type(mainos.versionlt) id to 0CC, where it will stay from now on. Will be removed entirely soon
    - Removed dir and lang from html in index.html
    - Code optimisations in index.html
    - Removed all traces of the Midi engine
    - IOFS: Code optimisations
    - IOFS Generator: Optimisations
    - TTS: Code optimisations
    - Removed unused progreg.js and progreg.min.js
    - Removed unused helper.js and helper.css
    - Moved from normal style.css to style.scss
    - Added helper.css
    - Added helper.js - Developers are supposed to include it into their programs
    - Added Darkmode v2, which currently automatically switches to darkmode, if your host system is set to use darkmode and your browser supports it
    - Added variables --font --themecolor --black --black2 --black3 --black4 --black5 --hovercolor --hovercolornontransparent --beige --beige2 --beige3 --beige4 --altbarheight --altbarcolor to helper.css
    - Decided to switch from blueish hover colors to a uniformly orange color
    - Added setting 'hovercolor' and 'hovercolornontransparent'
    - Dropped support for Internet Explorer entirely

### Explorer
    - Updated image paths
    - Code optimisations
    - 'closed' Details in sidebar
    - Added helper.js
    - Added Darkmode v2
    - Removed sidebar on the left side because it did not bring any functionality
    - Code cleanup
    - Some improvements to CSS

### Desktop 
    - Changed to --hovercolor as the hover color
    - Changed the style for the link to the project website

### Startmenu
    - Code optimisations
    - Switched to style.css from style.min.css
    - Added Darkmode v2
    - Removed support for Darkmode v1

### CMD
    - Code optimisations

### Notepad
    - Code optimisations
    - CSS improvements
    - Added helper.js and so Darkmode v2

### Settings 
    - Added Setting for Darkmode v2
    - Added Darkmode v2
    - Added Setting for Hover Color and Hover Color (Non Transparent variant)

### Hype Chat
    - Added helper.js
    - Removed unnecessary CSS to make Darkmode v2 work

### Soft Excel 
    - Added helper.js and Darkmode v2
    - Added Altbar
    - Improved column 'generation'
    - Minor CSS improvements
    - Removed Easter Eggs

### Paint 
    - Added helper.js
    - Added Darkmode v2
    - Changed Lightmode design
    - Added Altbar

### Paint32x32
    - Switched to script.js and style.css from script.min.js and style.min.js
    - Added helper.js
    - Added Darkmode v2
    - Changed Lightmode design
    - Added Altbar 

### Simple Cookieclicker
    - Added helper.js and so Darkmode v2
    - Slightly changed CSS to make Darkmode work properly

***
# Version 00100
### Core / Various
    - Fixed Filepaths in Notifications
    - Added Notification Log
    - You can now open .log Files with Notepad when using Explorer
    - Added year, month, day, date, time and full to settings.time
    - Added setting for language
    - Added setting for German TV stations (Available only, when language is set to German)
    - Added ZDF and KiKA as German TV stations
    - Added current language to Taskbar
    - Added button to the MainOS website
    - Switched from style.min.css to style.css
    - Switched from script.min.js and script_async.min.js to script.js and script_async.js
    - Switched from vars.min.js and iofs.min.js to vars.js and iofs.js
    - Switched from createiofs.min.js to createiofs.js
    - Removed some temporary stuff to fix specific versions from iofs.js
    - Removed 'Use strict' from some js files

### Explorer:
    - Switched from explorerstyle.min.css to explorerstyle.css
    - Switched from innerexplorer.min.js to innerexplorer.js

### CMD:
    - Switched from scripts.min.js to scripts.js
    - Added title 'CMD'

### Colors:
    - Some code cleanup
    - Removed test achivement
    - Switched from imgstyle.min.css to imgstyle.css
    - Added title 'colors'

### Hype chat:
    - Switched from style.min.css and script.min.js to style.css and script.js
    - Changed title to 'Hype chat'
    - Removed HTML lang and dir

### Notepad:
    - Switched from notepad.min.css and notepad.min.js to notepad.css and notepad.js
    - Some code cleanup

### Notifications:
    - Changed empty title to 'Notifications'
    - Changed from style.min.css to style.css
    - Removed HTML dir 

### Paint (Not Paint 32x32):
    - Switched from paint.min.css and script.min.js to paint.css and script.js
    - Some code cleanup
    - Added title 'Paint'
    
### Settings beta:
    - Switched from style.min.css to style.css
    - Some code cleanup

### Simple Cookieclicker:
    - Added title 'Simple Cookieclicker'
    - Switched from scripts.min.js to scripts.js
    - Some code cleanup


***
# Version 00090
- Defined position for content div and redefined height and width
- Added setting 'Big Buttons'
- Added setting 'Fullscreen by default'
- Started developing Theme Builder
- Added setting.userpath
- Added setting.userdata
- Added function jsoncombine()
- Added class program.id to program iframes
- Added function wait(), which halts the entire system for x ms. Might be updated so the system won't hang. Max waiting time is 500ms.
- Fixed Autostart
- Made the notification from Colors work with the new notification system
- Added notifications
- Reassigned function alert() to notification(), to enhance user experience, though this might not work sometimes.
- Variable --font is now automatically set in programs. Due to security policies, you still shouldn't rely on it.
- Added possibility to limit max running instances of a program with maxopen - The highest you can define is about 100
- Configured notifications and Start Menu to a instance limit of 1
- Removed old notification system