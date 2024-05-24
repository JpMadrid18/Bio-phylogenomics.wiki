# Análisis de Expresión Diferencial

### Volcano Plots

[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcanoplot_ds_vs_hs_page-0001.jpg)
Figura 1. volcanoplot comparativo entre las tratamientos HS y DS




[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcano_ds_vs_Log.jpg)
Figura 2. volcanoplot comparativo entre las tratamientos DS y LOG





[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcano_ds_vs_plat.jpg)
Figura 3. volcanoplot comparativo entre las tratamientos DS y PLAT




[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcano_hs_vs_log.jpg)
Figura 4. volcanoplot comparativo entre los tratamientos HS y LOG





[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcano_hs_vs_plat.jpg)
Figura 5. volcanoplot comparativo entre el tratamientos HS y PLAT





[Volcano Plot](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/volcano_log_vs_plat.jpg)
Figura 6. volcanoplot comparativo entre las vtratamientos LOG y PLAT





#### Análisis volcanoplots
En la figura 4 observamos que no hay una existencia significativa de genes subrepresentados para la comparación de variables HS y LOG, esto quiere decir que para este tratamiento en específico aumenta la expresión de uno o más genes para alguna de las dos variables , visualizado en la cantidad de genes alojados en el lado derecho de la gráfica. Para los tratamientos DS y LOG existe una mayor proporcion de genes significativamente sobreexpresados en comparacion a los subrepresentados, este mismo comportamiento se observa para los tratamientos de HS y PLAT, mientras que para los tratamientos LOG y PLAT se observa un patron contrario, hay una mayor cantidad de genes significantemente subexpresados.

### Tabla de Resultados

| Tratamiento | Subexpresado   | Sobreexpresado  | No significantes |
|-------------|----------------|-----------------|------------------|
|  HS y DS    |        70      |        82       |        169       |
|  DS y LOG   |        70      |        82       |        169       |  
|  DS y PLAT  |        90      |        76       |        155       |      
|  HS y LOG   |        65      |        78       |        178       |       
|  HS y PLAT  |        93      |        71       |        157       |       
|  LOG y PLAT |       113      |        84       |        124       |    
---------------------------------------------------------------------
Tabla 1. Tabulacion de los genes subexpresados, sobreexpresados y no significantes para cada tratamiento

Esta tabla es una representacion numerica de los genes subrepresentados y sobrerepresentados para cada uno de los tratamientos, asi mismo, se observan la cantidad de genes no expresion genica no significante. En este caso, el tratamiento con mayor cantidad de genes subrepresentados y sobrerepresentados es LOG y PLAT, asi mismo, es el tratamiento con menor cantidad de genes no significantes.


### Heatmap
![Heatmap](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/heatmap-1.pdf)

Mediante el heatmap se observa como varia la expresión de cada uno de los genes dependiendo del tratamiento, por ejemplo, la expresión del gen TRINITY_DN23 presenta una notoria expresión para los tratamientos de PLAT,DS y HS pero para el tratamiento LOG su expresión se ve alterada, así mismo, el gen TRINITY_DN40 se expresa solamente en el tratamiento PLAT.

### PCA (Análisis de Componentes Principales)
![PCA](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/heatmap-1_page-0001.jpg)
Con base en la figura anterior, observamos que no existen agrupaciones para ninguno de los 4 tratamientos, esto nos indica que existen diferencias significativas en los perfiles de expresión génica para todos los tratamientos evaluados.