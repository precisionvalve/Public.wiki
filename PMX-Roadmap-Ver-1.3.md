
<img width="442" height="72" alt="image" src="https://github.com/user-attachments/assets/742dd4c3-3c5c-4944-8856-4e1317b9e0f3" />


# PathMaster X Roadmap  
**Version 1.3.0.0**  
**Timeline: End Q4 2025**  

---

## Vision  
<details>
<summary>Click to expand</summary>

- Image Processing  
  - Brightness, Contrast, Gamma  
  - Color Plane Extraction (RGB, SHV, HSL)  
  - Pixel Thresholding (Count, Pass/Fail)  
  - Color Threshold (RGB, SHV, HSL)  
  - Grayscale Threshold  
  - Lookup Tables  

- ROI  
  - Multiple Regions  
  - Include / Exclude  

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

</details>  

---

## Process / Workflow  
<details>
<summary>Click to expand</summary>

- Production UI  
- Support for Multiple Workspaces  
- Support for Multiple Workflows  
- Multi-Zone Capability  
- Shuttle (Manual)  
  - Single / Dual / Dual Lane  
- Loop Structure
</details>  

---

## Path Creation
<details>
<summary>Click to expand</summary>
  
  - Teach Consecutive Point (Lines, Arcs) “Poly Teach Mode”  
- Program Level Geometry Transformations  
- Program Level Standby Location  
- Multi Select / Edit Surface Reading Tool Height  

</details>  

---

## Communications (Comms)  
<details>
<summary>Click to expand</summary>

- Modbus Network Support  
- Hermes Protocol Support  
- Popup Dialogs  
  - User Input  
  - Interim Custom Popup Dialogs for Production UI  

</details>  

---

## Drivers  
<details>
<summary>Click to expand</summary>

- SD100  
- Endurance RTOS  
- Keyence Barcode Reader (SR-1000)  
- Light Curtains (Nov 2025)  
- SVX  

</details>  

---

## Triggers  
<details>
<summary>Click to expand</summary>

- Replace Cyclic Trigger with Frequency Trigger  
  - Pre / Post Program  
  - Pre / Post Process  
</details>  

---


## Other Planned Features  
<details>
<summary>Click to expand</summary>

- OEM USB Key  
- Axis Calibration / Configuration Page  

</details>  

---

# Future Development
**Timeline: (TBD)**  

---

<details>
<summary>Click to expand</summary>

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

## Legal & Confidentiality Notice  

This document is based on information available at the time of its publication. While efforts have been made to ensure accuracy, the information herein may not cover all hardware/software variations or contingencies. Features described may not be present in all systems.  

**Precision Valve and Automation, Inc.** assumes no responsibility for the accuracy or completeness of this information. No warranties of merchantability or fitness for a particular purpose shall apply.  

This roadmap is confidential and proprietary. Reproduction, disclosure, or use without prior written consent of **Precision Valve and Automation, Inc.** is prohibited.  

**© August 2025 – Precision Valve and Automation, Inc. All Rights Reserved.**  
Rev J – 8/11/2025  
