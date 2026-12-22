# 0008. Revocar la clave de la API al desvincular

- **Fecha**: 22/12/2026
- **Aprobada por**: el usuario.

## Contexto

La clave se conservaba al desvincular para reutilizarla al volver a vincular. Desde la 1.0.1 permite escribir
([decisión 0007](0007-clave-de-lectura-y-escritura.md)), así que una tienda desvinculada seguía dando acceso a sus datos.

## Decisión

- **Desvincular tienda** borra de WooCommerce la clave que guarda el plugin y sus opciones, también si shopea.me no
  confirma la baja. Las claves que haya creado el usuario no se tocan.
- Al volver a vincular se genera otra; el servidor la recibe porque reactiva la tienda con las claves nuevas.
- **Borrar datos de la app** sigue sin tocar la clave: no avisa a shopea.me, donde la tienda puede seguir en uso.

## Consecuencias

Si shopea.me no confirma la baja, la tienda puede seguir activa allí con la clave revocada, y al vincularla otra vez el
servidor responde `shop-already-exists` sin cambiar la clave. Por eso el aviso pide desvincularla antes en shopea.me.
