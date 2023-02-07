On left-hand side you get a tree-view of the games folder structure, here you can find all the textures for graffiti etc.

Graffiti is in `engine/textures/tag_art`

Character textures are in `engine/Meshes/Chars`

![Main interface](https://user-images.githubusercontent.com/3266252/217240387-b7ef681a-d924-4be0-af70-4774ac85ce6d.jpg)

Click in the tree to navigate the textures

`.st` texture files can be exported to DDS, PNG, JPEG, BMP or GIF by using the Export button.

### Replacing textures
Once you know which texture you want to replace, follow these steps:

1. Export the texture to a DDS file

![Texture view, export](https://user-images.githubusercontent.com/3266252/217240447-361c8005-8a71-431c-9c5b-c1eaea1cac4b.jpg)

2. Edit the DDS file with your image editor

Personally I use [Paint.NET](https://www.getpaint.net/)

When saving the DDS use the same texture compression mode (DXT#) and the same resolution.

![Editing texture in Paint.NET](https://user-images.githubusercontent.com/3266252/217240464-871493ea-8c28-430f-8c63-5b02588fa726.jpg)

3. Click the "Replace in-game" button and choose your edited DDS file, the preview will update to your new texture.

Done, you can now launch the game and see your changes.

![Shows the replaced texture in-game](https://user-images.githubusercontent.com/3266252/217240546-dbd7c173-8a1a-4d7a-a5e4-276de8ad3df7.jpg)

### About graffiti textures
Each graffiti piece has 3 textures with it, they used for outline, work in progress, and completed piece.

They're named as `_f` (filled), `_u` (unfilled) and `_s` (outlined) respectively. Variants are numbered (eg. `f1`, `f2`, `f3`)

![Explains the 3 different texture files for graffiti](https://user-images.githubusercontent.com/3266252/217240599-4f7a45ed-48ca-422d-a4d7-e96d10428ba1.jpg)
