**¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?**
Se utiliza LEFT JOIN ya que se busca aquellos productos del catálogo que nunca tuvieron ventas, de manera que
queremos ver todos los productos de nuestra catálogo y sus ventas asociadas. Con el LEFT JOIN podemos traer TODOS 
los productos del catálogo y asociarlos a las ventas, si algún producto trae valores NULL en las columnas de ventas,
entonces quiere decir que nunca se vendió. Un ejemplo concreto del ejercicio son los productos Hub USB-C 7p y Parlante Bluetooth,
los cuales son productos que pertenecen al catálogo, pero que nunca fueron vendidos puesto a que trae valores NULL en 
aquellas columnas correspondientes a las tablas de ventas.
No se utiliza INNER JOIN ya que este tipo de JOIN devuelve únicamente las columnas coincidentes en ambas tablas, de 
manera que nos mostraría solamente los productos del catálogo que fueron vendidos y no podríamos identificar
aquellos productos que nunca fueron vendidos, sino que veríamos solo los que presentaron ventas.

**¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?**
En este caso utilicé RIGHT JOIN ya que se busca identificar ventas que estén asociadas a productos inexistentes en el 
catálogo. La tabla que está a la izquierda es productos y la que está a la derecha es la tabla de ventas. Al utilizar RIGHT JOIN, 
considerando que la tabla ventas es la que se encuentra a la derecha, la consulta devuelve todos los registros de la tabla ventas
y aquellos coincidente de la tabla de productos (a la izquierda). Al incluir todos los registros de ventas, se puede identificar
más fácilmente aquellas que poseen un producto inexistente en el catálogo puesto a que traerá valores NULL en las columnas 
correspondientes a la tabla productos.
Un ejemplo concreto del ejercicio es la venta cuyo id es 10, este es un registro de ventas que incluye un producto inexistente en el 
catálogo ya que los valores de nombre, categoría y total son NULL.

**¿Qué representan los valores NULL en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que venta_id sea NULL en la 
Consulta 1 y que producto_id de productos sea NULL en la Consulta 2.**
En la consulta 1, los valores NULL representan productos del catálogo que no tuvieron ventas. Por ejemplo, en los datos se observa que los 
productos Hub USB-C 7p y Parlante Bluetooth poseen valores NULL en aquellas columnas asociadas a la tabla ventas. Esto quiere decir que, para 
estos dos productos, no encontró registros coincidentes en la tabla de ventas, de manera que se interpreta que no hay registros de ventas para 
los mismos. 
En la consulta 2, los valores NULL son aquellas ventas que se registraron con un producto que no existe en el catálogo. Por ejemplo, la venta 
cuyo ID es 10, refiere a un artículo inexistente en el catálogo. 

**¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?**
Usaría FULL OUTER JOIN cuando se busca revisar todos los datos de ambas tablas, y no queremos perder ningún registro de ninguna de las dos tablas. 
Esto resultaría útil para ver todos los datos de forma completa, identificando tanto productos sin ventas como ventas que refieren a un producto 
inexistente. Resultaría útil para auditorías. 
