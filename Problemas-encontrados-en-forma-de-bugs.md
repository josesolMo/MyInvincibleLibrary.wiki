## Problema en la sobre escritura de archvos JSON
Para la realización de las funciones "Commit" y "RollBack" se utilizó un archivo JSON como "Backup", de este modo al modificarse el archivo original, la información no se perdía. Sin embargo, a la hora de ejecutar el programa resultaba que se borraba alguno de los archivos completamente.

**Solución:** Nos dimos cuenta que a la hora de abrir el archivo como "write", no se ejecutaba la función "close(file)", dejando así el archivo expuesto a pérdidas. Se corrigió este detalle y todo funcionó como debería.

## Problema con agragar objetos JSON a otros objetos JSON
Al trabajarse las galerías e imagenes como una "Jerarquía", fue necesario incluir varios objetos JSON dentro de otros. El problema surgió cuando al agregar estos objetos, saltaba un error de SIGSEV(Segmentation fault).

**Solución:** Sucede que al instanciar un objeto json_object utilizando la librería "json-c", es necesario inicializar este objeto igualandolo a varias funciones incluidas en ésta librería, tales como: "json_object_new_array()","json_object_new_string(string s)" y "json_object_new_object()"
Si esto no se hace, no se toma correctamente la referencia al objeto JSON, a eso se debe el SIGSEV.

## Problema al agregar objetos JSON de tipo string
Ya sabiendo que los objetos deben ser instanciados con las funciones respectivas que "json-c" ofrece,nos econtramos con un error en donde no se aceptan las variables de tipo **"string"** al introducirlos en la función **json_object_new_string(string s)**.

**Solución:** Resulta que la función **json_object_new_string(string s)** solo recibe cadenas de "char", para poder introducir variables de tipo "string", se deben pasar a una cadena de char propiamente con la función **.c_str()**.

## Problema al recibir json_object_new_array
Al recorrer un array de arrays (Matriz), no se puede recorrer igual que una matriz de c++.

**Solución:** Se tiene que crear nuevos json_object_array por cada indice del array, y ya con esto se recorre normalmente. Si el array se envia vacio, se recorre el primer elemento y se definieron diferentes parametros el cual contenia dicho elemento. Con ello se retornaban diferentes messageBox de precaucion.

## Problema Ruben

**Solución:** Ruben

## Problema de inserción de datos
Cuando se insertan datos mendiante el comando de INSERT, se colocan los datos con un "/", al princio de estos.