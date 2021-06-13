# Grid Requirements

tabular-vis.js has the following requirements:

1. Move columns / rows
2. Event handling - events raised for things like column moved, row filter etc
3. Column filtering - ability to filter rows using data specific options
4. Column sorting
5. Custom context menus - display option to display row or column on cell right click
6. Row headers

||Handsontable||||||||||
|-|-|-|-|-|-|-|-|-|-|-|
|Move columns / rows|y||||||||||
|Event handling|y||||||||||
|Column filtering|y||||||||||
|Column sorting|y||||||||||
|Custom context menus|y||||||||||
|Row headers|y||||||||||

## Handsontable
https://handsontable.com/
Issues:
* Event handling: had to downgrade from current version of 9.0.0 to 7.4.2 as code with the event body stops associated action from running, e.g. code in afterFilter stops the filter from working
* Row header height misaligned with rows

