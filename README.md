# Object Detection and Sunflower Image Processing

A dual-purpose project combining **real-time object detection** using YOLOv8 and **advanced image processing** techniques for sunflower images.

This repository contains two main components:  

1. **YOLOv8 Object Detection** – Real-time object detection using the YOLOv8 model.  
2. **Sunflower Image Processing** – Image processing techniques applied on sunflower images including resizing, grayscale conversion, edge detection, contour highlighting, and petal color highlighting.

---

## 1️⃣ YOLOv8 Object Detection

This module uses **YOLOv8** to detect objects in images or videos.  

### Features:
- Detects multiple object classes in images or video streams.
- Draws bounding boxes around detected objects.
- Saves output images/videos with detections.

### How to Use:
1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   ```
2. Navigate to the YOLOv8 folder:
   ```bash
   cd YOLOv8
   ```
3. Run the object detection script/notebook:
   ```bash
   # Example for image detection
   python detect.py --source path_to_image.jpg
   ```

## 2️⃣ Sunflower Image Processing

This module applies advanced image processing techniques on sunflower images.

### Features:

- Resize and grayscale conversion for better visibility.
- Edge detection using Canny algorithm.
- Contour detection to highlight petals and other structures.
- HSV-based color highlighting to emphasize yellow petals.
- Optionally, users can input their own sunflower image to process.

### How to Run:
1. Navigate to the Sunflower-Processing folder:
   ```bash
   cd Sunflower-Processing
   ```
2. Run the Jupyter Notebook:
   ```bash
   jupyter notebook sunflower.ipynb
   ```
3. Follow the cells to see results. You can replace the default image with your own sunflower image for processing.

## Folder Structure:
```
project-folder/
│
├─ YOLOv8/
│   └─ YOLOv8 notebooks & scripts
│
├─ Sunflower-Processing/
│   ├─ sunflower.ipynb
│   ├─ sunflower.jpeg         # input image
│   ├─ output_edges.jpeg      # edges output
│   ├─ output_yellow_highlight.jpeg  # highlighted petals
│   └─ README.md
│
├─ README.md
└─ .gitignore
```
## Dependencies:
Install required Python packages:
```bash
pip install -r requirements.txt
```
## Demo Output:
Original Sunflower Image:  
![Original](Sunflower-Processing/sunflower.jpeg)

Final Processed Sunflower Image:  
![Sunflower Highlighted](Sunflower-Processing/output_yellow_highlight.jpeg)


## Author:

Pooja Dheniya

GitHub: [https://github.com/Poojadheniya17]

Email: [poojadheniya@gmail.com]


    