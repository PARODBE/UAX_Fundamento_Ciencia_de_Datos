# Cuando la química compromete la cura

Proyecto de análisis de datos sobre lesión hepática inducida por fármacos (DILI), a partir de DILIst, estructuras químicas recuperadas de PubChem y descriptores calculados con RDKit.

## Estructura del informe

3. **Comprensión de los datos y análisis exploratorio:** evaluación de la fuente, resumen univariante, comparaciones bivariantes, correlaciones, calidad de los datos y valores extremos.  
4. **Regresión lineal:** modelado de MolLogP.  
5. **Regresión logística:** clasificación DILI.  
6. **Análisis de conglomerados:** perfiles moleculares mediante PCA y K-means; DILI se utiliza después para describir la composición de los grupos.  
7. **Discusión.**  
8. **Conclusiones.**

## Cuadernillos

Los cuadernillos siguen la secuencia de la plantilla y la numeración de las fases: Fase 2, organización de datos; Fase 3, análisis exploratorio; Fase 4, regresión lineal; Fase 5, regresión logística; y Fase 6, conglomerados al final. [Índice y accesos a Google Colab](Notebooks/README.md).

## Datos

Los CSV originales y preparados están en [Data](Data/README.md). Los notebooks de análisis descargan esos archivos desde este repositorio para que puedan ejecutarse en Google Colab sin cargar los datos manualmente.
