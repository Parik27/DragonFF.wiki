# Introduction
To create a Static Prelight, we need to use _Vertex Colors_. the program will apply the desired color to the vertices/faces.

To find a list of vertices recorded in the color model, go to the _Object Data_ tab, which is located on the right side of the working window, and after scrolling a little below you will find a list with recorded _vertex colors_.

Here, the colors of the object's vertices are saved (“+” creates; “-” deletes):
1. Day light.
2. Night light.

![Example](https://imgur.com/W50w0wD.png)

**Note:** A strict order is observed here, the first is responsible for daylight, the second is for the night, and the name of the recorded peaks does not affect anything (in the screenshot I renamed them (_Day, Night_) for more understanding)!

# Let's start!
For example, I will show it on a simple model.

![Test model](https://imgur.com/WMP5BMA.png)

Go to the tab on the right called _Object Data_, find the _Vertex Colors_ list there and delete everything (select an item from the list and click on the "-" button).

![Delete all vertex coolors](https://imgur.com/4K8S8RR.png)

_You must have a clean list._

Add two items to this list.

**Tip:** The first item - daylight, the second item - night lighting.

![Item list](https://imgur.com/R4UtDTF.png)

### Daylight

Select the first item and go to _Vertex Paint_ mode.

![Go to Vertex Paint mode](https://imgur.com/LMjqzIm.png)

Go to face selection mode.

![Go to face selection mode](https://imgur.com/gkopCBt.png)

Select all faces (key **A**).

Choose the color for the faces.

![Select color](https://imgur.com/PfeAdRp.png)

![Color circle](https://imgur.com/NQvkBYI.png)

Now, in the sense of brightness (right column), select a darker shade of white (choose to your taste).

![Select dark shade](https://imgur.com/V3BzMEY.png)

Now press the “Shift + K” hotkey (_Paint → Set Vertex Color_) and this color will be applied to the selected faces.



### Nightlight

In the tab **Object Data → Vertex Colors** select the second item in the list (type of night lighting)

![Select night col](https://imgur.com/Npoez99.png)

And now in the **Vertex Paint** mode we do exactly the same as with daylight.

I will paint the object in a darker color so that the object does not glow at night, and leave only the windows bright.

![Night object](https://imgur.com/srZqYmd.png)

Bake the textures in the same way as I showed above.

After baking, you can export the model in the **.dff** format `File → Export → DragonFF DFF (.dff))` .

# Test in the game

Daytime

![Daytime object](https://imgur.com/xYtaEgf.png)

Night time

![Night time object](https://imgur.com/rhiyvZg.png)