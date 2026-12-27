# Strawberry ripeness detection · YOLOv8 OBB

Detect ripe and unripe strawberries with oriented bounding boxes. The annotations describe four corners per fruit. Use an **OBB** model for training and predict with the resulting checkpoint.

**Español** · El proyecto distingue fresas maduras y verdes mediante cajas orientadas. El archivo `yolov8n.pt` es un modelo base de detección general. Para esta tarea, entrena un modelo OBB y usa sus pesos especializados. Consulta la [guía de configuración](SETUP.md).

## Reproduce the workflow

1. Install dependencies and verify the image and label directories using [SETUP.md](SETUP.md).
2. From the repository root, run the following commands. The first command may download initial weights.

```bash
yolo obb train model=yolov8n-obb.pt data=data.yaml epochs=50 imgsz=640 project=runs/obb name=strawberry
yolo obb val model=runs/obb/strawberry/weights/best.pt data=data.yaml split=test
yolo obb predict model=runs/obb/strawberry/weights/best.pt source=test/images save=True
```

If the run directory changes, substitute the path printed by training. For a webcam, use `source=0`. Check predictions against held-out labels before reporting results. The example commands do not imply a measured accuracy.

## Dataset and attribution

[Object detection project v2](https://universe.roboflow.com/mirai-am0w4/object-detection-project-wq4pk-7nhec) · Roboflow workspace **mirai-am0w4** · exported April 17, 2025 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The [export notes](README.roboflow.txt) describe 1,666 images, resizing to 640 × 640 and training augmentation. See the [original dataset notice](README.dataset.txt). The configuration now uses relative split paths. Image and label files are unchanged.
