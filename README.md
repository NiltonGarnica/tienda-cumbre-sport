# Cumbre Sport (Deportes)

Tienda estática de demostración para el proyecto [E-Commerce Aggregator](https://github.com/NiltonGarnica/ecommerce-aggregator). Se publica con GitHub Pages y el ETL en Go la lee con Lightpanda.

## Catálogo en el DOM

Cada producto es un `<article class="product">` con:

| Dato | Dónde está |
| --- | --- |
| SKU | atributo `data-sku` |
| Referencia común entre tiendas | atributo `data-ref` |
| Nombre | `.product-name` |
| Categoría | `.product-category` |
| Precio | `.product-price` (formato de esta tienda: `$b 1250,50`) |
| Stock | `.product-stock` (formato de esta tienda: `Disponible (5)` / `No disponible`) |
| Descripción | `.product-description` |

Productos: 9.
