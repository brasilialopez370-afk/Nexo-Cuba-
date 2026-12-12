# Nexo Cuba Market

Tienda digital para conectar a compradores en el exterior con sus familias en Cuba.

## Incluye en esta primera entrega
- Portada comercial responsive para móviles y escritorio.
- Categorías: alimentos, electrodomésticos, hogar, ferretería y aseo.
- Catálogo demostrativo con precios base en USD.
- Selector de moneda: USD, MXN, UYU y BRL.
- Conversión automática usando tasas configurables.
- Carrito de demostración guardado localmente.
- Navegación inferior de cinco apartados: Inicio, Categorías, Carrito, Pedidos y Mi cuenta.
- Acceso de demostración al panel de tasas.

## Importante antes de vender
Esta entrega es un prototipo frontend. Las tasas y el carrito se guardan en el navegador local y no se sincronizan entre dispositivos. El PIN de demostración está en el código del navegador y **no constituye seguridad real**. No introducir datos reales de clientes ni procesar pagos todavía.

Para producción se debe añadir:
1. Backend y base de datos (por ejemplo Supabase).
2. Autenticación segura con rol de administrador.
3. Tasas con fuente, fecha, usuario que las modificó e historial.
4. Catálogo, inventario, pedidos y cuentas sincronizados.
5. Integración de pagos y logística solo después de validar proveedores, cobertura y políticas.
6. Dominio y despliegue HTTPS.

## Publicación
En GitHub, abre **Settings → Pages**, selecciona **Deploy from a branch**, rama **main**, carpeta **/(root)** y guarda. GitHub Pages publicará el sitio estático cuando termine el despliegue.
