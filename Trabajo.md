# Principio de funcionamiento (main) 'alvarito.c'
## Funciones usadas en el main:
* stdio.h: Proporciona las funciones estándar de entrada/salida.
* string.h: Proporciona funciones para manipular cadenas de caracteres. 
* stdlib.h: Proporciona funciones para la gestión de memoria dinámica.
* alejandria.h: Un archivo de encabezado personalizado que contiene las declaraciones de funciones y estructuras utilizadas en el programa. 
* locale.h: Proporciona funciones para manejar configuraciones regionales, en este caso se utiliza para establecer la configuración regional actual a través de setlocale y permitir el uso de caracteres especiales. En el caso del programa para adaptarse a las exigencias de un trabajo en idioma en español.
## Funcionamiento, lectura del archivo y carga de datos.
###  Declaración de variables y apertura del archivo.

* Se declara la función principal main().
* Se establece la configuración regional utilizando setlocale(LC_CTYPE, "").
* Se declaran e inicializan diversas variables que se utilizarán en el programa, como contadores, punteros y arreglos.
* Se abre el archivo "generacion.txt" en modo lectura ("r") utilizando la función fopen(). Si el archivo no se puede abrir, se muestra un mensaje de error y se finaliza el programa. En caso contrario, se muestra un mensaje de éxito en la apertura y se espera a que el usuario presione una tecla antes de continuar.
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
```C
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include "alejandria.h"
#include<locale.h>

int main(){

    setlocale(LC_CTYPE, "");

    int i = 0, j = 0, k = 0, t = 0, num_datos = 0, num_anio = 0, m = 0, num_mes_por_anio[15], num_mes = 0;
    FILE *archivo;
    char* fila = malloc(10000 * sizeof(char));  // Puntero para almacenar temporalmente cada línea del archivo
    char** filas = NULL;  // Arreglo de punteros para almacenar las líneas del archivo
    int filas_size = 0;  // Tamaño actual del arreglo 'filas'
    char seleccionenergia[24];
    Datos valor_energia[15];  // Arreglo de estructuras para almacenar los datos energéticos

    archivo = fopen("generacion.txt","r");
    if (archivo == NULL){
        printf("No se ha podido abrir el archivo");  // Mensaje de error si no se puede abrir el archivo
        return 0;
    }
    else{
        printf("Archivo abierto correctamente\n");
        system("pause");
        system("cls");
    }

    for (i = 0; i < 23; i++){
        fgets(fila, 10000, archivo);  // Leer una línea del archivo y almacenarla en 'fila'
        filas_size++;
        filas = realloc(filas, filas_size * sizeof(char*));  // Realocar memoria para agregar una nueva línea a 'filas'
        if (filas == NULL) {
            printf("Error\n");  // Mensaje de error si falla la realocación de memoria
            return -1;
        }
        filas[i] = malloc(10000 * sizeof(char));  // Asignar memoria para almacenar la línea en 'filas[i]'
        if (filas[i] == NULL) {
            printf("Error\n");  // Mensaje de error si falla la asignación de memoria
            return -1;
        }
        strcpy(filas[i], fila);  // Copiar el contenido de 'fila' a 'filas[i]'
        memset(fila, 0, 10000);  // Reiniciar 'fila' para la siguiente lectura
    }

    for (i = 0; i < strlen(filas[3]); i++){
        if (filas[3][i] == ','){
            num_datos++;  // Contar la cantidad de comas en la cuarta línea del archivo
        }
    }

    compilar_fechas(filas[4], valor_energia);  // Llamar a la función 'compilar_fechas' para procesar la fecha en la quinta línea del archivo

    for (i = 0; i < 15; i++){
        if (valor_energia[i].fecha[0].anio != 0){
            num_anio++;  // Contar la cantidad de años con datos en 'valor_energia'
        }
    }

    memset(num_mes_por_anio, 0, 15);  // Inicializar el arreglo 'num_mes_por_anio' con ceros

    for (i = 0; i < num_anio; i++){
        for (j = 0; j < 12; j++){
            if (valor_energia[i].fecha[j].mes != 0){
                num_mes_por_anio[i] = num_mes_por_anio[i] + 1;  // Contar la cantidad de meses con datos por cada año en 'valor_energia'
            }
        }
    }

    for (i = 0; i < 18; i++){
        m = i + 5;
        for (j = 0; j < num_anio; j++){
            memset(fila, 0, 10000);  // Reiniciar 'fila' para la siguiente lectura
            strcpy(fila, filas[m]);  // Copiar la línea correspondiente a 'fila'
            titulos(fila, valor_energia, j, i);  // Llamar a la función 'titulos' para procesar los títulos en 'fila'
        }
        compilar(filas[m], valor_energia, num_anio, i, num_mes_por_anio);  // Llamar a la función 'compilar' para procesar los datos en 'fila'
    }

    printf("Compilación de datos terminada...\n");
    system("pause");
    system("cls");

    mostrarMenu(valor_energia,num_anio,num_mes_por_anio,valor_energia,num_anio);  // Llamar a la función 'mostrarMenu' para mostrar el menú de opciones

    free(fila);  // Liberar la memoria asignada a 'fila'

    for (i = 0; i < filas_size; i++) {
        free(filas[i]);  // Liberar la memoria asignada a cada línea en 'filas'
    }

    free(filas);  // Liberar la memoria asignada a 'filas'

    return 0;
}
```
# Librería Alejandría
## Estructuras
```C
typedef struct
{
    char energia[50];
    double cantidad[12];

}Energias;
```
Este bloque define una estructura llamada Energias que tiene dos miembros: energia, que es una matriz de caracteres de tamaño 50, y cantidad, que es una matriz de números de tipo double de tamaño 12. Esta estructura parece almacenar información sobre diferentes tipos de energías y sus cantidades en cada uno de los 12 meses.
```C
typedef struct
{
    int mes;
    int anio;
}fechas;
```
Aquí se define una estructura llamada fechas que tiene dos miembros: mes, que es un número entero para representar el mes, y anio, que también es un número entero para representar el año. Esta estructura parece ser utilizada para almacenar información de fechas.
```C
typedef struct
{
    fechas fecha[12];
    Energias datos[18];
}Datos;
```
Este bloque define una estructura llamada Datos que contiene dos matrices: fecha, que es una matriz de estructuras fechas de tamaño 12, y datos, que es una matriz de estructuras Energias de tamaño 18. La estructura Datos parece combinar información de fechas y energías, con 12 elementos para fechas y 18 elementos para datos de energías.

