# Configuración · Strawberry detection

Desde la raíz del repositorio, crea un entorno virtual de Python 3.10 o 3.11.

```bash
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -c "from ultralytics import YOLO; print('Ultralytics OK')"
```

El archivo [data.yaml](data.yaml) utiliza rutas relativas. Verifica que cada partición (`train`, `valid`, `test`) tenga las carpetas `images` y `labels`. Si falta alguna, recupera la exportación **YOLOv8 OBB** indicada en [README.dataset.txt](README.dataset.txt). Cada línea de etiqueta contiene la clase y ocho coordenadas normalizadas. La clase 0 es madura y la 1 es verde.

Ejecuta el [entrenamiento y la evaluación](README.md#reproduce-the-workflow). Si la herramienta busca datos fuera del proyecto, pasa la ruta absoluta del archivo YAML a `data=`. Para inferencia con un video, sustituye `source=test/images` por la ruta del video propio. Conserva el archivo `best.pt` junto con la configuración del entrenamiento.
