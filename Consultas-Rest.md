Se detallan las consultas Rest que se le pueden hacer a la API.

### Consultas sobre el local

* http://localhost:8080/local -> Crea un local
router.route('/local').post(Local.nuevoLocal);

* http://localhost:8080/local/{idLocal} -> Devuelve un local según su {idLocal}
router.route('/local/:idLocal').get(Local.getById);

* http://localhost:8080/local/{idLocal}/producto -> Crea un producto y se le asigna a ese local. Se crea aquí el producto porque un producto no puede existir sin un local.
router.route('/local/:idLocal/producto').post(Local.nuevoProductoLocal);

* http://localhost:8080/local/{idLocal}/productos -> Devuelve los productos de un local buscado por {idLocal}
router.route('/local/:idLocal/productos').get(Local.getPorductosLocal);

### Consultas sobre el producto

* http://localhost:8080/producto/productos -> Devuelve todos los productos
router.route('/producto/productos').get(Producto.getPorductos);

* http://localhost:8080/producto/{nombreProducto} -> Buscas los productos que contengan {nombreProducto}
router.route('/producto/:nombre').get(Producto.getProducto);

* http://localhost:8080/producto/{idProducto} -> Actualiza un producto
router.route('/producto/:idProducto').put(Producto.actualizar);