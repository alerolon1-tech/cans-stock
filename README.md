# CANS Stock

App de stock e insumos para **CANS – Cocina Animal Natural y Saludable** (viandas caseras, envasadas al vacío y congeladas, para perros).

Es una primera versión de prueba, pensada como idea base para adaptarla a lo que CANS necesite. Nada está cerrado.

- **Web (la que se usa):** https://alerolon1-tech.github.io/cans-stock/
- **Datos y usuarios:** Firebase, proyecto `cans-stock`

## Qué hace hoy

- Stock por sabor (Cerdo, Vaca, Pollo) y tamaño (150, 300, 450 y 600 g).
- Cocinar: cargar tandas escribiendo la cantidad y la fecha de congelado.
- Vender: registrar ventas escribiendo la cantidad. Descuenta de la tanda más vieja (primero en entrar, primero en salir).
- Insumos: lista con cantidades y mínimos, con una lista sugerida a partir de las recetas.
- Historial con "Deshacer".
- Avisos: stock bajo (mínimo configurable en la pestaña Stock) y viandas por vencer (vencen a los 90 días, aviso a los 21).
- Datos compartidos en la nube entre todos los dispositivos, con ingreso por correo y contraseña.

## Cómo está armado

Es una sola página, sin frameworks: **todo el programa está en `www/index.html`** (HTML, estilos y JavaScript). No hay paso de compilación para la web.

| Archivo | Qué es |
| --- | --- |
| `www/index.html` | La app completa: portada, pestañas, ingreso, cálculo de stock, estilos |
| `www/config.js` | Datos de conexión a Firebase (`window.CANS_CONFIG`). No es secreto: la seguridad está en las reglas de Firestore y en el ingreso con usuario |
| `www/manifest.webmanifest`, `www/sw.js`, `www/icons/` | Para instalarla como app (PWA): ícono, nombre y funcionamiento sin conexión |
| `www/logo-crema.svg`, `www/logo-bosque.svg` | Logo original de CANS, en crema y en verde bosque |
| `firestore.rules` | Reglas de seguridad de la base de datos. Solo entran usuarios con sesión. Se pegan a mano en Firebase, no se publican solas |
| `capacitor.config.json`, `package.json`, `resources/` | Para armar la app de Android (Capacitor) con su ícono y pantalla de inicio |
| `.github/workflows/web.yml` | Publica la web en GitHub Pages en cada cambio a `main` |
| `.github/workflows/apk.yml` | Arma el APK de Android en cada cambio a `main` y lo publica en **Releases** |

### Datos

Se guardan en Firestore, en estas colecciones:

- `mov`: movimientos de stock. Campos: `id`, `ts`, `type` (`prod`, `venta`, `merma` o `ajuste`), `f` (sabor), `s` (tamaño en gramos), `q` (cantidad), `date` (fecha de congelado), `nota`, `order`.
- `ins`: insumos. Campos: `id`, `name`, `unit`, `qty`, `min`.
- `cfg`: configuración. El documento `main` guarda el mínimo de stock (`min`).

El stock **no se guarda como un número**: se calcula sumando y restando los movimientos, por tandas. Por eso "Deshacer" borra el movimiento y todo se recalcula.

Si no hay configuración de Firebase, la app guarda los datos solo en el dispositivo (modo local), útil para probar.

### Marca

- Títulos: **Unbounded** 800, con `letter-spacing: -0.02em`.
- Texto: **Bricolage Grotesque**.
- Colores: crema `#FBF7E4`, verde bosque `#1F3B2D`, verde claro `#81A969`.

## Publicar cambios

1. Cambiar los archivos y guardar el cambio en la rama `main`.
2. La web se actualiza sola en unos minutos (GitHub Actions, pestaña **Actions**).
3. Para ver la versión nueva: recargar la página o cerrar y volver a abrir la app.

## Android

El APK se arma solo y queda en **Releases** (usar el de número más alto). Está firmado con la llave de depuración. Para que cada versión se instale **encima** de la anterior hace falta guardar una llave fija como secreto del repositorio, llamado `ANDROID_KEYSTORE_B64` (Settings, Secrets and variables, Actions). Sin ese secreto, cada APK se firma con una llave nueva y hay que desinstalar la app antes de instalar la siguiente. En iPhone se usa la web instalada desde Safari ("Agregar a pantalla de inicio").

## Ideas para seguir

- Recetas con gramos por vianda, descontando insumos al cargar una tanda.
- Pedidos de la semana y "qué cocinar".
- Lista de compras a partir de los mínimos de insumos.
- Conteo físico del freezer y ajuste de diferencias.
- Costo y margen por vianda.
- Packs de 7, 15 y 30 viandas.
- Clientes y entregas por zona.

## Cosas a tener en cuenta

- Firebase está en el plan gratuito (Spark), sin tarjeta. Si se superara el límite mensual, ese servicio se corta hasta el mes siguiente.
- No hay roles: cualquier persona con usuario ve y cambia todo.
- Las cuentas se crean a mano en Firebase, en Authentication, Usuarios. La app no tiene pantalla de registro, a propósito.
- Nunca guardar contraseñas ni la llave de firma en el repositorio, que es público.
