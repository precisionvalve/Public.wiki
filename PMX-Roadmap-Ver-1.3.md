
<img width="442" height="72" alt="image" src="https://github.com/user-attachments/assets/742dd4c3-3c5c-4944-8856-4e1317b9e0f3" />


# PathMaster X Roadmap  
**Version 1.3.0.0**  
**Timeline: End Q1 2026**  

Click 📁 for more detail

---

<!---------------------- Vision Inspections Tool ------------------------>  
<details>
<summary><h3>📁 Vision Inspection Tools</h3></summary

- Image Processing  
  - Brightness, Contrast, Gamma  
  - Color Plane Extraction (RGB, SHV, HSL)  
- Pixel Thresholding (Count, Pass/Fail)  
  - Color Threshold (RGB, SHV, HSL)  
  - Grayscale Threshold  
- Lookup Tables  
- ROI  
  - Multiple Regions  
  - Include
  - Exclude  
- Edge Detection  
  - Straight  
  - Circle  
  - Arc  
- Blob Analysis  
  - Center of Mass Location  
  - Area  
  - Circularity  
- Morphology (with hole fills)  
  - Erode, Dilate  
  - Remove Small Objects  
  - Remove Large Objects  
  - Remove Border Objects  
- Coordinate System / Reference Points  
- Measurement Tool  
- Custom Overlays  
- Log Resulting Image  

---
</details>

- Inspect for Absence or Presence of material


<!---------------------- Process Elements ------------------------>  
<details>
<summary><h3>📁Process Elements</h3></summary>

- Production UI (Support with Multi View Dialog)
- Support for Multiple Workspaces  
- Support for Multiple Workflows  
- Multi-Zone Capability  
- Shuttle (Manual)  
  - Single
  - Dual
- Dual Lane Conv  
- Loop Structure

---
</details>  

* Multiple Conveyor Zone (Inlet, Outlet Buffers)
* Manual Shuttles (Left, Right)
* Multi Lane Conveyors Lane (Front/Rear, Return)


<!---------------------- Path Tool ------------------------>  
<details>
<summary><h3>📁 Path Tools</h3></summary>
  
- Teach Consecutive Point (Lines, Arcs) “Poly Teach Mode”  
- Program Level Geometry Transformations  
- Program Level Standby Location  
- Multi Select / Edit Surface Reading Tool Height  

---
</details>  

* Consecutive Teach Mode
* Program Rotate / Mirror
* Program Level Standby Location
* Multi Select / Edit Surface Reading Tool Height


<!---------------------- Communications ------------------------>  
<details>
<summary><h3>📁 Communications</h3></summary>

- Modbus Network Support  
- Hermes Protocol Support IPC9852 Ver 1.6

---
</details>  

- Multiple Watlow Heaters
- Hermes SMEMA Interface

<!---------------------- Popup Dialogs ------------------------> 
<details>
<summary><h3>📁 Popup Dialogs</h3></summary>

  - User Input  
  - Interim Custom Popup Dialogs for Production UI

---
</details>  

- User Input

<!---------------------- Drivers ------------------------> 
<details>
<summary><h3>📁 Hardware Support</h3></summary>

- SD100 Driver 
- Endurance RTOS  
- Keyence Barcode Reader (SR-1000)  Driver
- Light Curtains (Nov 2025)  Driver
- SVX  Driver

---
</details>  

- SD100
- Light Curtains
- SVX
- Keyence BC Reader (SR-100)

<!---------------------- Triggers ------------------------> 
<details>
<summary><h3>📁 Triggers</h3></summary>

- Replace Cyclic Trigger with Frequency Trigger  
  - Pre / Post Program  
  - Pre / Post Process

---  
</details>  

- Cyclic Trigger Flexibility (Before and After Program)

<!---------------------- Other Features ------------------------> 
<details>
<summary><h3>📁 Other Features</h3></summary>

- OEM USB Key  
- Axis Calibration / Configuration Page  

---
</details>  

- Axis Tuning (Auto, Manual)
- Auto Axis Limit Detection


---

# Future Development
 



<details>
<summary>📁</summary>

**Timeline: (TBD)** 

### Process / Workflow  
- Shuttle (Single, Dual) – Pneumatic / Servo  
- Rotary Table  

### Production UI  
- Path Creation – Filled Custom Shapes  
- Staking Tool  
- Dispense Line Parameters  
  - Z Retract (mm)  
  - Backtrack (mm)  

### Drivers  
- Stepper Tilt – End of Q1 2026  
- Tool Changer – End of Q1 2026  
- Generic Barcode Reader  
- Laser (Linearize laser on Z axis)  
- Pumps / Valves  
  - PDX (Low Priority)  
  - MR1 / MR2 (Low Priority)  
  - Polynomial Correction Factor  
  - Generic Pump Driver  

### Action Menu  
- Property Input  

### Communications  
- Line Control  
- Local PVA Server  
- Industry 4.0 Enhancements  
  - SMS Alerts  
  - Web Dashboard Access  
  - CFX  
  - OPC UA  

### Logging  
- Advanced Logging Module  

### Support  
- DXF Import  
- Script Editor  

### Vision  
- Custom DLL  
- Custom Overlay  
- Display Image Results  

### Performance  
- Investigate loading single Product  
- Investigate Tree Structure Performance  
- Reduce number of objects created  
- Canvas Drag (new Objects)  

### Other  
- Global / Shared Resource Solution  
- Revisit Base Units (MM)  
- Base Galil Firmware  
</details>  

---

**Doc History**

<details>
<summary>📁</summary>

# Revision History  

| 📑 Revision | 📅 Date       | 📝 Change Description |
|-------------|---------------|------------------------|
| Rev A       | 1/24/25 (TMB) | - Original Document |
| Rev B       | 1/30/25 (TMB) | - Added: Generic Pump Driver to Future Dev. |
| Rev C       | 2/28/25 (TMB) | - Added: FC100-FCR Driver |
| Rev D       | 5/16/25 (TMB) | - Added: CFX, OPC <br> - Changed: Future Dev date to strictly TBD rather than Q2 2026 |
| Rev E       | 5/27/25 (TMB) | - Updates: Decisions from 5/23 PMX Planning meeting (Pending final approval) |
| Rev F       | 6/2/25 (TMB)  | - Added: Global / Shared Resource Solution <br> - Added: Freq Trigger <br> - Added: Dispense Line Parameters (Z Retract, Backtrack) <br> - Added: Base Units <br> - Added: Galil Base Firmware |
| Rev G       | 6/10/25 (TMB) | - Removed: Loop Structure (Editor, Process) <br> - Added: Axis Calibration Page <br> - Added: Multi Select / Edit Surface Reading Tool Height |
| Rev H       | 8/4/25 (TMB)  | - Added: Keyence Bar Code Driver (SR-1000) <br> - Added: Light Curtains <br> - Added: Confirm SVX driver (Removed Low Priority) <br> - Added: Vision Custom Overlays <br> - Added: Vision Resulting Image Logging |
| Rev I       | 8/6/25 (TMB)  | - Updated: Future Dev Tool Changer to End Q1 2026 from low priority (Project: Lincoln) <br> - Updated: Future Dev Stepper Tilt to End Q1 2026 from low priority (Project: Lincoln) |
| Rev J       | 8/11/25 (TMB) | - Added: Generic Bar Code Reader |
| Rev K       | 8/19/25 (TMB) | - Updated Format for Wiki |



</details>  



