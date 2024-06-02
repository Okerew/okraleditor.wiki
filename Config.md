On dektop
---------------
Go into Documents --> OCE --> Config --> edit config.js with your config
<br>
If OCE folder is not in documents create it and in it create Extensions, Config
_______________________
On the browser version
------------------------
Create a new tab and add to it your config
<br>
Then go into settings --> Config Save
________________________
Example config
<iframe width="560" height="315" src="https://www.youtube.com/embed/fhJJyKpZbAg?si=16ik1OsxXmdciWBO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
-----------------
``` js
//Toggles dark theme
toggleTheme();
//Sets github token
const token = '{yourtoken}';
//Sets keyboard_mode to vim
keyboard_mode = 'vim';
//Sets font family 
fontFamily = "monospace";
//Sets font size
fontSize = "15px";
//Light theme
light_theme = 'chrome';
//Dark theme
dark_theme = 'monokai';

//Keybinds for desktop
function runCodeKeyboard() {
    // Get the runModal element
    var runmodal = document.getElementById("runModal");

    // Toggle its display style
    if (runmodal.style.display === "block") {
        runmodal.style.display = "none";
    } else {
        runmodal.style.display = "block";
    }
}

document.addEventListener('keydown', function(event) {
    if (event.ctrlKey && event.shiftKey && event.code === "KeyR") {
        runCodeKeyboard();
    }
});

function gitKeyboard() {
    // Get the runModal element
    var runmodal = document.getElementById("gitModal");

    // Toggle its display style
    if (runmodal.style.display === "block") {
        runmodal.style.display = "none";
    } else {
        runmodal.style.display = "block";
    }
}

document.addEventListener('keydown', function(event) {
    if (event.ctrlKey && event.shiftKey && event.code === "KeyG") {
        gitKeyboard();
    }
});

function fileKeyboard() {
    // Get the runModal element
    var runmodal = document.getElementById("fileModal");

    // Toggle its display style
    if (runmodal.style.display === "block") {
        runmodal.style.display = "none";
    } else {
        runmodal.style.display = "block";
    }
}

document.addEventListener('keydown', function(event) {
    if (event.ctrlKey && event.shiftKey && event.code === "KeyF") {
        fileKeyboard();
    }
});

document.addEventListener('keydown', function(event) {
    if (event.ctrlKey && event.shiftKey && event.code === "KeyT") {
        toggleTheme();
    }
})

document.addEventListener('keydown', function(event) {
    if (event.ctrlKey && event.shitKey && event.code === "KeyA") {
        addTab();
    }
})

```