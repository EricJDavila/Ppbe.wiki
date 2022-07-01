# Capítulo 1. Entendiendo el pronóstico de series de tiempo

## 1.1. Introduciendo las series de tiempo
Las series de tiempo son un conjunto de datos ordenados en el tiempo. Los datos son igualmente espaciados en el tiempo, esto es, los puntos de datos están separados en intervalos iguales. Se dice que los datos están **indexados** por el tiempo.

### 1.1.1. Componentes de una serie de tiempos
Podemos entender mejor unas series de tiempo si observamos sus componentes: **una tendencia**, **una estacionalidad** y **unos residuales**. La visualización de los componentes de las series de tiempo se denomina **descomposición**.

La **tendencia** representa los cambios de movimiento lento en unas series de tiempo. Es responsable por hacer que las series gradualmente aumenten o disminuyan a medida a través del tiempo.

![RutaPronostico]("G:\Mi unidad\Cepsa\P10CAR22\ea\RutaPronostico.jpg")
El componente de **estacionalidad** representa los patrones estacionales de las series. Los ciclos ocurren repetidamente sobre un periodo fijo de tiempo.

Los **residuales** representan el comportamiento que no puede ser explicado por los componentes de la tendencia y la estacionalidad. Ellos corresponden a errores aleatorios, también denominados **ruido blanco**.

## Vista a "ojo de pájaro" del pronóstico de series de tiempo
La pronosticación es la predicción del futuro usando los datos históricos y el conocimiento de eventos futuros que pueden afectar el pronóstico.

![RutaPronostico](https://user-images.githubusercontent.com/42689546/176940555-307302a9-2377-4502-9832-921ab3e0698b.jpg)

A continuación aplicaremos esta ruta del camino al pronóstico del **Índice Multivariado de El Niño (MEI)**. Esta es una variable crítica para pronosticar los precios de bolsa a 6 años, de diciembre de 2022 a diciembre de 2028.

### Establezca una meta
Se desean conocer los pronósticos de los valores del MEI desde diciembre de 2022 a diciembre de 2028, con el fin de pronosticar los volúmenes de lluvias, los cuales se suponenen que tienen influencia en los precios de energía en bolsa.

### Determine lo que se debe pronosticar para alcanzar la meta
Para alcanzar la meta final, que es el pronóstico de los precios de energía en bolsa y como un paso intermedio, se  deben pronosticar los valores mensuales del MEI.

### Establezca el horizonte del pronóstico
Teniendo en cuenta que el horizonte que se pretende manejar para la compra de energía es de seis (6) años, de manera consistente también el horizonte del pronostico será de seis(6) años.

### Recolecte los datos
Los datos del MEI son los publicados mensualmente por el IRI/ NOOA en su versión 2. Las series de tiempo mensuales del MEI van de enero de 1979 a mayo de 2022. Son casi 43 años de datos mensuales, casi 500 datos.

   

