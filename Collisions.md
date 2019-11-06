# Importing

Collision files can be imported from the same menu as DFF files. All the 4 version of COL files are supported. All models imported from the file will be imported into a separate collection. 

Collision Files that are embedded inside a DFF file will be automatically loaded. A new collection will be created for the collision model inside the DFF collection. 
*Note*: The collision collection will be hidden by default.

# Exporting

Only exporting collision files embedded inside DFF files are supported. 

## Exported Objects

Objects you want to be exported should have the object type **"Collision Object"** or "Shadow Mesh"

![](https://i.imgur.com/9FqAc8N.png)

If the object is a mesh, a Collision Object will be exported as **collision mesh** (used for collisions with peds in GTA).

If the object is an empty, the Collision Object will be exported as a **sphere** (used for collisions with buildings in GTA).

*Note:* If you have multiple Collision Meshes/Shadow Meshes, they will be combined into one large Collision Mesh upon export.

## Materials

![](https://i.imgur.com/wGFMCGV.png) ![](https://i.imgur.com/0OsXe8R.png)

Each material of a collision mesh will have the above properties. The properties are available in Materials for a mesh and Object in an empty.

- **Material** - The ID of the material. Affects particles/sounds. [List of materials](http://ce2.steve-m.com/materials.ini)
- **Flags** - The flags of the material. Affects the affected parts (Example: The sphere causes the door_lf to be damaged when  it collides).
- **Brightness**
- **Light**