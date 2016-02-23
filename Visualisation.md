## Webinterface creation
The web interface can be created without any html or php or other programming language knowlegde! Visualisations, widgets and graphs can be added, moved or deleted in an instant without a single line of code.

Within the KNXcontrol web interface there is a PageBuilder section which is a WYSYWIG editor for the KNXContol visualization.

Before the first use the the permissions of files visualisation/menu.html and visualisation/pages.html must be set to 777 to allow PageBuilder to write to these files. After that no more coding, you can build your visualisation from you's smartphone or tablet.

In the PageBuilder section you can add menu sections, pages, page headers, page sections and widgets. These will me formatted in a beautiful and easy to use layout. The layout is seved to the mysql database as a JSON string whenever you change something so saving is not required. When you are pleased with your layout and filled in all required items you can publish it to KNXControl and it's ready to use.

The JSON representation can also be exported to your local machine or imported from your computer to enable remote preparation of layouts and passing of layouts.

Of course you can always manually edit the pages and menu section to create different layouts. Or you could simply modify the PageBuilder or widget scripts and create a pull request so everyone can enjoy your work.

Below are some screenshots of the PageBuilder and the result
![Screenshot](https://raw.githubusercontent.com/BrechtBa/knxcontrol/master/data/Screenshots/pagebuilder.png)
![Screenshot](https://raw.githubusercontent.com/BrechtBa/knxcontrol/master/data/Screenshots/pagebuilder_widget.png)
![Screenshot](https://raw.githubusercontent.com/BrechtBa/knxcontrol/master/data/Screenshots/example.png)