## Cabeceros de funciones

```C
void compilar_fechas(char fila[], Datos informacion[]);
```
compilar_fechas: Toma una cadena (fila) y un arreglo de estructuras Datos (informacion) como argumentos y realiza la compilación de las fechas del archivo generacion.txt.
```C
void compilar(char fila[], Datos informacion[], int num_anios, int num_fuentes, int meses[]);
```
compilar: Toma una cadena (fila), un arreglo de estructuras Datos (informacion), dos números enteros (num_anios y num_fuentes), y un arreglo de enteros (meses) como argumentos. Realiza la compilación de datos de datos del archivo generacion.txt.
```C
void titulos(char fila[], Datos informacion[], int num_anio, int num_fuente);
```
titulos: Toma una cadena (fila), un arreglo de estructuras Datos (informacion), y dos números enteros (num_anio y num_fuente) como argumentos. Genera los titulos de los distintos datos de energía.
```C
void print_energy_type(Datos informacion[], int num_anios);
```
print_energy_type: Toma un arreglo de estructuras Datos (informacion) y un número entero (num_anios) como argumentos. Está relacionada con la impresión de tipos de energía.
```C
void imprimirTodo(Datos *valor_energia, int num_anio, int *num_mes_por_anio);
```
imprimirTodo: Toma un puntero a una estructura Datos (valor_energia), un número entero (num_anio), y un puntero a un entero (num_mes_por_anio) como argumentos.Se encarga de la impresión de todos los datos del archivo.
```C
void mostrarMenu(Datos *valor_energia, int num_anio, int *num_mes_por_anio, Datos informacion[], int num_anios);
```
mostrarMenu: Toma un puntero a una estructura Datos (valor_energia), un número entero (num_anio), un puntero a un entero (num_mes_por_anio), un arreglo de estructuras Datos (informacion), y un número entero (num_anios) como argumentos. Parece estar relacionada con la impresión de un menú y la manipulación del resto de funciones del trabajo.
```C
void imprimirIndices(Datos informacion);
```
imprimirIndices: Toma una estructura Datos (informacion) como argumento. Está relacionada con la impresión de índices de energía.
```C
void calcularMedia(Datos *informacion, int num_anios);
```
calcularMedia: Toma un puntero a una estructura Datos (informacion) y un número entero (num_anios) como argumentos. Realiza el cálculo de las medias del programa.
```C
void calcularMinimoMaximo(Datos *informacion, int num_anios);
```
calcularMinimoMaximo: Toma un puntero a una estructura Datos (informacion) y un número entero (num_anios) como argumentos. Realiza el cálculo  del mínimo y el máximo en el programa.
```C
void miscelanea(Datos *informacion, int num_anios);
```
miscelanea: Toma un puntero a una estructura Datos (informacion) y un número entero (num_anios) como argumentos. Sirve para dar contexto al trabajo.
```C
void darlachapa();
```
darlachapa: No toma argumentos y no tiene un tipo de retorno especificado. Sirve como complemento de la funcion miscelanea para dar información al usuario si este lo desea.
```C
void archivoBacano(Datos informacion[], int num_anios);
```
archivoBacano: Toma un arreglo de estructuras Datos (informacion) y un número entero (num_anios) como argumentos. Creación de un archivo personalizado con los datos que selecciones el usuario.

