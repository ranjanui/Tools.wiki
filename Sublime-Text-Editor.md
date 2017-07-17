# Shortcut
* Ctrl+ Enter - Insert line after
* Ctrl + Shift + Enter - Insert Line Before
* Ctrl + Shift + Up - Move line up
* Ctrl + Shift + Down - Move line down
* Ctrl + L - Select line
* Ctrl + D - Select Word
* Ctrl + M - Go to start or end of parenthesis
* Ctrl + Shift + M - Select content of current parenthesis
* Ctrl + KK - Delete from cusrsor to end
* Ctrl + K + Backspace - Delete from cursor to start
* Ctrl + ] - Indent current line
* Ctrl + [ - Unindent current line
* Ctrl + Shift + D - Duplicate line
* Ctrl + J - Join current and below line
* Ctrl + / - comment single line
* Ctrl + Shift + / - Block comment
* Ctrl + Shift + V - Paste and indent correctly
* Ctrl + Space - Select next autocomplete
* Alt + Shift + W - Wrap selection in HTML Tag
* Alt + . -  Close HTML Current Tag


# Plugin
## Emmet
* Write faster HTML and CSS
* How to install -> 
1. Installing Package Control
1.1 View > Show Console
1.2 paste and enter -> import urllib.request,os; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); open(os.path.join(ipp, pf), 'wb').write(urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ','%20')).read())

2. Installing Emmet
2.1 CTRL + SHIFT + P -> type install
2.2 Restart

### Shortcuts
* ctrl+ E or Tab
* Element: Div, p, span 
* Element with Id: div#header
* Element with class: div.container
* Child Element: div.container>div.main>.post
* Sibling: h1+h2
* multiplication of element: li*5
* Item Numbering: li.item$*5
* Climb up: header#main^footer
* Grouping: {}
* Adding text to Element E: E{sample text} eg: div{sample text}
 