**Archivos**

 * Se hará uso de sistemas de archivos para el almacenamiento de información necesaria para un correcto funcionamiento de las partes del programa. Para la parte de MetadataDB se utiliza un archivo JSON para almacenar ordenadamente la metadata propia de cada imagen. Este archivo es dividido y organizado en una jerarquía que consiste en galerías que podrían contener imágenes. Son recorridos y modificados para hacer uso de su información. Se utiliza un archivo JSON paralelo que sirve como respaldo, utilizado por las funciones de commit y rollback.

**Directorios**

 * Cuando se simula el RAID 5, se debe hacer referencia a un sistema de almacenamiento de datos. Por medio de los directorios, se pueden crear carpetas que simularán la cantidad de discos necesaria. Para esta implementación se utilizaron 4 de estos. En estos, se guardan las partes de la imagen dividida para simular el striping de datos en los discos del RAID. Una de las carpetas se utiliza para guardar un archivo de texto que contiene un bit de paridad proveniente del cálculo con XOR de las tres partes de la imagen. El bit de paridad puede ayudar a recuperar datos perdidos de algún disco.