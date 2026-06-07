# AdSight-AI-Billboard-Detection-Road-Feature-Analysis
Built a computer vision system to detect billboards and analyze road features from 2D images.

## 🚀 Key Features 
### Road Geometry AnalysisLane Estimation:
Automatically calculates the number of lanes and total road width, including fallback logic for unmarked roads using spatial heuristics.Corner Detection: Identification of road boundaries and geometric corners to map the drivable surface area.

### Billboard IntelligenceDetection & Classification: 
Robust detection of roadside signage and billboards.Spatial Positioning: Categorizes placement as LHS (Left Hand Side), RHS (Right Hand Side), or Overhead.Metric Estimation: Extracting physical dimensions and orientation:Size: Width ($W$) and Height ($H$).Elevation ($E$): Height above the road surface.Setback Distance ($D$): Lateral distance from the road edge.Angle ($A$): Viewing angle relative to the camera axis.

### Visibility & ContextOcclusion Mapping: 
Calculates the percentage of the billboard obscured by trees, buildings, or other vehicles.Clutter Analysis: Proximity checks to identify high-density "cluttered" zones where multiple billboards compete for visibility.Depth Estimation: Real-time distance from the camera and relative scaling.


#Sample images:
<img width="1442" height="1402" alt="image" src="https://github.com/user-attachments/assets/3e69158b-3dcf-42bb-ac69-3abcdfeba84d" />
<img width="2164" height="1270" alt="image" src="https://github.com/user-attachments/assets/70d16a41-f8b1-4530-a28f-e4b86c0c8121" />
<img width="2294" height="1362" alt="image" src="https://github.com/user-attachments/assets/35e043f5-d234-4e08-9229-a67b3330d950" />
