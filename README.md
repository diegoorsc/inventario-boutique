# Inventario Boutique

App de inventario y catálogo para **Nelly Boutique** (Constitución 538, Illapel).

Toma fotos del producto + etiqueta de precio, usa IA para extraer nombre, marca, color, talla, material, SKU, código de barras, precio y descripción, y lo guarda en una base de datos. Permite subir luego cada producto al catálogo de Haulmer/TUU vía Claude en Chrome.

## Funciones principales

- **Modo Celular**: captura por fotos (producto + etiqueta), análisis con IA.
- **Modo Computador**: cámara/foto solo del producto + lector de código de barras USB.
- **Modo Vender**: punto de venta — escaneo de productos, pago (tarjeta/efectivo), impresión de comprobante térmico (58mm).
- Control de stock por código de barras (+1/-1 al re-escanear).
- Reglas de precio fijo por marca:
  - Victoria's Secret: $21.990 (sets/kits: $42.990)
  - Lattafa spray: $10.000
  - Armaf spray: $13.000
  - Risala spray: $12.000 (solo formato body spray)
- Carga colaborativa vía link compartido (rol Editor), mostrando quién cargó cada producto.
- Cola de procesamiento por lotes para subida masiva de fotos.

## Origen

Este archivo (`index.html`) es un espejo del artifact de Claude "Inventario boutique" (self-contained, usa las capacidades `db`, `assets`, `sample`, `user`, `downloads`, `desktop` de la plataforma de artifacts de Claude). Se sube aquí como respaldo y para poder seguir editándolo desde otras conversaciones si se agotan los usos en una.

**El artifact en vivo (el que realmente se usa) vive en claude.ai, no aquí.** Para seguir editando desde otro chat, hay que copiar/pegar el contenido de este `index.html` como base y volver a publicarlo como artifact ahí.