## Funciones 

```C
void compilar_fechas(char fila[], Datos informacion[]){
    // Esta función se encarga de compilar las fechas en la estructura Datos
    int i = 0, j = 0, k = 0, mes = 0, anio = 0;
    char titulo[50], separador[] = ",/", *cad_aux;
    cad_aux = strtok(fila, separador); //se utiliza la función strtok para dividir la cadena fila en tokens utilizando los caracteres de separación.
    strcpy(titulo, cad_aux); //Copiamos el primer token con strcpy a la cadena titulo
    while (cad_aux != NULL){
        if (cad_aux != NULL){
            cad_aux = strtok(NULL, separador);
            mes = atoi(cad_aux); // se convierte el token a entero utilizando la función atoi y se asigna a la variable mes
            informacion[k].fecha[j].mes = mes;
            cad_aux = strtok(NULL, separador);
            anio = atoi(cad_aux);
            informacion[k].fecha[j].anio = anio; //El siguiente token (correspondiente al año) y se convierte a entero, asignándolo a la variable anio
            j++;
            if ((j == 12)){
                k++;
                j = 0;
            }
            if (k != 0 && informacion[k-1].fecha[j].anio != atoi(cad_aux) && informacion[k-1].fecha[11].mes == 0){
                k++;   //comprobación para ver si k no es igual a 0 y si el año de la fecha anterior
                j = 0;   //y si el mes de la última fecha del bloque anterior es 0 se incrementa k y se reinicia j a 0.
            }
        }
    }
}
```
La función compilar_fechas toma una cadena fila y una matriz de estructuras Datos como parámetros. Divide la cadena en tokens utilizando los caracteres de separación "," y "/". Luego, copia el primer token a la cadena titulo. A medida que avanza por los tokens restantes, convierte los tokens a enteros utilizando la función atoi y los asigna a la estructura Datos en los campos correspondientes (mes y anio). También maneja el incremento de los índices j y k para seguir el formato de almacenamiento de fechas y datos.
```C
void compilar(char fila[], Datos informacion[], int num_anios, int num_fuentes, int meses[]){
    int i = 0, j = 0, k = 0;
    char separador[] = {'"',','}, *cad_aux;
    // Separar la cadena en tokens usando el separador ","
    cad_aux = strtok(fila, separador);
    // Comprobar si el primer token es diferente de NULL
    if (cad_aux != NULL){
    // Recorrer todos los tokens restantes
        while (cad_aux != NULL){
            // Obtener el siguiente token
            cad_aux = strtok(NULL, separador);
            // Comprobar si el token actual no es NULL
            if (cad_aux != NULL){
            // Convertir el token en un valor flotante y guardarlo en la estructura informacion
                informacion[k].datos[num_fuentes].cantidad[i] = atof(cad_aux);
                i++;
                if (i == meses[k]){
                // Comprobar si se han procesado todos los meses del año actual
                    k++;
                    i = 0; //Pasar al año siguiente y reiniciar contador de mes
                }
            }
        }
    }
}
```
La función compilar se encarga de procesar una cadena de texto y guardar los valores numéricos en la estructura informacion. Utiliza la función strtok para separar la cadena de entrada en tokens utilizando el separador ",",el puntero cad_aux se utiliza para almacenar cada token extraído de la cadena, el primer token se obtiene utilizando strtok(fila, separador). Si este primer token no es NULL, se procede a recorrer los tokens restantes en un bucle while. Dentro del bucle, se obtiene el siguiente token utilizando strtok(NULL, separador). Si el token actual no es NULL, se convierte de cadena a flotante utilizando atof(cad_aux). El valor resultante se almacena en la estructura informacion en la posición correspondiente (informacion[k].datos[num_fuentes].cantidad[i]). Luego, se incrementa el contador i para seguir procesando los meses dentro del mismo año. Si i alcanza el número de meses en el año actual (meses[k]), se reinicia i a 0 y se pasa al siguiente año (k).
Esta función sirve para extraer y almacenar los datos numéricos de la cadena de texto en la estructura de datos para su posterior procesamiento.

