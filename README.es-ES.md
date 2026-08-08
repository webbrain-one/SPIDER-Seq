

# SPIDER-seq

Secuenciación In situ de Descifrado del Projectoma-Transcriptoma a Nivel de Célula Individual

<img src="https://github.com/ZhengTiger/SPIDER-Seq/blob/main/images/movie.gif" width="100%" />

## Resumen

Descifrar el conectoma, la anatomía, el transcriptoma y el atlas multimodal del cerebro integrado con espacial-ómica, así como los principios de organización subyacentes, sigue siendo un gran desafío. Desarrollamos una técnica **denominada Secuenciación In situ de Descifrado del Projectoma-Transcriptoma a Nivel de Célula Individual (SPIDER-Seq)** al combinar el trazado mediante codificación de barras viral con la secuenciación de células individuales y la espacial-ómica. Esto nos permite delinear un atlas integrado de la corteza prefrontal (PFC) del ratón, abarcando la dimensión molecular, celular, anatómica y projectómica a nivel de célula única. Los clusters de células projectómicas y transcriptómicas muestran principios de organización modular distintos, pero están configurados de manera coordinada en la PFC. Las neuronas proyectoras ocupan de forma gradual distintos territorios en la PFC, alineándose con sus patrones de conexiones. Importantly, muestran una mayor probabilidad de co-proyectar hacia núcleos downstream con circuitos de conexión recíprocos. Además, integramos el atlas projectómico con su espectro distintivo de neurotransmisores/neuropéptidos y los perfiles génicos relacionados con receptores, y delineamos la red de transmisión de señales neuronales de la PFC. A través de ello, descubrimos mecanismos potenciales subyacentes a la complejidad y especificidad de la transmisión neuronal. Finalmente, aprovechando el aprendizaje automático, predijimos las proyecciones de las neuronas con alta precisión al combinar perfiles génicos e información espacial. Como prueba de concepto, utilizamos este modelo para predecir las proyecciones de neuronas engramáticas de recuerdo del miedo. Este estudio facilita nuestra comprensión de las redes multimodales cerebrales y del procesamiento neuronal.

![Figure_1A](images/Figure_1A.png)


## Visualización de Datos

Desarrollamos una aplicación **SPIDER-web** basadabasada en Shiny que permite a los usuarios acceder interactivamente a nuestros datos. Puede acceder a nuestro sitio web en <https://huggingface.co/spaces/TigerZheng/SPIDER-web>

<img src="https://github.com/ZhengTiger/SPIDER-Seq/blob/main/images/SPIDERweb-demo.gif" width="100%" />

Los usuarios pueden explorar el siguiente contenido a través de la página de scRNAseq:

- scRNAseq Clustering: Seleccione diferentes resoluciones para ver los clusters de células en UMAP
- Gene Expression: Seleccione diferentes genes para ver su expresión en UMAP
- Barcode Expression: Seleccione diferentes proyecciones para ver su expresión en UMAP
- Barcode Cell Numbers: Vea la cantidad de células con proyección de PFC en diferentes clusters celulares

Los usuarios pueden explorar el siguiente contenido a través de la página espacial:

- Spatial Clustering: Seleccione diferentes resoluciones para ver la distribución espacial de los clusters de células
- Spatial Gene Expression: Seleccione diferentes genes para ver su expresión espacial
- Spatial Barcode Expression: Seleccione diferentes proyecciones para ver su expresión espacial
- Barcode Spatial Distribution: Vea la distribución espacial de las neuronas proyectoras de PFC a lo largo de los ejes anteroposterior y ventrodorsal

Los usuarios pueden explorar el siguiente contenido a través de la página 3D:

- Transcriptome 3D Visualization: Seleccione diferentes clusters del transcriptoma para verlos interactivamente en 3D
- Projectome 3D Visualization: Seleccione diferentes objetivos del projectoma para verlos interactivamente en 3D


## Visualización del Código

El código de todas las figuras de este estudio puede accederse en los archivos `Main Figures` y `Supplementary Figures`. 


## Cita

Nuestro proyecto ha sido publicado en la siguiente publicación:

```
Sun L, Zheng H, et al. Organization of mouse prefrontal cortex subnetwork revealed by spatial
single-cell multi-omic analysis of SPIDER-Seq. National Science Review.
```
