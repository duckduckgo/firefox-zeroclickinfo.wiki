To make sure everything works as expected these steps are to be followed before releasing a new version:

### Update

Prior to trying the new version make sure you have the old one installed (you can usually get it from https://addons.mozilla.org/en-US/firefox/addon/duckduckgo-for-firefox/).

After updating the new extension should preserve the options set before (e.g. DuckDuckGo should be the default).

### Installation

Install the extension from
https://github.com/duckduckgo/firefox-zeroclickinfo/blob/master/build/ddg_for_firefox.xpi?raw=true


### After installation

- The autocomplete should be avaiable in the Awesome bar 
  - test by typing 'speed of light' to the location bar

- DGG should be the default search engine
  - DDG icon should be in the right top searchbar
  - any search from the location/awesome bar should lead to DuckDuckGo

- There should be a popup button in the top right corner with DDG icon

- Answers should be available in Google/Bing
  - it should be visible at
    https://encrypted.google.com/search?hl=en&q=Gabriel%20jWeinberg

- Context menu answers should be available 
  - test by highlighting any meaningful term and use right click. The
    'Ask Dax' item in context menu should change to answer from the ZCI
    API

- Hotkey should be installed
  - test by pressing Command+Option+G on Mac, Alt+G everywhere else


Popup:

- searching from the popup (opened by hotkey or clicking on the icon)
  should lead you to DuckDuckGo SERP page with the term you searched for

- clicking on checkboxes should do what you'd expect them to do
  - there is a known bug when you enable and disable the 'DDG as
    default' option -- it will very probably warn you that DDG is
    already present in the system.

- clicking on bang buttons should add bangs to the query


### On uninstall

- the extension should clean up the search engine
  - both the top right search and the location bar search should point
    to what they did before you installed the extension (presumably
    Google)
