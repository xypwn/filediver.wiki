# Prerequisites
- Filediver GUI (recent version) with latest ScriptsDist extension
- Blender
- [HD 2 Archive Labelling](https://docs.google.com/spreadsheets/d/1oQys_OI5DWou4GeRE3mW56j7BIi4M7KftBIPAl1ULFw) document

# Basics
Armor sets are basically just a collection of `unit` files. They can be grouped by the archive they are contained in.

# Steps
### 1. Pick an armor set you want to extract (here we'll use the B-01 Tactical armor variation 1). Copy its archive ID.
![image](https://github.com/user-attachments/assets/830c7678-dac3-40f0-97b6-a0f76267886a)

### 2. Open Filediver GUI. In the Type Filter, select "unit".
![image](https://github.com/user-attachments/assets/8d78e311-ebb4-4848-bc52-2cd95b251e7e)

### 3. Open the Archive Filter and paste the archive ID into the search window. Select the archive.
![image](https://github.com/user-attachments/assets/37fa1dab-e1af-4d0a-b9ba-bab7f60db438)

### 4. In the extractor config, under "unit", set "format" to "blend" and check the "single_glb" option.
![image](https://github.com/user-attachments/assets/8b0c1308-8b2d-47ee-ad3a-f27a99881179)

### 5. In the export view, create and select a new folder for the armor set.
![image](https://github.com/user-attachments/assets/45ac83b3-eaf3-414c-beeb-4b0c307aa155)
![image](https://github.com/user-attachments/assets/bbae90eb-e7a1-4b32-aadb-81281646e249)
![image](https://github.com/user-attachments/assets/acf10506-d649-4c17-8a40-32e651eea8ac)


### 6. Check "Select all for export", then click "Begin export" to run the export.
![image](https://github.com/user-attachments/assets/cb7f4a3b-2397-4b7e-bd7e-8bd25877108d)

### 7. Once the export is finished, click "Open output folder".
![image](https://github.com/user-attachments/assets/3ab0214f-6d5d-4b21-bfc8-4e9c90d5047b)

### 8. Open "combined_unit.blend" in Blender. Enable Viewport Shading to see the materials. You can also hide the bones.
![image](https://github.com/user-attachments/assets/7ac3fff7-0c2e-4d9f-837f-0e98bf0c0e08)
