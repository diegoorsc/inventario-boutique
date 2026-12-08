# Inventario Boutique

App de inventario y catálogo para **Nelly Boutique** (Constitución 538, Illapel).

Hay dos versiones:

## 1. `index.html` — el artifact de Claude (el que se usa todos los días)

Espejo del artifact real en claude.ai. Toma fotos del producto + etiqueta de precio, usa IA para extraer nombre, marca, color, talla, material, SKU, código de barras, precio y descripción, y lo guarda en la base de datos propia de Claude (`db`). Permite subir luego cada producto al catálogo de Haulmer/TUU vía Claude en Chrome, y descargar una copia de seguridad en JSON (botón "Descargar copia para el link").

**El artifact en vivo vive en claude.ai, no aquí.** Para seguir editando desde otro chat, hay que copiar/pegar el contenido de este `index.html` como base y volver a publicarlo como artifact ahí.

El visor de artifacts de Claude bloquea toda conexión de red saliente (fetch/XHR/WebSocket) por seguridad, así que esta versión **no puede** conectarse directo a una base de datos externa como Firebase.

## 2. `docs/index.html` — página independiente (GitHub Pages)

No depende de Claude ni de su sesión de chat. Usa Firebase/Firestore (proyecto `nelly-boutique-fd234`) para guardar productos y ventas, con autenticación anónima. Incluye: carga manual de productos, lector de código de barras, reglas de precio fijo por marca, modo Vender con boleta térmica 58mm (`window.print()`), lista con buscador, e importación de la copia de seguridad JSON exportada desde el artifact de Claude.

Se publica como GitHub Pages desde la carpeta `/docs` de la rama `main`.

### Cómo mantener los datos al día entre las dos versiones

No hay sincronización automática entre el artifact de Claude y Firebase (el bloqueo de red de arriba lo impide). Para traer lo nuevo cargado con IA en el artifact a la página del link:

1. En el artifact de Claude, tocar **"Descargar copia para el link (JSON)"**.
2. En la página del link, abrir **"Importar copia de seguridad"** y subir ese archivo.

## Funciones comunes a ambas

- Reglas de precio fijo por marca:
  - Victoria's Secret: $21.990 (sets/kits: $42.990)
  - Lattafa spray: $10.000
  - Armaf spray: $13.000
  - Risala spray: $12.000 (solo formato body spray)
- Control de stock por código de barras (+1/-1 al re-escanear).
- Modo Vender: punto de venta, pago (tarjeta/efectivo), boleta térmica 58mm.
