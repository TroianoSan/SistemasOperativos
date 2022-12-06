## 1. Cuando se ejecuta el main con la opción -d, ¿qué se está mostrando en la pantalla?

- El main con la opcion -d es para debuggear, muestra informacion extra proveida por fuse.

## 2. ¿Hay alguna manera de saber el nombre del archivo guardado en el cluster 157?

- Se puede, debemos recorrer el arbol de directorios desde la raiz leyendo subdirectorios y archivos, utilizando el campo start_cluster del fat_file y la funcion fat_table_get_next_cluster() recorremos los clusters del archivo hasta llegar a un EOC o encontrar el cluster numero 157.

## 3. ¿Dónde se guardan las entradas de directorio? ¿Cuántos archivos puede tener adentro un directorio en FAT32?

- Las entradas de directorio estan guardadas en el area de clusters como los archivos. Los contenidos de un directorio estan representados por un conjunto de entradas guardadas en un cluster. Este cluster esta señalizado por la dir_entry. 	
- La cantidad de archivos que puede haber en un directorio son 16 (con la implementacion dada).

## 4. Cuando se ejecuta el comando como ls -l, el sistema operativo, ¿llama a algún programa de usuario? ¿A alguna llamada al sistema? ¿Cómo se conecta esto con FUSE? ¿Qué funciones de su código se ejecutan finalmente?

- Ls es un programa de usuario, internamente llama algunas funciones que realizan system calls. estas son manejadas por el FUSE, el cual se comunica con el espacio de usuario cuando se llama a una de estas. 
- Cuando se ejecuta ls -l se llama a fat_fuse_readdir() que lee las entradas de un directorio y las escribe en un buffer usando la funcion filler. La usamos para esconder el directorio "bb" evitando que se agregue al buffer. 

## 5. ¿Por qué tienen que escribir las entradas de directorio manualmente pero no tienen que guardar la tabla FAT cada vez que la modifican?

- Las entradas de directorio serian la informacion adentro de los bloque de archivos. La FAT es una tabla compuesta por entradas que indican el siguiente bloque del archivo, esta misma se encuentra mapeada en memoria, por lo que se puede seguir modificando sin necesidad de tocar lo que hay en el disco


## 6. Para los sistemas de archivos FAT32, la tabla FAT, ¿siempre tiene el mismo tamaño? En caso de que sí, ¿qué tamaño tiene?

- Es de tamaño variable, es proporcional al del disco, se mantiene fijo una vez creada y montada la imagen.
- Como maximo, puede tener 16 TB con un tamaño de sector de 4096 bytes.
