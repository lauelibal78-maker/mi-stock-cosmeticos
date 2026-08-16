# Mi Stock Cosméticos — cómo instalarla en tu celular

Esta app funciona 100% en tu navegador y no necesita tienda de aplicaciones.
Los datos (productos, stock, ventas) se guardan **en tu celular**, no en internet.

## Paso 1: subir los archivos a un link propio (2 minutos, gratis)

Necesitás que estos archivos tengan una dirección web (https://...) para poder
"instalar" la app con ícono y que funcione sin conexión. La forma más simple:

1. Andá a **https://app.netlify.com/drop** desde la computadora.
2. Arrastrá la carpeta completa (o el .zip descomprimido) a la página.
3. En segundos te da un link tipo `https://algo-al-azar.netlify.app`.
4. Ese link es tu app. Podés cambiar el nombre del sitio en "Site settings"
   si querés algo más lindo, como `mi-stock-cosmeticos.netlify.app`.

(Alternativas equivalentes: GitHub Pages, Vercel, Firebase Hosting — cualquiera
sirve, Netlify Drop es el que no pide cuenta para probar rápido.)

## Paso 2: instalar el ícono en el celular

**Android (Chrome):**
1. Abrí el link de tu app en Chrome, desde el celular.
2. Tocá los 3 puntitos (⋮) arriba a la derecha.
3. Tocá **"Instalar app"** o **"Agregar a pantalla de inicio"**.
4. Listo: te va a aparecer el ícono "Mi Stock Cosméticos" como cualquier app.

**iPhone (Safari):**
1. Abrí el link en Safari (tiene que ser Safari, no Chrome).
2. Tocá el botón compartir (el cuadradito con la flecha hacia arriba).
3. Tocá **"Agregar a pantalla de inicio"**.
4. Listo: mismo ícono, misma experiencia de app.

## ¿Qué incluye?

- 📱 Ícono y nombre propio ("Mi Stock Cosméticos")
- 📷 Lector de código de barras con la cámara del celular
- 🔎 Búsqueda automática del producto por código (usando la base pública
  Open Beauty Facts) cuando lo escaneás por primera vez
- 🖼️ Foto del producto (sacada con la cámara o elegida de la galería)
- 📦 Control de stock por producto
- 🛒 Registro de ventas (descuenta stock y calcula ganancia automáticamente)
- 💰 Costo, precio de venta y ganancia por producto y por período
- ⚠️ Alertas de stock mínimo
- 💾 Guardado permanente en el celular (funciona sin internet una vez instalada)
- 🔄 Historial de entradas, salidas y ventas
- 📊 Resumen del negocio (unidades, valor de stock, ventas del día/mes)
- 📤 Exportación del inventario a CSV o JSON (para abrir en Excel, por ejemplo)

## Notas importantes

- La búsqueda automática por código de barras depende de que el producto
  esté cargado en una base pública internacional; muchos cosméticos locales
  no van a aparecer — en ese caso simplemente completás los datos a mano
  (nombre, marca, precio, foto), una sola vez por producto.
- Los datos quedan guardados en el navegador de tu celular. Si desinstalás
  la app o borrás datos del navegador, se pierde la información — por eso
  te recomendamos exportar el inventario (CSV/JSON) de vez en cuando como
  respaldo, desde la pestaña "Resumen".
- Si querés usarla desde dos celulares con el mismo inventario compartido,
  avisame: esa versión necesita una base de datos en la nube (por ejemplo
  Firebase) en vez de guardado local, y te la puedo armar aparte.
