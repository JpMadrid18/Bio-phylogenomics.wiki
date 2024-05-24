# Análisis Filogenómico

## Metodología
Los arboles fueron realizados utilizando los datos de este [articulo](https://academic.oup.com/sysbio/article/65/6/1057/2281640?login=false).Estos datos corresponden a trancriptomas de de 23 especies de vertebrados, a partir de ellos realizaremos 3 tipos de arboles diferentes para posteriormente analizarlos. Antes de comenzar con la filogenia, realizamos una identificacion de las regiones ortólogas mediante el software **Orthofinder**. Ya que toda secuenciacion es propensa a errores, fue necesario realizar un filtrado para evitar la inserción de aminoacidos o genes no homólogos. Con las secuencias ya filtradas , procedemos a alinearlas usando **MAFFT** y posteriormente concatenamos los alineamientos con **FASconCAT**. Para realizar los analisis utilizamos **IQTREE**, software con el cual realizamos 2 arboles: uno cuya base de datos especifica las posiciones de los genes de importancia y la otra base de datos inserta las secuencias sin ningun indicador. Con esto obtuvimos 2 arboles con 2 bases de datos diferentes usando el metodo de **Máxima verosimilitud**, sin embargo, fue necesario realizar un **Analisis coalescente** con el que se podria observar la distancia de de divergencia de un gen, esto lo hicimos mediante **ASTRAL**. La visualizacion de los 3 arboles resultantes se hizo mediante el software gratuito **FigTree**.


### Árboles Filogenéticos (Máxima Verosimilitud)
![Árbol 1](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/partitioned.png)

Figura 1. Arbol partitioned

![Árbol 2](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/unpartitionedtree.png)

Figura 2. Arbol unpartitioned



La realizacion de 2 arboles fue con el fin de analizar si existia alguna diferencia en los arboles obtenidos al utilizar bases de datos con las posiciones especificas de los genes o utilizar las secuencias completas sin especificar las posiciones. Como resultado se obtuvieron 2 arboles con una alta similaridad, esto se observa no solo en la organización de los clados para ambos análisis, los bootstrap obtenidos tambien presentan valores iguales o similares, sustentando el hecho de que la señalizacion de las posiciones de las regiones ortólogas. 


## Arbol coalescente

![Árbol 3](https://github.com/JpMadrid18/Bio-phylogenomics/blob/main/graficos_y_arboles/differential_expression/volcanoplots/Coalescensia.png)

Figura 3. Arbol coalescencia

Con el análisis de coalescencia se logran observar diferencias en las agrupaciones de los clados, lo que primeramente nos indica que dependiendo del tipo de análisis que realizemos, la filogenia resultante será diferente, por lo que es importante aclarar el tipo de resultados que necesitamos para elegir un tipo de análisis que más se ajuste a lo que buscamos. Dentro de este árbol observamos clados con una ramas muy amplias como es el de Macropus eugenii y Monodelphis domestica, ramas muy amplias nos indican que tan largo fue el periodo de divergencia de ese gen respecto a ambas especies, en contraste, también se observan clados como al que pertenecen Canis lupus y Homo sapiens, los cuales presentan ramas cortas, indicando un periodo de divergencia muy corto (respaldado por un bootstrap de 91). El valor del bootstrap dentro de este arbol nos permite identificar que configuracion de clados es confiable y cual no, ejemplos como el clado de donde divergen Latimeria chalumnae  y Callorhinchus milii presenta un bootstrap de 0.58, este valor no es lo suficientemente alto como para considerar esta configuracion de fiabilidad, por otro lado, el clado de los Anolis cariolinensis y Pelodiscus sinensis presentan bootstrap de 1 y 83 respectivamente, haciendo que esta organizacion sea altamente probable y fiable.