```C
void titulos(char fila[], Datos informacion[], int num_anio, int num_fuente){
    char *cad_aux, separador[] = ",";
    int i = 0;
    //separar la cadena en tokens usando como separador ","
    cad_aux = strtok(fila, separador);
    //copiar el primer token a la estructura información
    strcpy(informacion[num_anio].datos[num_fuente].energia, cad_aux);
}
```
Esta función se utiliza para extraer y guardar el título de una cadena de texto en la estructura de datos correspondiente, sirve para identificar la información relacionada con una fuente de energía específica. Utiliza strtok para separar la cadena fila en tokens utilizando como separador ",". El puntero cad_aux se utiliza para almacenar el primer token obtenido. A continuación, se copia el contenido de cad_aux en el campo energia de la estructura informacion[num_anio].datos[num_fuente] utilizando la función strcpy.

```C
void print_energy_type(Datos informacion[], int num_anios) {
    setlocale(LC_CTYPE, "");
    int seleccionenergia, i ,j;
    printf("Introduzca el índice de energia (0-17): ");
    scanf("%d", &seleccionenergia);
    getchar(); // Consumir el carácter de la nueva línea

    //Comprueba que el indice esta en el rango valido de energia.
    if (seleccionenergia >= 0 && seleccionenergia < 19) {
        printf("%s:\n", informacion[0].datos[seleccionenergia].energia);
        //recorre los años y meses para imprimir los datos correspondientes a la energia seleccionada.
        for (j = 0; j < num_anios; j++) {
            for ( i = 0; i < 12; i++) {
                // Comprobar si el mes es diferente de cero (indicando que hay datos disponibles)
                if (informacion[j].fecha[i].mes != 0) {
                    printf("%d/%d: %.15f\n", informacion[j].fecha[i].mes, informacion[j].fecha[i].anio, informacion[j].datos[seleccionenergia].cantidad[i]);
                }
            }
        }
    } else {
        printf("Seleccione una opcion valida.\n");
    }
}
```
Esta función permite imprimir los datos de un tipo de energía específico almacenados en la estructura informacion, mostrando los valores correspondientes a cada mes y año. Solicita al usuario que ingrese un índice de energía dentro del rango válido (0-17). Luego, utiliza un bucle for anidado para recorrer todos los años (num_anios) y meses (12) en la estructura informacion. Si el mes es diferente de cero, lo cual indica que hay datos disponibles para ese mes, se imprime la información correspondiente al tipo de energía seleccionado. Finalmente, si el índice de energía ingresado no está dentro del rango válido, se imprime un mensaje indicando que se debe seleccionar una opción válida.

