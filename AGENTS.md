Plugin **Shopeame** para WordPress y WooCommerce: conecta una tienda WooCommerce con el servicio shopea.me, que hace de
intermediario entre las tiendas online y el ERP FacturaScripts del cliente. No está en el directorio de WordPress.org:
se descarga de las releases del repositorio público de GitHub (slug y carpeta `shopeame`) y WordPress ofrece sus
versiones nuevas en **Plugins** gracias a la cabecera `Update URI`.

Antes de tocar nada lee [`Doc/Context/README.md`](Doc/Context/README.md): es el índice del contexto (temas y
decisiones) y dice qué archivo abrir para cada tema; no hace falta leerlo todo. Las reglas de trabajo están en
[`Doc/Context/00-reglas-de-trabajo.md`](Doc/Context/00-reglas-de-trabajo.md): léelas siempre.

Lo que no se salta nunca:
- El otro extremo es el plugin **ShopeameServer** de FacturaScripts (`../facturascripts/Plugins/ShopeameServer`,
  controladores `WebHooks` y `ConnectShop` y clase `Lib/Shopeame/ShopLinkNotifier`): cualquier cambio en los eventos,
  los datos enviados o la firma se hace a la vez en los dos lados.
- Antes de hacer o explicar algo, contrasta la forma correcta en la documentación oficial de WordPress
  (https://developer.wordpress.org) y de WooCommerce (https://developer.woocommerce.com/docs/).
- El plugin mantiene las buenas prácticas de las directrices de WordPress.org y pasa Plugin Check sin más errores ni
  advertencias que los dos propios del directorio (`Update URI` y `load_plugin_textdomain()`); ver
  [`Doc/Context/04-distribucion-y-actualizaciones.md`](Doc/Context/04-distribucion-y-actualizaciones.md).
- Cada release de GitHub lleva el `info.json` del que depende el aviso de actualizaciones: la versión se publica
  siempre con la acción **Crear Release**.

## Documentación

| Ruta | Para quién | Qué guarda |
|---|---|---|
| [`Doc/Dev/`](Doc/Dev/) | Quien mantiene el plugin | Solo la guía de desarrollo y publicación; no se publica en la forja |
| [`Doc/Context/`](Doc/Context/) | El equipo y los agentes | Por qué el código es como es: las decisiones tomadas, con su índice en `README.md` |

- La documentación se actualiza en el mismo trabajo que cambia el código; una decisión nueva se anota en
  `Doc/Context/Decisiones/` y en su índice.
- **La documentación de uso y la del protocolo no están en este repositorio**: viven en el plugin Shopeame de
  FacturaScripts (`../facturascripts/Plugins/Shopeame/Doc`) y se publican desde su ficha en facturascripts.com, para
  que el usuario lo tenga todo en un solo sitio. Las páginas de WooCommerce son las que cuelgan de
  `conectar-woocommerce.md` en el `Doc/forja.json` del plugin (más, en `Doc/Dev`, el endpoint de vinculación y los
  eventos de WooCommerce). Al cambiar el plugin (pantallas, pasos, textos, eventos o firma), actualízalas en el mismo
  trabajo, con sus capturas en `Doc/Assets` de ese plugin. Ver la decisión de centralizarlas en
  `Doc/Context/Decisiones/`.
- `Doc/`, `AGENTS.md`, `CLAUDE.md` y `README.md` no van en el zip del plugin (`.distignore`).
- `CLAUDE.md` solo importa este archivo (`@AGENTS.md`). Las instrucciones locales que no se versionan van en
  `CLAUDE.local.md` (Claude Code) o `AGENTS.override.md` (Codex).
