On dektop
---------------
Go into Documents --> OCE --> Config --> edit config.js with your config
<br>
If OCE folder is not in documents create it and in it create Temps folder, Extensions, Config
_______________________
On the browser version
------------------------
Install tampermonkey click add new script and copy this into it
```
// ==UserScript==
// @name         OCE Config
// @namespace    https://okraleditor.glitch.me/
// @version      2024-05-01
// @description  Config for OCE
// @author       Okerew
// @match        https://okraleditor.glitch.me/
// @icon         data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==
// @grant        none
// ==/UserScript==

(function() {
    'use strict';
    // here is you config
})();
```
___________________
Then save this script.
_______________
Example config
-----------------
```
//Toggles dark theme
toggleTheme();
//Sets github token
const token = '{yourtoken}';
```