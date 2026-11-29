# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 02-11-2026
## NAME: Alan Rodger A
## REFERENCE No.: 26014503
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### **Step 1: Create Central Arch**

- **Setup Units:** Open Autodesk Fusion 360, create a new design file, and verify under Document Settings that units are set to Millimeters (mm).
- **Select Sketch Plane:** Click Create Sketch and select the Front Plane (XY plane).
- **Draw Arch Profile:** Sketch the central arch profile with an outer radius of R110mm along with the bottom rectangular undercut slot measuring 120mm wide and 60mm high.
<img width="586" height="383" alt="Screenshot 2026-11-29 145744" src="https://github.com/user-attachments/assets/473c1238-0793-4bdd-85a7-f28012851168" />

\- **Extrude Profile:** Finish the sketch, select Extrude (E), pick the profile, set it to extrude symmetrically to a total width of 150mm, and set Operation = New body.
<img width="342" height="422" alt="Screenshot 2026-11-29 145752" src="https://github.com/user-attachments/assets/befdb418-ea80-4ad4-9c8f-aab376d8663d" />
<img width="632" height="467" alt="Screenshot 2026-11-29 145759" src="https://github.com/user-attachments/assets/836701f8-d252-41f0-93bb-b9fcd1d096a5" />

### **Step 2: Create Base-Flange Using Offset Plane**

- **Create Offset Plane:** Go to Construct > Offset Plane, select the Top Plane (XZ plane) or the bottom reference plane of the arch, and input the required offset distance to position it at the bottom base level. Click OK.
<img width="346" height="276" alt="Screenshot 2026-11-29 145807" src="https://github.com/user-attachments/assets/b997bc58-7d3c-4c9e-91fb-f9a7ab8a645a" />

- **Sketch on Offset Plane:** Select the newly created offset construction plane and click Create Sketch.
- **Draw Base Profile:** Draw the outer footprint of the base plate: an overall length of 420mm with rounded ends of radius R60mm and a total width of 150mm.
- **Extrude Base:** Finish the sketch, select Extrude (E), pick the base profile, extrude it upward to a thickness of 30mm, and set Operation = Join.
<img width="336" height="415" alt="Screenshot 2026-11-29 145814" src="https://github.com/user-attachments/assets/a9f41d2e-142f-478a-9d7b-a4c7a766325b" />

### **Step 3: Create End Holes in the Base Flange**

- **Select Sketch Plane:** Select the top flat surface of the left or right base flange extension and click Create Sketch.
- **Draw Circles:** Draw circles of diameter Ø40mm concentrically aligned with the R60 rounded arc centers on both ends of the flange.
<img width="635" height="297" alt="Screenshot 2026-11-29 145822" src="https://github.com/user-attachments/assets/53c853f5-3d7e-4a0d-bf47-8ad6c1c87b8a" />

- **Cut Extrusion:** Finish the sketch, launch Extrude (E), select both circle profiles, set Operation = Cut, and set Extent = All to bore clean through the 30mm base flange.
<img width="337" height="467" alt="Screenshot 2026-11-29 145828" src="https://github.com/user-attachments/assets/14c54796-295c-411d-9523-326d2471fc60" />
<img width="633" height="460" alt="Screenshot 2026-11-29 145835" src="https://github.com/user-attachments/assets/04911899-bd99-430a-8839-f514786a9b74" />

### **Step 4: Create Central Hole**

- **Select Sketch Plane:** Select the top curved apex face of the central arch dome as your sketch plane and click Create Sketch.
- **Draw Circle:** Draw a circle with a diameter of 20mm centered precisely at the midpoint of the arch.
<img width="635" height="318" alt="Screenshot 2026-11-29 145841" src="https://github.com/user-attachments/assets/59e348aa-c43d-4f40-ba39-f44ec26d94ba" />

- **Cut Extrusion:** Finish the sketch, select Extrude (E), pick the circle profile, set Operation = Cut, and set Extent = All (or through the arch wall down into the internal cavity).

<img width="335" height="465" alt="Screenshot 2026-11-29 145849" src="https://github.com/user-attachments/assets/36fb0507-1ea0-4ab7-8faa-e296f2ad9c66" />
<img width="647" height="496" alt="Screenshot 2026-11-29 145858" src="https://github.com/user-attachments/assets/0f88cedb-779e-44de-86b9-c24424072a55" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:
<img width="1067" height="747" alt="Screenshot 2026-11-29 145915" src="https://github.com/user-attachments/assets/4ecb44d9-93f6-4e20-bf02-a500187b45dc" />

## RESULT:
Thus, 3D model is created from orthographic projection.