```C
void imprimirTodo(Datos *valor_energia, int num_anio, int *num_mes_por_anio) {
    int i, j, k;
    setlocale(LC_CTYPE, "");
    //Itera sobre los 18 tipos de energia que hay
    for (k = 0; k < 18; k++) {
        printf("%s:\n", valor_energia[0].datos[k].energia);
        //Recorre cada año
        for (i = 0; i < num_anio; i++) {
        //Recorre todos los meses del año en el que estamos
            for (j = 0; j < num_mes_por_anio[i]; j++) {
            //Imprime toda la información
                printf("%i/%i: %.15f\n", valor_energia[i].fecha[j].mes, valor_energia[i].fecha[j].anio, valor_energia[i].datos[k].cantidad[j]);
            }
        }

        printf("\n");
        system("pause");
        system("cls");
    }
}
```
Esta función permite imprimir todos los datos almacenados en la estructura valor_energia, mostrando los valores correspondientes a cada tipo de energía, mes y año, de forma organizada y separando cada tipo de energía con una pausa y una limpieza de pantalla. Utiliza bucles for anidados para iterar a través de los 18 tipos de energía (k), los años (i) y los meses (j). Imprime el nombre del tipo de energía utilizando printf. Luego, imprime todos los datos correspondientes a cada tipo de energía, año y mes, utilizando printf para mostrar el mes, el año y la cantidad de energía almacenada. Después de imprimir los datos para un tipo de energía, la función hace una pausa con system("pause") y luego limpia la pantalla con system("cls"), lo cual puede depender del sistema operativo utilizado.
```C
void mostrarMenu(Datos *valor_energia, int num_anio, int *num_mes_por_anio, Datos informacion[], int num_anios) {
    int selecciona, tam=10;
    char selecciona2;
    setlocale(LC_CTYPE, "");
    printf("Bienvenido a Electric.Camps de Camps.code\n");
    printf("Álvaro Campos Coria\n Alumno del E-105");
    printf("\n");
    system("pause");
    system("cls");
    printf("Se recomienda al usuario hacer uso de la consulta de índices de energia\n");
    system("pause");
    system("cls");
    printf("Perdone si algunos carácteres del idioma español no aparecen en pantalla de la manera adecuada\n");
    system("pause");
    system("cls");
    printf("Todas las cantidades de energía generada están en GWh\n");
    system("pause");
    system("cls");
    do {

        printf("1. Consultar indices de energias\n");
        printf("2. Imprimir todos los valores\n");
        printf("3. Imprimir un valor en concreto de energía\n");
        printf("4. Calcular media\n");
        printf("5. Maximo y minimo de energias\n");
        printf("6. Miscelanea de datos\n");
        printf("7. Creación de archivo con datos personalizados\n");
        printf("8. Salir\n");
        printf("Ingrese su opción: ");
        scanf("%d", &selecciona);

        switch (selecciona) {
            case 2:
                imprimirTodo(valor_energia, num_anio, num_mes_por_anio);
                system("pause");
                system("cls");
                break;
            case 3:
                print_energy_type(informacion, num_anios);
                system("pause");
                system("cls");
                break;
            case 1:
                imprimirIndices(informacion);
                system("pause");
                system("cls");
                break;
            case 4:
                calcularMedia(informacion,num_anio);
                system("pause");
                system("cls");
                break;
            case 5:
                calcularMinimoMaximo(informacion, num_anios);
                system("pause");
                system("cls");
                break;
            case 6:
                miscelanea(informacion, num_anios);
                system("pause");
                system("cls");
                darlachapa();
                break;
            case 7:
                archivoBacano(informacion,num_anios);
                system("pause");
                system("cls");
                break;
            case 8:
                printf("Saliendo del programa...\n");
                break;
            default:
                printf("Opción inválida. Por favor, ingrese una opción válida.\n");
                system("pause");
                system("cls");
                break;
        }
    } while (selecciona != 8);
}


void imprimirIndices(Datos informacion) {
    int i;
    setlocale(LC_CTYPE, "");
    //Recorre la estructura información
    for (i = 0; i < 18; i++) {
        //Imprime los indices de todas las energias
        printf("%d. %s\n", i , informacion.datos[i].energia);
    }
}
```
La función mostrarMenu presenta un menú al usuario donde se muestran varias opciones. Después de mostrar un mensaje de bienvenida y alguna información adicional, se inicia un bucle do-while que solicita al usuario que ingrese una opción. Dependiendo de la opción seleccionada, se ejecuta un bloque de código específico.

* Si se selecciona la opción 1, se llama a la función imprimirIndices para imprimir los índices de todas las energías disponibles.
* Si se selecciona la opción 2, se llama a la función imprimirTodo para imprimir todos los valores de energía almacenados.
* Si se selecciona la opción 3, se llama a la función print_energy_type para imprimir un valor específico de energía.
* Si se selecciona la opción 4, se llama a la función calcularMedia para calcular la media de los datos de energía.
* Si se selecciona la opción 5, se llama a la función calcularMinimoMaximo para calcular el valor máximo y mínimo de energía.
* Si se selecciona la opción 6, se llama a la función miscelanea para realizar operaciones misceláneas con los datos de energía.
* Si se selecciona la opción 7, se llama a la función archivoBacano para crear un archivo con datos personalizados.
* Si se selecciona la opción 8, se muestra un mensaje de salida y se finaliza el programa.
* Si se ingresa una opción inválida, se muestra un mensaje de error.
```C
void imprimirIndices(Datos informacion) {
    int i;
    setlocale(LC_CTYPE, "");
    //Recorre la estructura información
    for (i = 0; i < 18; i++) {
        //Imprime los indices de todas las energias
        printf("%d. %s\n", i , informacion.datos[i].energia);
    }
}
```
La función imprimirIndices muestra los índices y nombres de todas las energías almacenadas en la estructura informacion. Comienza declarando una variable i para utilizarla como contador en el bucle for. Luego, se establece la configuración local utilizando setlocale(LC_CTYPE, "") para admitir caracteres especiales en la salida. A continuación, el bucle for itera desde 0 hasta 17 (18 energías en total) para recorrer todas las posiciones de la estructura informacion. En cada iteración, se muestra el índice de la energía y su nombre correspondiente utilizando printf.

