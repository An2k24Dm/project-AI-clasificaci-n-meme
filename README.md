# Clasificación multimodal de memes

[Notebook de la Fase 1](01_hateful_memes_fase_1.ipynb) · [Hateful Memes Challenge](https://ai.meta.com/tools/hatefulmemes/)

Ejecuta las celdas en orden desde la raíz del proyecto o ajusta `RAIZ` en Google Colab. Se necesitan `data/train.jsonl` y las imágenes de `data/img/`.

La distribución y la gráfica se muestran en el notebook. La división exploratoria 70/15/15 reutiliza `train.csv`, `val.csv` y `test.csv` en `resultados/hateful_memes/fase_1/exploracion_binaria/`. Si faltan los tres, se generan a partir del índice. Conserva los CSV para repetir la misma asignación.

**Pendiente de aprobación.** Hateful Memes solo identifica discurso de odio. El cuaderno propone [Memotion Analysis](https://aclanthology.org/2020.semeval-1.99/) para el objetivo de clasificar memes como Ofensivo, Sarcástico o Positivo.
