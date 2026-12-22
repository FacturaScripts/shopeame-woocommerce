# 0007. Clave de la API de lectura y escritura

- **Fecha**: 22/12/2026
- **Aprobada por**: el usuario.

## Contexto

La clave se creaba con permiso `read`, suficiente para copiar pedidos. Pero shopea.me también permite enviar stock,
precios y productos del ERP a la tienda, y con esa clave WooCommerce responde 401. Se vio en wp.localhost al probar un
pedido de principio a fin.

## Decisión

- La clave se crea con `read_write`.
- Al actualizar desde la 1.0.0 se amplía el permiso de la clave guardada por el plugin, sin cambiarla: no hay que volver a
  vincular la tienda. Las claves que haya creado el usuario no se tocan.
- El `readme.txt` lo dice en la descripción, las preguntas frecuentes, el registro de cambios y el aviso de actualización.

WooCommerce no permite limitar una clave por recurso (solo `read`, `write` y `read_write`), así que no se puede hacer como
en PrestaShop, donde la clave solo escribe en productos, variantes, stock y atributos.

## Alternativas descartadas

- **Pedir al usuario que regenere la clave**: cambia la clave y obliga a vincular otra vez.
- **Dejarla en lectura y avisar en shopea.me**: las opciones de stock, precios y productos seguirían sin funcionar.