```C
void calcularMedia(Datos *informacion, int num_anios) {
    int indice, i, k;
    setlocale(LC_CTYPE, "");
    printf("Ingrese el índice de la energía (0-16): ");
    scanf("%d", &indice);
    //Verifica que el indice esta dentro del rango válido.
    if (indice < 0 || indice > 16) {
        printf("Índice inválido.\n");
        return;
    }
    //Recorremos todos los años
    for (i = 0; i < num_anios-1; i++) {
        printf("Año: %d\n", informacion[i].fecha[0].anio);
        double sum = 0;
        //Calculamos la suma de los valores de energía de para el tipo de energía y año actual
        for (k = 0; k < 12; k++) {
            sum += informacion[i].datos[indice].cantidad[k];
        }
        //Cálculo final de la media de ese año
        double media = sum / 12;
        printf("%s: %.5f\n", informacion[i].datos[indice].energia, media);
    }
}
```
La función calcularMedia calcula y muestra la media de los valores de energía para un tipo de energía específico a lo largo de los años, utilizando la estructura de datos informacion. Comienza declarando las variables indice, i y k. Luego, se establece la configuración local utilizando setlocale(LC_CTYPE, "") para admitir caracteres especiales en la salida. A continuación, se solicita al usuario que ingrese el índice del tipo de energía para el cual se calculará la media. Se verifica que el índice esté dentro del rango válido (0 a 16) y, en caso contrario, se muestra un mensaje de "Índice inválido" y se retorna de la función. A continuación, se itera a través de todos los años utilizando el bucle for con la variable i. En cada iteración, se muestra el año actual mediante printf. Se declara una variable sum y se inicializa en 0 para almacenar la suma de los valores de energía correspondientes al tipo de energía y al año actual. Luego, se itera a través de los 12 meses del año utilizando el bucle for con la variable k, y se suma cada valor de energía al acumulador sum. Después de calcular la suma total de los valores de energía para el tipo de energía y el año actual, se calcula la media dividiendo la suma por 12. Finalmente, se muestra el nombre del tipo de energía y la media calculada mediante printf

```C
void calcularMinimoMaximo(Datos *informacion, int num_anios) {
    int indice;
    setlocale(LC_CTYPE, "");
    //Solicita al usuario el índice de energía
    printf("Ingrese el índice de la energía (0-16): ");
    scanf("%d", &indice);
    //Verficamos si el indice está dentro del rango
    if (indice < 0 || indice > 16) {
        printf("Índice inválido.\n");
        return;
    }
    //Bucle para recorrer cada año
    for (int i = 0; i < num_anios-1; i++) {
        printf("año: %d\n", informacion[i].fecha[0].anio);
        double min = informacion[i].datos[indice].cantidad[0];
        double max = informacion[i].datos[indice].cantidad[0];
        int min_mes = 0;
        int max_mes = 0;
        // Encontrar el valor mínimo y máximo de energía y sus respectivos meses
        for (int k = 1; k < 12; k++) {
            if (informacion[i].datos[indice].cantidad[k] < min) {
                min = informacion[i].datos[indice].cantidad[k];
                min_mes = k;
            }
            if (informacion[i].datos[indice].cantidad[k] > max) {
                max = informacion[i].datos[indice].cantidad[k];
                max_mes = k;
            }
        }
        // Imprimir los resultados
        printf("%s\n", informacion[i].datos[indice].energia);
        printf("Mínimo: %.2f (Mes: %d)\n", min, min_mes + 1);
        printf("Máximo: %.2f (Mes: %d)\n", max, max_mes + 1);
    }
}
``` 
La función calcularMinimoMaximo se encarga de calcular y mostrar el valor mínimo y máximo de energía, junto con sus respectivos meses, para un tipo de energía específico a lo largo de los años. Comienza solicitando al usuario que ingrese el índice del tipo de energía para el cual se calculará el valor mínimo y máximo. Se verifica que el índice esté dentro del rango válido (0 a 16) y, en caso contrario, se muestra un mensaje de "Índice inválido" y se retorna de la función. A continuación, se itera a través de todos los años (excepto el último) utilizando el bucle for con la variable i. En cada iteración, se muestra el año actual mediante printf. Se declara una variable min y max para almacenar los valores mínimo y máximo de energía, respectivamente. Se inicializan ambos con el valor del primer mes del primer año (informacion[0].datos[indice].cantidad[0]). Se declaran las variables min_mes y max_mes para almacenar los meses correspondientes a los valores mínimo y máximo de energía. Ambas se inicializan con el valor 0, que representa el primer mes. A continuación, se itera a través de los meses utilizando el bucle for con la variable k, y se compara cada valor de energía con los valores mínimo y máximo actuales. Si se encuentra un valor menor que el mínimo actual, se actualizan tanto el valor mínimo como el mes correspondiente. De manera similar, si se encuentra un valor mayor que el máximo actual, se actualizan ambos. Después de encontrar el valor mínimo y máximo de energía y sus respectivos meses, se imprime el nombre del tipo de energía mediante printf. Luego, se muestra el valor mínimo con el mensaje "Mínimo: [valor] (Mes: [mes])" y el valor máximo con el mensaje "Máximo: [valor] (Mes: [mes])". Los meses se muestran sumando 1 a las variables min_mes y max_mes para ajustar el índice base 0 al formato base 1.

