# Using yolo v3

## Objective:
Use yolo v3 tensorflow 2 implementation by [zzh8829](https://github.com/zzh8829) for object detection

## Requirements:
* Nvidia driver up to date
* conda installed

## Steps:
1. `conda env create -f conda-gpu.yml`
2. `conda activate PFE_GPU`
3. `wget https://pjreddie.com/media/files/yolov3.weights -O data/yolov3.weights`
4. `python convert.py`

**Launch inference loop:**  
`python detect_v2.py --image ./inputimage/camera.jpg`

## Conclusion:
You should be able to find result in the prediction folder as **labeled image** and a **.txt file** containing the predictions.
  

## Tips:

## References:
[https://github.com/zzh8829/yolov3-tf2](https://github.com/zzh8829/yolov3-tf2)