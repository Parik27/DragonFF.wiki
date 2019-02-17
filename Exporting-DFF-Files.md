# Location

DFF Export menu can be found in `File > Export > DragonFF (.dff)`.

[![File > Import > DragonFF DFF (.dff)](https://i.imgur.com/uu6N51Em.png)](https://i.imgur.com/uu6N51E.png)

# Export Options

Certain settings can be changed for exporting a DFF File. These can be found in the bottom left of the screen by default in Blender 2.8

![Export properties screenshot with custom version set](https://i.imgur.com/rAiiA4T.png) 

| Property | Description |
| --- | --- |
| Mass Export | See below |
| Only Selected | Only the selected objects are exported (children are *NOT* included)
| Version | The game to export the dff for. You can select from presets like Vice City, San Andreas or III, or specify your own version by selecting "Custom" |

# Mass Export

The scripts support an option to mass export DFFs. In the future, this option will be used to export DFFs for IPLs and IDEs.

**Note:** Any translation (movement of an object) you do will be reset. 

The Mass Export uses the collection name to choose the exported DFF name. A collection name `monster.dff` will export to a file with the same name.

**Tip:** All the files imported are automatically added to a collection with their original file name. So if you import multiple files, you can edit them together in the same scene