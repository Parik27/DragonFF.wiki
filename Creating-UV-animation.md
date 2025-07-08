# Introduction

**UV Animation Dictionary** is a special section in the DFF designed to change the texture UV coordinates over time. To create UV animation, you need to properly set up material for your mesh object. Below are step-by-step instructions.

# Set Up Material

1. Enable `UV Animation` in the DragonFF material properties.

![1](https://github.com/user-attachments/assets/807a2406-3571-479c-8e77-9ae0cb28acc6)

2. In the `Shader Editor`, add two nodes:
* **Texture Coordinate** (`Shift + A` → Input → Texture Coordinate)
* **Mapping** (`Shift + A` → Vector → Mapping)

3. Connect them as follows:

* Connect the `UV` output of the `Texture Coordinate` node to the `Vector` input of the `Mapping` node.
* Then connect the `Vector` output of the `Mapping` node to the texture node (e.g., Image Texture).

4. To animate:
* Select the `Mapping` node.
* Insert keyframes (`I`) for its `Location` and `Scale` fields.

![2](https://github.com/user-attachments/assets/cffa901f-99da-4c49-9eec-6362c05fc324)

**Note:**
* Only Location and Scale fields can be animated.
* The Z-axis is ignored.

# Create Keyframes for UV Movement
1. Switch to the **Timeline** or **Action Editor**.
2. Select the `Mapping` node.
3. For each parameter (`Location`, `Scale`), set desired values and press `I` to insert keyframes.
4. Repeat at different frames to create movement on UVs.

![3](https://github.com/user-attachments/assets/6950793f-c6f8-4ae2-9232-a10a03299e5a)

**Important:** only `Linear` and `Constant` interpolations are allowed.