```C
void miscelanea(Datos *informacion, int num_anios) {
    setlocale(LC_CTYPE, "");
    double max_total = 0;
    int max_anio = 0;
    int max_mes = 0;
    int max_fuente = 0;
    // Encontrar el valor máximo de energía en toda la información
    for (int i = 0; i < num_anios; i++) {
        for (int j = 0; j < 17; j++) {
            for (int k = 0; k < 12; k++) {
                if (informacion[i].datos[j].cantidad[k] > max_total) {
                    max_total = informacion[i].datos[j].cantidad[k];
                    max_anio = i;
                    max_mes = k;
                    max_fuente = j;
                }
            }
        }
    }
    // Imprimir el valor máximo y su información relacionada
    printf("Producción máxima: %.2f (Energia: %s, Mes: %d, Año: %d)\n", max_total, informacion[max_anio].datos[max_fuente].energia, max_mes + 1, informacion[max_anio].fecha[0].anio);
    // Calcular y mostrar las medias máxima y mínima de energía por año
    for (int i = 0; i < num_anios-1; i++) {
        double max_media = 0;
        double min_media = DBL_MAX; //La constante DBL_MAX representa el valor máximo finito representable de tipo double. Utilizada para establecer un valor inicial alto para min_media
        int max_fuente_media = 0;
        int min_fuente_media = 0;
        for (int j = 0; j < 17; j++) {
            double sum = 0;
            for (int k = 0; k < 12; k++) {
                sum += informacion[i].datos[j].cantidad[k];
            }
            double media = sum / 12;
            if (media > max_media) {
                max_media = media;
                max_fuente_media = j;
            }
            if (media < min_media) {
                min_media = media;
                min_fuente_media = j;
            }
        }
        printf("Año: %d\n", informacion[i].fecha[0].anio);
        printf("Maxima media: %.2f (Energia: %s)\n", max_media, informacion[i].datos[max_fuente_media].energia);
        printf("Minima media: %.2f (Energia: %s)\n", min_media, informacion[i].datos[min_fuente_media].energia);
    }
}
```
La función miscelanea encuentra y muestra la producción máxima de energía en toda la información, junto con su información relacionada. También calcula y muestra las medias máxima y mínima de energía por año, junto con los tipos de energía asociados a estos valores. Comienza estableciendo el localismo con setlocale(LC_CTYPE, "") para permitir la impresión adecuada de caracteres especiales en español. A continuación, se declara una serie de variables para almacenar información relacionada con los valores máximos encontrados. max_total se inicializa en 0 y se utilizará para almacenar el valor máximo de energía encontrado en toda la información. Las variables max_anio, max_mes y max_fuente se utilizarán para almacenar los índices del año, mes y fuente de energía respectivamente, correspondientes al valor máximo encontrado. Luego, se realiza un bucle anidado para recorrer todos los años, fuentes de energía y meses. Se compara cada valor de energía con max_total y, si es mayor, se actualizan las variables relacionadas con el valor máximo. Una vez que se encuentra el valor máximo de energía en toda la información, se imprime utilizando printf, mostrando también la información relacionada, como el tipo de energía, el mes y el año correspondientes. A continuación, se realiza otro bucle para calcular y mostrar las medias máxima y mínima de energía por año. Para cada año, se inicializan variables como max_media, min_media, max_fuente_media y min_fuente_media que se utilizarán para almacenar los valores correspondientes a las medias máxima y mínima, y las fuentes de energía asociadas. Se realiza un bucle anidado similar al anterior para calcular la suma de los valores de energía de cada fuente de energía en el año actual y, luego, se calcula la media dividiendo la suma por 12 (el número de meses). Si la media es mayor que max_media, se actualizan las variables relacionadas con la media máxima. De manera similar, si la media es menor que min_media, se actualizan las variables relacionadas con la media mínima. Finalmente, se imprime el año correspondiente utilizando printf. Luego, se muestra la máxima media con el mensaje "Máxima media: [valor] (Energia: [tipo de energía])" y la mínima media con el mensaje "Mínima media: [valor] (Energia: [tipo de energía])".

