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