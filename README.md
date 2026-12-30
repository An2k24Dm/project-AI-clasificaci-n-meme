# Informe del proyecto

https://drive.google.com/file/d/1DGV0FVqaFtLtZmfH0CHPIfyLnqg0hwSk/view?usp=sharing


# Clasificación multimodal de memes

[Notebook de la Fase 1](01_exploracion_datos.ipynb) · [Memotion 7k en Kaggle](https://www.kaggle.com/datasets/williamscott701/memotion-dataset-7k) · [Artículo de SemEval 2020](https://aclanthology.org/2020.semeval-1.99/)

Ejecuta el notebook desde la raíz del proyecto o ajusta `RAIZ` en Google Colab. La carpeta `data/memotion_dataset_7k/` debe contener `labels.xlsx` e `images/`. La lectura del Excel utiliza `openpyxl`.

De los 6.992 memes de Memotion 7k, conservamos 1.334 con un solo atributo activo. Excluimos los casos con atributos simultáneos, los que carecían de los tres atributos y los que tenían anotaciones contradictorias entre copias. Así obtenemos tres clases mutuamente excluyentes (Ofensivo, Sarcástico y Positivo), aunque solo quedan 934 ejemplos para entrenar.

El notebook muestra la distribución y guarda la división estratificada 70/15/15 en `resultados/train.csv`, `resultados/val.csv` y `resultados/test.csv`. Cada fila contiene `image_name` y `clase`.

## [Fase 2 · Procesamiento de visión](02_procesamiento_vision.ipynb)

Conserva las imágenes y las tres particiones de la Fase 1. Ejecuta el segundo notebook con la misma `RAIZ`. En Colab se recomienda activar la GPU. La primera ejecución descarga los pesos de EasyOCR y ResNet50.

En `resultados/`, `ocr.csv` conserva el texto y el estado de cada lectura. `embeddings_visuales.pt` guarda los nombres y un tensor de 2.048 características por imagen. Ambos archivos usan el mismo orden de `image_name` y se reutilizan al repetir la ejecución.

## [Fase 3 · Procesamiento de texto](03_procesamiento_texto.ipynb)

El notebook lee únicamente el texto de `resultados/ocr.csv`. DistilBERT en inglés permanece congelado. Se promedian los vectores de los tokens de cada meme, excluyendo el relleno y los marcadores especiales. Los textos vacíos reciben un vector de ceros.

`resultados/embeddings_textuales.pt` contiene los nombres de las imágenes y los vectores de 768 valores en el orden del OCR. La primera ejecución descarga los pesos preentrenados.

## [Fase 4 · Fusión multimodal](04_fusion_multimodal.ipynb)

Ejecuta el notebook con la misma `RAIZ`, las tres particiones y los dos archivos de embeddings. La MLP recibe 2.816 características por meme. El notebook guarda el modelo con mayor F1 macro de validación en `resultados/mejor_mlp.pt` y muestra las métricas de prueba.

## [Fase 5 · El duelo de arquitecturas](05_duelo_arquitecturas.ipynb)

Ejecuta el notebook con la misma `RAIZ` y, preferiblemente, una GPU. Compara Qwen3-VL-2B-Instruct en modo zero-shot con `mejor_mlp.pt` en los 200 memes de `resultados/test.csv`. Necesita las imágenes de Memotion y los dos archivos de embeddings. La primera ejecución descarga los pesos de Qwen (unos 4,26 GB).

`resultados/predicciones_vlm.csv` guarda la respuesta original, las etiquetas y las tres puntuaciones por imagen. Las métricas, las matrices de confusión y las conclusiones quedan en el notebook.
