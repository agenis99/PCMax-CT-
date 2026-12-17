# PCMax CT
Demo de validación UX/UI para Antonio y Andy. Sitio estático, sin dependencias, con catálogo, perfiles simulados, carrito, pedidos, inventario y edición de productos con fotos locales. Los datos y precios son ficticios y se guardan en localStorage; no se sincronizan entre dispositivos. No hay autenticación, pagos ni reservas concurrentes reales. No introducir datos confidenciales.

## Publicación
En Settings > Pages > Build and deployment, seleccionar Deploy from a branch, main, / (root), Save. Abrir la URL que GitHub muestre. Para instalar en Android usar el menú del navegador; en iOS, Safari > Compartir > Añadir a pantalla de inicio.

## Validación
Probar búsqueda, categorías, compra de ejemplo, cambio de perfil desde Cuenta, precios preferenciales, alta y edición de producto y descuento de inventario. Siguiente fase: Supabase Auth, RLS, almacenamiento y transacciones atómicas de inventario.

## v0.3 — Galería de producto
Ficha de demostración del HP ProDesk 400 G6 SFF con monitor HP, basada en las fotos proporcionadas. Imágenes exteriores retocadas con IA y comprimidas en WebP. Configuración de etiqueta pendiente de verificación física; precio, stock y costo sin confirmar, compra deshabilitada por defecto. Los usuarios que ya guardaron inventario local reciben el nuevo producto sin perder su estado previo.
