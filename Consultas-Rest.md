Se detallan las consultas Rest que se le pueden hacer a la API.

### Consultas sobre el local
router.route('/local').post(Local.nuevoLocal);
router.route('/local/:idLocal').get(Local.getById);
router.route('/local/:idLocal/producto').post(Local.nuevoProductoLocal);
router.route('/local/:idLocal/productos').get(Local.getPorductosLocal);

Consultas sobre el producto
router.route('/producto/productos').get(Producto.getPorductos);
router.route('/producto/:nombre').get(Producto.getProducto);
http://192.168.0.107:8080/producto/
router.route('/producto/:idProducto').put(Producto.actualizar);