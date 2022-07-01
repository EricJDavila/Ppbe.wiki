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

### Desarrolle un modelo de pronóstico
Con nuestros datos historicos en la mano, ya estamos listos para desarrollar un modelo de pronóstico. Aquí es determinamos si hay una tendencia o un patrón estacional.

Si observamos estacionalidad, entonces un modelo **SARIMA** debería ser relevante porque este modelo usa efectos estacionales para producir los pronósticos. Si se tienen en cuenta variables exógenas para la prediccción entonces se debería usar un modelo **SARIMAX**. 
Si se colecciona una gran cantidad de datos, por ejemplo, datos horarios de precios de bolsa durante 20 años, entonces se podrían usar redes neuronales para apalancar esta gran cantidad de datos de entrenamiento. A diferencia de los métodos de aprendizaje estadístico, el aprendizaje profundo tiende a producir mejores modelos, a medida que más datos son usados para el entrenamiento.

En cualquier modelo que usted desarrolle, usted deberá usar parte de sus datos de prueba como un conjunto de prueba para evaluar el desempeño de su modelo. El conjunto de prueba siempre deben ser los puntos de datos más recientes y deben ser representativos del horizonte de pronosticación. En nuestro caso deberían ser 72 puntos pronosticados.

El desempeño del modelo es evaluado mediante una métrica de error, tal como el Error Cuadrado Promedio (MSE) por ejemplo. Esta es una forma de evaluar que tan lejos están nuestras predicciones de los valores reales. El modelo con el más bajo MSE es nuestro modelo de mejor desempeño y es con el que nos movemos al próximo paso.

### Despliegue a producción
Una vez nosostros tenemos un modelo campeón, debemos desplegarlo a producción.          

