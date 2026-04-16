## Introducción
La paralelización es una técnica utilizada en programación para ejecutar múltiples tareas de manera simultánea, aprovechando mejor los recursos del procesador. En lugar de realizar las operaciones de forma secuencial, donde cada proceso espera a que el anterior termine, la paralelización permite dividir el trabajo en varias partes que se ejecutan al mismo tiempo.

En esta actividad se implementa paralelización con el objetivo de optimizar el procesamiento de imágenes. Debido a que las operaciones sobre imágenes (como filtros, inversiones o desenfoques) suelen ser independientes entre sí, se pueden ejecutar en paralelo, reduciendo significativamente el tiempo total de ejecución del programa.


## Codigo Main

```#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <omp.h>
#include "bmp_headers_v3.h"
#include "bmp_headers_v3_1.h"
#include "desenfoque.h"
#include "desenfoque_g.h"
#include "salec_proc.h"
#include "salec_proc_1.h"
#define NUM_THREADS 18


int main(){
    omp_set_num_threads(NUM_THREADS);

    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
            inv_img("inv_1","Arte.bmp");
            #pragma omp section
            inv_img_color("inv_color_1","Arte.bmp");
            #pragma omp section
            desenfoque("Arte.bmp", "desenfoque", 27);
            #pragma omp section
            desenfoque_g("Arte.bmp", "desenfoque_g", 151);
            #pragma omp section
            espejo("inv_espejo","Arte.bmp");
            #pragma omp section
            espejo_bn("espejo_gris","Arte.bmp");
        }
    }
    
}
```
Este programa está desarrollado en lenguaje C y utiliza la librería OpenMP para implementar paralelización. A partir de distintas librerías creadas durante el curso, se aplican múltiples transformaciones a una imagen de entrada.

- Inversión de imagen horizontal en escala de grises  
- Inversión de imagen vertical en escala de grises  
- Desenfoque con un kernel definido en escala de grises  
- Inversión de imagen horizontal a color  
- Inversión de imagen vertical a color  
- Desenfoque con un kernel definido a color

Cada una de estas funciones modifica la imagen según el procesamiento requerido. Gracias al uso de la directiva #pragma omp sections, cada operación se ejecuta en paralelo como una sección independiente. Esto permite que múltiples transformaciones se realicen simultáneamente, reduciendo el tiempo total de ejecución en comparación con una implementación secuencial.

De las imagen las que utilizaron son las siguientes con sus especificaciones:

- Imágenes 1: prueba1, 46mb, 4928x3264
- Imágenes 2: Test. 48mb, 4096x4096
- Imágenes 3: Arte, 24mb, 2480x3508

y las especificaciones de los equipos en los que se ejecutan son las siguientes
<img width="993" height="273" alt="image" src="https://github.com/user-attachments/assets/660e9bb0-cb2e-4244-9c01-6d7a20c6f42f" />


## Resultados
La gráfica obtenida a partir de los resultados experimentales muestra el rendimiento del programa en distintos equipos.

<img width="970" height="585" alt="image" src="https://github.com/user-attachments/assets/842a33f8-4c23-4f58-8956-bf45162b9c28" />


En el eje horizontal se representan las imágenes procesadas junto con el número de hilos (threads) utilizados en cada ejecución, mientras que en el eje vertical se muestran los tiempos de ejecución obtenidos.

A cada integrante se le asigna un color distinto para facilitar la visualización de los resultados. A partir de la gráfica, se puede observar que al incrementar el número de hilos, el tiempo de ejecución disminuye, evidenciando el beneficio de la paralelización.

Esto demuestra que el uso de múltiples threads permite ejecutar el programa de manera más eficiente, especialmente cuando se procesan varias imágenes o se aplican múltiples transformaciones, como en este caso donde se trabajó con tres imágenes diferentes.


 ## Análisis y conclusión
[falta agregar]