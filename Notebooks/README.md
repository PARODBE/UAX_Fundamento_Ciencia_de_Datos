# Cuadernillos del proyecto

Los cuadernillos se presentan en el orden de la plantilla: lectura y preparación de datos, análisis exploratorio, regresión lineal y logística, y conglomerados al final. La Fase 1 (definición del proyecto y del conjunto de datos) se desarrolla en el informe; por eso, los notebooks empiezan en la Fase 2.

1. **Fase 2: Organización y preparación de datos**  
   [![Abrir Fase 2 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PARODBE/UAX_Fundamento_Ciencia_de_Datos/blob/main/Notebooks/Fase_2_Organizacion_Datos.ipynb)  
   Lee DILIst y obtiene estructuras de PubChem, calcula descriptores RDKit y genera los CSV utilizados en los análisis.

2. **Fase 3: Análisis exploratorio**  
   [![Abrir Fase 3 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PARODBE/UAX_Fundamento_Ciencia_de_Datos/blob/main/Notebooks/Fase_3_Analisis_Exploratorio.ipynb)  
   Revisa la calidad de los datos, resume las propiedades moleculares, compara las clases DILI y examina correlaciones y valores extremos.

3. **Fase 4: Regresión lineal de MolLogP**  
   [![Abrir Fase 4 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PARODBE/UAX_Fundamento_Ciencia_de_Datos/blob/main/Notebooks/Fase_4_Regresion_Lineal_MolLogP.ipynb)  
   Estima MolLogP mediante otros descriptores moleculares y compara el ajuste entre entrenamiento y prueba.

4. **Fase 5: Regresión logística de DILI**  
   [![Abrir Fase 5 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PARODBE/UAX_Fundamento_Ciencia_de_Datos/blob/main/Notebooks/Fase_5_Regresion_Logistica_DILI.ipynb)  
   Clasifica la etiqueta DILI, interpreta odds ratios y evalúa las métricas en entrenamiento y prueba.

5. **Fase 6: Análisis de conglomerados**  
   [![Abrir Fase 6 en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PARODBE/UAX_Fundamento_Ciencia_de_Datos/blob/main/Notebooks/Fase_6_Conglomerados.ipynb)  
   Aplica PCA y K-means para describir perfiles moleculares; la etiqueta DILI solo se utiliza para caracterizar los grupos después de formarlos.

Los notebooks descargan los CSV de [Data](../Data/README.md), por lo que no es necesario subir archivos manualmente a Google Colab.
