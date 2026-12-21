# Clasificación multimodal de memes

[Notebook de la Fase 1](01_hateful_memes_fase_1.ipynb) · [Memotion 7k en Kaggle](https://www.kaggle.com/datasets/williamscott701/memotion-dataset-7k) · [Artículo de SemEval 2020](https://aclanthology.org/2020.semeval-1.99/)

Ejecuta el notebook desde la raíz del proyecto o ajusta `RAIZ` en Google Colab. La carpeta `data/memotion_dataset_7k/` debe contener `labels.xlsx` e `images/`. La lectura del Excel utiliza `openpyxl`.

Se seleccionan los memes con un único atributo activo entre Ofensivo, Sarcástico y Positivo. El notebook muestra la distribución y guarda la división estratificada 70/15/15 en `resultados/train.csv`, `resultados/val.csv` y `resultados/test.csv`. Cada fila contiene `image_name` y `clase`.
