# Principio de funcionamiento (main)
## Funciones usadas en el main:
* stdio.h: Proporciona las funciones estándar de entrada/salida.
* string.h: Proporciona funciones para manipular cadenas de caracteres. 
* stdlib.h: Proporciona funciones para la gestión de memoria dinámica.
* alejandria.h: Un archivo de encabezado personalizado que contiene las declaraciones de funciones y estructuras utilizadas en el programa. 
* locale.h: Proporciona funciones para manejar configuraciones regionales, en este caso se utiliza para establecer la configuración regional actual a través de setlocale y permitir el uso de caracteres especiales. En el caso del programa para adaptarse a las exigencias de un trabajo en idioma en español.
## Funcionamiento, lectura del archivo y carga de datos.
###  Declaración de variables y apertura del archivo.

1. Se declara la función principal main().
2. Se establece la configuración regional utilizando setlocale(LC_CTYPE, "").
3. Se declaran e inicializan diversas variables que se utilizarán en el programa, como contadores, punteros y arreglos.
4. Se abre el archivo "generacion.txt" en modo lectura ("r") utilizando la función fopen(). Si el archivo no se puede abrir, se muestra un mensaje de error y se finaliza el programa. En caso contrario, se muestra un mensaje de éxito en la apertura y se espera a que el usuario presione una tecla antes de continuar.

### Compilación de datos.

* Se utiliza un bucle for para leer las primeras 23 líneas del archivo. Se utiliza la función fgets() para leer cada línea y se almacena temporalmente en un puntero llamado fila.Se incrementa el tamaño del arreglo filas y se asigna memoria para almacenar la línea leída. Si ocurre algún error en la asignación de memoria, se muestra un mensaje de error y se finaliza el programa. A continuación, se copia el contenido de fila al arreglo filas[i] y se reinicia fila para la siguiente lectura.
* Se cuenta la cantidad de comas en la cuarta línea del archivo para determinar la cantidad de datos a procesar. Se utiliza un bucle for y la función strlen() para recorrer cada carácter de la línea y contar las comas encontradas. El resultado se almacena en la variable num_datos.
* Se llama a la función compilar_fechas() para procesar la fecha en la quinta línea del archivo. Se pasa como argumento la quinta línea y un arreglo de estructuras llamado valor_energia. Esta función procesa la cadena de la fecha y almacena los datos en la estructura valor_energia.
* Se cuenta la cantidad de años con datos en valor_energia utilizando un bucle for para recorrer las estructuras en valor_energia. Si el año en la estructura no es cero, se incrementa la variable num_anio.
* Se inicializa un arreglo llamado num_mes_por_anio con ceros utilizando la función memset().
* Se cuenta la cantidad de meses con datos por cada año en valor_energia. Se utilizan bucles for anidados para recorrer las estructuras en valor_energia. Si el mes en la estructura no es cero, se incrementa la posición correspondiente en num_mes_por_anio.
* Se procesan los datos de consumo de energía en cada línea del archivo utilizando un bucle for. Se utiliza la función titulos() para procesar los títulos en cada línea y la función compilar() para procesar los datos y almacenarlos en valor_energia.
* Se muestra un mensaje de finalización del procesamiento de datos y se espera a que el usuario presione una tecla antes de continuar.
### Compilación existosa y llamada a la función Menú
* Se llama a la función mostrarMenu() para mostrar un menú de opciones basado en los datos compilados en valor_energia. Se pasan como argumentos valor_energia, num_anio y num_mes_por_anio.
* Se libera la memoria asignada al puntero fila utilizando free().
* Se utiliza un bucle for para liberar la memoria asignada a cada línea en filas utilizando free().
* Se libera la memoria asignada a filas utilizando free().
* Finalmente, se devuelve 0 para indicar que el programa se ejecutó correctamente y se finaliza la función main().