```C
void archivoBacano(Datos *informacion, int num_anios) {
    int indice;
    setlocale(LC_CTYPE, "");
    // Solicitar al usuario el índice de la energía
    printf("Ingrese el índice de la energía (0-16): ");
    scanf("%d", &indice);
    // Verificar si el índice es válido
    if (indice < 0 || indice > 16) {
        printf("Índice inválido.\n");
        return;
    }
    char opcion;
    // Preguntar al usuario si desea calcular la media de esta energía
    printf("¿Desea calcular la media de esta energía? %s (s/n): ", informacion[indice].datos[indice]);
    scanf(" %c", &opcion);
    bool calcularMedia = false;
    // Preguntar al usuario si desea calcular el mínimo y máximo de esta energía
    if (opcion == 's' || opcion == 'S') {
        calcularMedia = true;
    }
    printf("¿Desea calcular el mínimo y máximo de esta energía? (s/n): ");
    // Preguntar al usuario si desea borrar los datos antiguos del archivo
    scanf(" %c", &opcion);
    bool calcularMinimoMaximo = false;
    if (opcion == 's' || opcion == 'S') {
        calcularMinimoMaximo = true;
    }
    if (calcularMedia || calcularMinimoMaximo) {
        printf("¿Desea borrar los datos antiguos del archivo? (s/n): ");
        scanf(" %c", &opcion);
        FILE *fp;
        // Abrir el archivo en modo de escritura o anexado según la respuesta del usuario
        if (opcion == 's' || opcion == 'S') {
            fp = fopen("EsMiEnergia.txt", "w");
        } else {
            fp = fopen("EsMiEnergia.txt", "a");
        }
        // Verificar si se pudo abrir el archivo correctamente
        if (fp == NULL) {
            printf("No se pudo abrir el archivo\n");
            return;
        }
        // Calcular la media, mínimo y máximo de la energía para cada año
        for (int i = 0; i < num_anios-1; i++) {
            fprintf(fp,"Año: %d\n", informacion[i].fecha[0].anio);
            double min = informacion[i].datos[indice].cantidad[0];
            double max = informacion[i].datos[indice].cantidad[0];
            int min_mes = 0;
            int max_mes = 0;
            double sum = 0;
            // Calcular la suma, mínimo y máximo de la energía para cada mes
            for (int k = 0; k < 12; k++) {
                sum += informacion[i].datos[indice].cantidad[k];
                if (informacion[i].datos[indice].cantidad[k] < min) {
                    min = informacion[i].datos[indice].cantidad[k];
                    min_mes = k;
                }
                if (informacion[i].datos[indice].cantidad[k] > max) {
                    max = informacion[i].datos[indice].cantidad[k];
                    max_mes = k;
                }
            }
            fprintf(fp,"%s\n", informacion[i].datos[indice].energia);
            if (calcularMedia) {
                double media = sum / 12;
                fprintf(fp,"Media: %.5f\n", media);
            }
            if (calcularMinimoMaximo) {
                fprintf(fp,"Mínimo: %.2f (Mes: %d)\n", min, min_mes + 1);
                fprintf(fp,"Máximo: %.2f (Mes: %d)\n", max, max_mes + 1);
            }
        }
        //Se cierra el archivo una vez terminado todos los procesos.
        fclose(fp);
    }
}
```
La función archivoBacano realiza varias operaciones relacionadas con los datos de energía contenidos en la estructura informacion y los guarda en un archivo de texto. 
En resumen, la función realiza lo siguiente:

* Solicita al usuario un índice que representa el tipo de energía dentro del rango de 0 a 16.
* Verifica si el índice es válido. Si no lo es, imprime un mensaje de error y retorna.
* Pregunta al usuario si desea calcular la media de esa energía y almacena su respuesta en la variable calcularMedia.
* Pregunta al usuario si desea calcular el mínimo y máximo de esa energía y almacena su respuesta en la variable calcularMinimoMaximo.
* Pregunta al usuario si desea borrar los datos antiguos del archivo y almacena su respuesta en la variable opcion.
* Abre el archivo "EsMiEnergia.txt" en modo de escritura o anexado según la respuesta del usuario. Si no se puede abrir el archivo, imprime un mensaje de error y retorna.
* Dentro de un bucle que recorre los años, realiza los siguientes cálculos:
* Imprime el año actual en el archivo.
* Inicializa variables para el cálculo del mínimo y máximo, y la suma de energía.
* Dentro de un bucle que recorre los meses, realiza los siguientes cálculos:
* Acumula la suma de los valores de energía en sum.
* Actualiza el mínimo y máximo y sus respectivos meses si corresponde.
* Imprime el tipo de energía en el archivo.
* Si calcularMedia es verdadero, calcula la media dividiendo la suma por 12 y la imprime en el archivo.
* Si calcularMinimoMaximo es verdadero, imprime el valor mínimo y máximo junto con sus meses correspondientes en el archivo.
* Cierra el archivo una vez que se han realizado todos los cálculos y escrituras.



