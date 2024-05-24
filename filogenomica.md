# Análisis Filogenómico

## Metodología
Los arboles fueron realizados utilizando los datos de este [articulo](https://academic.oup.com/sysbio/article/65/6/1057/2281640?login=false).Estos datos corresponden a trancriptomas de de 23 especies de vertebrados, a partir de ellos realizaremos 3 tipos de arboles diferentes para posteriormente analizarlos. Antes de comenzar con la filogenia, realizamos una identificacion de las regiones ortólogas mediante el software **Orthofinder**. Ya que toda secuenciacion es propensa a errores, fue necesario realizar un filtrado para evitar la inserción de aminoacidos o genes no homólogos. Con las secuencias ya filtradas , procedemos a alinearlas usando **MAFFT** y posteriormente concatenamos los alineamientos con **FASconCAT**. Para realizar los analisis utilizamos **IQTREE**, software con el cual realizamos 2 arboles: uno cuya base de datos especifica las posiciones de los genes de importancia y la otra base de datos inserta las secuencias sin ningun indicador. Con esto obtuvimos 2 arboles con 2 bases de datos diferentes usando el metodo de **Máxima verosimilitud**, sin embargo, fue necesario realizar un **Analisis coalescente** con el que se podria observar la distancia de de divergencia de un gen, esto lo hicimos mediante **ASTRAL**. La visualizacion de los 3 arboles resultantes se hizo mediante el software gratuito **FigTree**.


### Árboles Filogenéticos (Máxima Verosimilitud)
![Árbol 1](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/partitioned.png)

Figura 1. Arbol partitioned

![Árbol 2](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/unpartitionedtree.png)

Figura 2. Arbol unpartitioned



### Análisis arboles (Maxima verosimilitud)
La realizacion de 2 arboles fue con el fin de analizar si existia alguna diferencia en los arboles obtenidos al utilizar bases de datos con las posiciones especificas de los genes o utilizar las secuencias completas sin especificar las posiciones. Como resultado se obtuvieron 2 arboles con una alta similaridad, esto se observa no solo en la organización de los clados para ambos análisis, los bootstrap obtenidos tambien presentan valores iguales o similares, sustentando el hecho de que la señalizacion de las posiciones de las regiones ortólogas. 
### Árbol coalescente


![Árbol 3](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/Coalescensia.png)

Figura 3. Arbol coalescencia



### Análisis arbol coalescente
