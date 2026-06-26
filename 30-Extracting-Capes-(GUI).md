# Prerequisites
* [Filediver GUI](https://github.com/xypwn/filediver/releases/latest) with latest ScriptsDist extension
* [Blender](https://www.blender.org/download/)

# Basics
Capes all use one of the same two models (`unit`) in game. The only difference is the textures that get applied. Every cape has its own archive which contains all the textures that override the default Foesmasher cape.

When you select a cape model and a cape's archive, Filediver will extract the textures for that cape and apply them to the exported model.

# Steps
### 1. Open Filediver GUI. In the Archives filter search for the cape you want to extract. In this example we'll extract the "Thundering Hooves of Loyalty" cape. Select the archive.
<img width="641" height="366" alt="image" src="https://github.com/user-attachments/assets/9cae27fc-6f5d-4dff-9921-af29e6689b5a" />

### 2. Close the Archives filter window and select one (or both) of the cape units in the file browser. The `medium_cape` is used for light and medium armors, and the `shock_trooper_cape` is used for heavy armors.
<img width="468" height="431" alt="image" src="https://github.com/user-attachments/assets/4f51fed1-37fa-4707-b8b8-6c5aae9343f4" />

### 3. In the Export tab, click on the Output directory and create a new folder for the export.
<img width="463" height="426" alt="image" src="https://github.com/user-attachments/assets/f3724ad6-5033-4a1a-9ebb-34c5ebb8ba9e" />

### 4. In the Extractor config tab, ensure the Model format is set to "blend" and the Unit -> SingleFile toggle is enabled.
<img width="470" height="691" alt="image" src="https://github.com/user-attachments/assets/908d1c13-4385-4c9d-b93e-a9e57bd3669f" />
<img width="466" height="353" alt="image" src="https://github.com/user-attachments/assets/c9c9e070-7b37-4f9c-a913-42a2603cbd0f" />

### 5. Return to the Export tab and click "Begin export"
<img width="466" height="544" alt="image" src="https://github.com/user-attachments/assets/9b77842e-f58d-4cea-a6c6-d9317d73be0c" />

### 6. In the folder you selected there will be a combined_unit blend file.
<img width="646" height="120" alt="image" src="https://github.com/user-attachments/assets/bfc495d3-40dd-4f2d-90f2-c258e8b0b659" />

#### 6.5. If not, you may have forgotten the Unit -> SingleFile toggle, and the capes will be in the `content/fac_helldivers/capes/` folder inside your selected folder.

### 7. Open the blend file and change Viewport Shading to Material Preview to see the textured cape.
<img width="917" height="641" alt="image" src="https://github.com/user-attachments/assets/7960618b-5731-4c0a-89d9-7b0369f1277b" />

### 8. The cape will have several LOD meshes exported alongside it. The full detail mesh is called `g_medium_cape` or `g_shock_trooper_cape`. Hide the others to see the fully detailed mesh.
<img width="911" height="590" alt="image" src="https://github.com/user-attachments/assets/7a0afb1e-0003-4f4f-ac0d-703c6d7a30a7" />

# Tips
* You can select multiple cape archives to export - additional capes will be added as glTF Variants. Press `n` in the 3D Viewport to open the sidebar containing the Variants menu. Select the Variant you want to view and click Display Variant to switch capes.
<img width="911" height="595" alt="image" src="https://github.com/user-attachments/assets/7f8653f2-b994-4bdb-af48-4ff7ee9836ca" />
<img width="660" height="589" alt="image" src="https://github.com/user-attachments/assets/b473c63e-68eb-4230-8a20-e8d2d49bd8b1" />

## Known Issues
* A couple of capes do not work correctly with the material - the Ingress-81 cape specifically does not display correctly
* The game has a few unused capes with the same names as real capes. Beacon of Mercy is one such case in version 01.006.300, there may be others in later versions.
