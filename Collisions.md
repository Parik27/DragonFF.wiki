# Importing

Collision files can be imported from the same menu as DFF files. All the 4 version of COL files are supported. All models imported from the file will be imported into a separate collection. 

Collision files that are embedded inside a DFF file will be automatically loaded. A new collection will be created for the collision model inside the DFF collection. 
*Note*: The collision collection will be hidden by default.

## Map Collisions

The map importer can automatically import and position collisions for map objects. See the [[Map Importer|Map-Importer]] section for more information.

# Exporting

## Exported Objects

Objects you want to export should have the object type **"Collision Object"** or **"Shadow Object."** Shadow objects are generally simplified versions of map geometry that are projected onto their surroundings as a shadow in-game. They must be fully closed meshes to prevent rendering artifacts and are only supported in version 3 of the collision format.

![](https://i.imgur.com/9FqAc8N.png)

If the object is a mesh, a Collision Object will be exported as **collision mesh** (used for collisions with peds in GTA).

If the object is an empty, the Collision Object will be exported as a **sphere** or a **box** dependent on whether "Sphere" or "Cube" is selected as the display type on the empty's data tab. The empty object's scale will determine the collision shape's dimensions on export. The following image shows a map object with a combination of mesh and box collisions.

![image](https://github.com/user-attachments/assets/09040939-fca2-4d26-acd8-33e1ede04e21)

If you have multiple Collision Meshes, they will be combined into one large Collision Mesh upon export when using the export option from the file menu. Alternatively, there is an option on the context menu of a collection for exporting the collection as a collision container.

![image](https://github.com/user-attachments/assets/e10ac0d5-b1f1-4d20-9cc9-911020544452)

This will export each nested collection within as a separate collision definition, all collected within a single exported container file. Most map objects have their collisions collected into a handful of container files grouped by region instead of defining each as a separate file. This export option exists mainly to produce a full collision collection for a map region after changes were made to one or more elements within it. The following image shows what a typical map collision container file looks like in Collision File Editor II.

![image](https://github.com/user-attachments/assets/0505790b-dd7b-44b6-87fc-4bc6fa8a8cd8)

## Materials

![](https://i.imgur.com/f9UDeeL.png) ![](https://i.imgur.com/u5dENhg.png)

Each material of a collision mesh will have the above properties. The properties are available in Materials for a mesh and Object in an empty.

- **Material** - The ID of the material. Affects particles/sounds. [List of materials](http://ce2.steve-m.com/materials.ini)
- **Flags** - The flags of the material. Affects the affected parts (Example: The sphere causes the door_lf to be damaged when  it collides).
- **Brightness**
- **Day Light** - The brightness of dynamic objects like cars and peds that come in contact with the surface during the day.
- **Night Light** - The brightness of dynamic objects like cars and peds that come in contact with the surface during the night.

## Face Groups

![image](https://github.com/user-attachments/assets/5e93fc00-0b61-4ba3-b88c-7ca3aea5c880)

Versions 2 and 3 of the collision file format support face groups for optimization. Faces are grouped by region so the engine can work with a smaller set of faces to check for collision instead of evaluating the whole mesh for every interaction. The option "Display Face Groups" will shade each group with a different color for group visualization on a selected collision mesh object. The remaining properties control face group generation. The default options should work for most cases, but tweaks may be necessary for larger mesh objects.

![image](https://github.com/user-attachments/assets/a25b1bd5-7bf5-4b5a-b94e-7754cf073cc6)

Objects that have been imported and then modified would of course need their face groups regenerated so care must be taken to do so before re-export. Alternatively, the "face group" attribute can be deleted on the object's data tab to remove existing face groups from a mesh.

![image](https://github.com/user-attachments/assets/09e0bc72-be8e-4948-9fdc-93b180800e2f)

## Bounds

You can edit collision bounds in the Collection Properties panel.

![image](https://github.com/user-attachments/assets/1b6bb219-d879-4e02-9523-c4903ee5c09f)

By default, bounds are generated automatically based on collisions in the collection when the **Auto Bounds** option is enabled. To manually edit bounds, you need to disable this option. Collections that don't contain collision objects will not be exported if **Auto Bounds** is enabled.

To display bounds in the Viewport, enable the **Display Bounds** option.

