# Manual de usuario

Para obtener el código fuente del proyecto: 
```bash
clone https://github.com/davitru60/ED_Automoviles.git
```

## Uso básico de los distintos menús del programa
### Automoviles
La clase `AutomovilFuncionalidades` tiene métodos para realizar diversas operaciones en la base de datos, como insertar automóviles, obtener automóviles por rango de precio, obtener automóviles por marca y obtener todos los automóviles. También tiene métodos auxiliares para comprobar si se han obtenido resultados de la base de datos y para verificar el rango de precios.

![image](https://user-images.githubusercontent.com/119050022/233013893-c17944c6-7f35-4397-9d9f-5af48c366798.png)


- `insertarAutomovil`: Lee un archivo de texto que contiene información sobre automóviles y llama al método comprobarInsercionAutomovil para insertar cada uno de ellos en la base de datos.

- `obtenerAutomovilesPorRangoDePrecio`: Pide al usuario que ingrese un rango de precios y llama al método comprobarRangoDePrecios para verificar que el rango ingresado sea válido. Luego llama al método obtenerAutomovilPorRangoDePrecio de la clase AutomovilImpDAO para obtener todos los automóviles de la base de datos que se encuentren en el rango de precios especificado y llama al método comprobarExistenciaAutomoviles para verificar si se han obtenido resultados de la base de datos.

- `obtenerAutomovilesPorMarca`: Pide al usuario que ingrese una marca y llama al método obtenerAutomovilesPorMarca de la clase AutomovilImpDAO para obtener todos los automóviles de la base de datos que corresponden a esa marca y llama al método comprobarExistenciaAutomoviles para verificar si se han obtenido resultados de la base de datos.

- `obtenerTodosLosAutomoviles`: Llama al método obtenerTodosLosAutomoviles de la clase AutomovilImpDAO para obtener todos los automóviles de la base de datos y llama al método comprobarExistenciaAutomoviles para verificar si se han obtenido resultados de la base de datos.


### Cliente

![image](https://user-images.githubusercontent.com/119050022/233016577-32334208-ddaf-470c-86fb-ce51c45f7e31.png)


- `buscarCliente`: Esta función solicita al usuario que ingrese el identificador del cliente y utiliza el método "buscarCliente" de la clase "ClienteImpDAO" para buscar el cliente correspondiente en el sistema.

- `verClientes`: Esta función obtiene la lista de todos los clientes registrados en el sistema utilizando el método "verListaCliente" de la clase "ClienteImpDAO" y luego llama al método "comprobarExistenciaClientes" para mostrar los clientes en pantalla.

- `eliminarCliente`: Esta función solicita al usuario que ingrese el identificador del cliente y utiliza el método "eliminarCliente" de la clase "ClienteImpDAO" para eliminar el cliente correspondiente del sistema.

- `aniadirCliente`: Esta función solicita al usuario que ingrese el nombre, apellido, email y teléfono del nuevo cliente y utiliza el método "aniadirCliente" de la clase "ClienteImpDAO" para agregar el nuevo cliente al sistema.

- `Volver al menú`: Regresa al usuario el menú principal

### Ventas
La clase utiliza una instancia de la clase VentaImpDAO del paquete dao para realizar operaciones de base de datos relacionadas con las ventas. También utiliza la clase Venta del paquete entidades para representar objetos de ventas.

![image](https://user-images.githubusercontent.com/119050022/233016721-5b3b26f0-9885-415c-95ad-ab27471d63a0.png)


La clase VentasFuncionalidades define cinco funciones públicas:

- `borrarVenta()`: Esta función pide al usuario un ID de venta y luego utiliza el objeto ventaDAO para eliminar la venta correspondiente de la base de datos.

- `actualizarVentas()`: Esta función solicita al usuario información sobre una venta, crea un objeto Venta y utiliza el objeto ventaDAO para actualizar la venta correspondiente en la base de datos.

- `obtenerTodasLasVentas()`: Esta función utiliza el objeto ventaDAO para obtener todas las ventas de la base de datos y las imprime en la consola.

- `obtenerVentaMedianteID()`: Esta función solicita al usuario un ID de venta y utiliza el objeto ventaDAO para buscar la venta correspondiente en la base de datos. Si la venta se encuentra, se imprime en la consola.

- `insertarListaVentas()`: Esta función solicita al usuario información sobre varias ventas y crea objetos Venta para cada una. Luego utiliza el objeto ventaDAO para insertar las ventas en la base de datos.

