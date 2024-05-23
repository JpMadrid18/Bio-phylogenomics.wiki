# Análisis de Expresión Diferencial

## Metodologia

Trinity es un software que tambien tiene integrado un sistema de mapeo basado en bowtie el cual nos permite mapear las lecturas de nuestro ensamblaje. Con el mapeo realizado Trinity tambien nos permite calcular los niveles de expresion de los transcritos para cada una de las muestras. El resultado del mapeo y el calculo de la expresion genica es una matriz que se utilizara para generar los gráficos que se verán a continuacion para realizar los respectivos análisis. Se eligieron las figuras NMDS, Heatmap y Volcanoplot dada las inferencias que estos graficos nos permiten realizar sobre la expresion de los genes respecto a los tratamientos.


## Volcano Plots

![Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/vlcanoplots/volcanoplot_ds_vs_hs_page-0001.jpg)
Figura 1. volcanoplot entre las tratamiento HS y DS


![Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/volcano_ds_vs_Log.jpg)
Figura 2. volcanoplot entre las tratamiento DS y LOG


![Volcano Plot](/https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/volcano_ds_vs_plat.jpg)
Figura 3. volcanoplot entre las tratamiento DS y PLAT


![Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/volcano_hs_vs_log.jpg)
Figura 4. volcanoplot entre las vtratamiento HS y LOG


![Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/volcano_hs_vs_plat.jpg)
Figura 5. volcanoplot entre el tratamiento HS y PLAT


![Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/volcano_log_vs_plat.jpg)
Figura 6. volcanoplot entre las vtratamiento LOG y PLAT


#### Análisis volcanoplots
En la figura 4 observamos que no hay una existencia significativa de genes subrepresentados para la comparación de variables HS y LOG, esto quiere decir que para este tratamiento en específico aumenta la expresión de uno o más genes para alguna de las dos variables , visualizado en la cantidad de genes alojados en el lado derecho de la gráfica. 

### Tabla de Resultados
![Tabla](../results/expresion_diferencial/tabla.png)

### Heatmap
![Heatmap](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/heatmap-1.pdf)

Mediante el heatmap se observa como varia la expresión de cada uno de los genes dependiendo del tratamiento, por ejemplo, la expresión del gen TRINITY_DN23 presenta es notoria para los tratamientos de PLAT,DS y HS pero para el tratamiento LOG su expresión se ve disminuida, así mismo, el gen TRINITY_DN40 se expresa solamente  fuertemente en el tratamiento PLAT, en contraste a los demas tratamientos donde su expresividad es muy baja. Con el heatmap tambien podemos analizar si existe alguna diferencia en la expresion genica de ambas especies analizadas para cada tratamiento, en este caso, las 2 especies analizadas para los 4 tratamientos se encuentran agrupadas, lo que quiere decir que en los 4 tratamientos ambas especies presentan niveles de expresion genica muy similares.

### PCA (Análisis de Componentes Principales)
![PCA](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/plotMDS_exp.pdf)
#### Análisis PCA
Con base en la figura anterior, observamos que existen diferencias significativas para la expresion de genica en cada tratamiento,sin embargo, si existen agrupaciones dependiendo del eje de analisis del grafico. Los tratamientos HS y LOG se encuentran agrupados respecto al eje X el cual explica los datos en un 63%, mientras que los tratamientos DS y PLAT se encuentran agrupados respecto al eje Y , el cual explica un 37% de los datos.