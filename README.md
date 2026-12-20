# Clasificación multimodal de memes

[Cuaderno ejecutado de la Fase 1](01_hateful_memes_fase_1.ipynb) · [Hateful Memes Challenge](https://ai.meta.com/tools/hatefulmemes/) · [Kiela et al. (2020)](https://arxiv.org/abs/2005.04790)

## Ejecutar la Fase 1

En local, abre el cuaderno desde la raíz del proyecto y ejecuta las celdas en orden con Python 3. La ruta predeterminada es `data/`, que contiene `train.jsonl`, `dev.jsonl`, `test.jsonl` e `img/`. La ejecución guardada se realizó con Jupyter en CPU sobre la copia local. Puedes consultar las versiones de las bibliotecas en el manifiesto de resultados.

En [Google Colab](https://colab.research.google.com/), sube el cuaderno y usa un entorno de CPU. Los datos se proporcionan por separado. Coloca la carpeta en `/content/data/`, sube el ZIP original como `/content/hateful_memes.zip` o monta Google Drive desde el panel de archivos y ajusta `FUENTE` a la ruta correspondiente. Descarga el ZIP de resultados antes de cerrar la sesión.

Consulta `data/README.md` y `data/LICENSE.txt` para conocer los archivos y las condiciones de la copia local. [DrivenData](https://www.drivendata.org/competitions/64/hateful-memes/) documenta la competición y [Kaggle](https://www.kaggle.com/datasets/parthplc/facebook-hateful-meme-dataset) ofrece una distribución de terceros. El repositorio excluye `data/` y `resultados/` mediante `.gitignore`.

## Resultados de la ejecución local

Los índices hacen referencia a 10.000 imágenes distintas y todas las rutas existen. El entrenamiento original tiene 8.500 ejemplos. La validación oficial contiene 500, repartidos por igual entre las dos etiquetas. Las 1.000 imágenes de prueba oficial carecen de etiqueta pública en esta copia.

La división interna usa únicamente `train.jsonl`. Sus 8.500 imágenes se decodificaron correctamente y ninguna fila tenía campos vacíos. No hubo duplicados exactos de píxeles. El texto de origen se usó para revisar repeticiones.

| Partición interna | Sin discurso de odio | Con discurso de odio | Total | Proporción |
|---|---:|---:|---:|---:|
| Entrenamiento | 3.815 | 2.135 | 5.950 | 70 % |
| Validación | 818 | 457 | 1.275 | 15 % |
| Prueba | 817 | 458 | 1.275 | 15 % |
| **Total** | **5.450** | **3.050** | **8.500** | **100 %** |

Los memes sin discurso de odio representan el 64,12 % y los que lo contienen, el 35,88 %. La clase mayoritaria es 1,79 veces más frecuente. Se mantuvo esta proporción en cada partición, con diferencias de redondeo inferiores a 0,05 puntos porcentuales.

Se utilizó la semilla 42. Las coincidencias de texto normalizado y una distancia máxima de cuatro bits entre huellas visuales formaron 6.232 grupos. De ellos, 1.166 contienen varias imágenes. Ningún grupo detectado aparece en dos particiones. La similitud visual es aproximada y puede omitir plantillas editadas.

## Alcance de la clasificación

La variable `label` registra ausencia (0) o presencia (1) de discurso de odio. Un ejemplo sin odio puede ser sarcástico, positivo o incluso ofensivo. Los datos disponibles no permiten deducir esas categorías ni su distribución.

Para estratificar por **Ofensivo, Sarcástico y Positivo**, el cuaderno admite anotaciones de los mismos memes. Si se dispone de ellas, cambia `ANOTACIONES` a `Path("data/clases.csv")` en la primera celda de código. El CSV requiere las columnas `id` y `clase`, con un ID único y una clase explícita por ejemplo resuelto. Deja sin clase los casos pendientes. La nueva ejecución separará sus salidas en `tres_clases/`.

## Resultados guardados

- `resultados/hateful_memes/fase_1/exploracion_binaria/` contiene las particiones, las tablas, el gráfico y el manifiesto de verificación.
- `resultados/hateful_memes/fase_1/hateful_memes_exploracion_binaria.zip` agrupa los mismos archivos para conservar la ejecución.
- Al leer los CSV, conserva `id` y `grupo` como cadenas para mantener los ceros iniciales. La columna `img` es relativa a `data/`.

La Fase 1 termina aquí. Las particiones actuales sirven para explorar la anotación binaria y no validan el objetivo de tres clases.
