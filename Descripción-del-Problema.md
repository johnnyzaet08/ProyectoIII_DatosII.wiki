En este proyecto se pretende crear un sistema de archivos basados en registros, semejando una base de datos NoSQL. La cual se constituirá de una arquitectura distribuida llamada “Shaed Disk Architecture”, la misma tendrá los siguientes componentes:

DiskNode: Esta sección se encargará de almacenar los datos del cliente. Cada nodo contará con otra aplicación llamada TECFS-Disk la cual carga parámetros mediante un archivo XML, esta se asegura que los discos de DiskNode sean de un tamaño estático y que sus bloques contengan el mismo tamaño para todos.

Controller Node: Se encarga de toda la gestión del almacenamiento y lectura de los libros que forman parte del RAID.

Por otra parte, se implementará una aplicación de prueba la cuál verifica el funcionamiento del código. Recibe una carpeta y este inserta todos los libros al RAID creado anteriormente. Se deben de desarrollar funcionalidad para que se pueda visualizar los libros que retorna.
