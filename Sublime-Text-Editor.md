# Shortcut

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
 