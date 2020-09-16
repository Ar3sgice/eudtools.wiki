### How to use this EUD Tool

For most of the cases, select the category and traits to edit, and fill in the Object and Value fields.

Press the arrow next to the Value field, and it will generate text EUD triggers.

Put text triggers in SCMDraft and it's done.

![](https://raw.githubusercontent.com/Ar3sgice/eudtools/master/Include/Wiki/FillTheseFields.jpg)

The text area to the right is a reference box for various object IDs. Or otherwise you can refer to DatEdit and Firegraft.

### Batch editing

Fill in comma-separated number arrays to generate many triggers at once.

For example, this trigger will set Command Center (106), Barracks (111), Factory (113) and Starport (114) unit dimensions to 11x11 (5 to each direction).

![](https://raw.githubusercontent.com/Ar3sgice/eudtools/master/Include/Wiki/FillTheseFields2.jpg)

Protip: If you are using a spreadsheet to design the map, you can generate these lists using TEXTJOIN.

![](https://raw.githubusercontent.com/Ar3sgice/eudtools/master/Include/Wiki/Spreadsheet_Textjoin.jpg)

### Setting Text

Fill in text with ""s to edit text. The text will be automatically converted to UTF-8 encoding.

For example, these triggers will detect if the current room name is "Sunken D #x2".

![](https://raw.githubusercontent.com/Ar3sgice/eudtools/master/Include/Wiki/FillTheseFields3.jpg)

(For single player and LAN, the room name is the same as user name)

