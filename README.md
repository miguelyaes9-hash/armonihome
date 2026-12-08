# Armony Home — sitio web

Sitio web estático preparado para publicarse con **GitHub Pages**.

## Archivos
- `index.html`: página principal completa (HTML, CSS y JavaScript).

## Publicar en GitHub Pages
1. Inicia sesión en GitHub y crea un repositorio nuevo, por ejemplo `armony-home`.
2. Selecciona **Public** y crea el repositorio.
3. Sube `index.html` a la raíz del repositorio (no dentro de otra carpeta).
4. Entra en **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
7. Espera a que GitHub Pages publique el sitio. La dirección será parecida a:
   `https://TU-USUARIO.github.io/armony-home/`

## Configuración antes de publicar
- Busca `WHATSAPP_NUMBER` en `index.html` y coloca el número de WhatsApp de Armony Home con código de país, solo dígitos (por ejemplo, `591XXXXXXXXX`).
- Revisa nombres, precios, categorías y textos de demostración.
- Las fotografías actuales son ilustrativas y se cargan desde servicios externos; reemplázalas por fotografías propias verificadas cuando estén listas.

## Importante
Esta es una versión estática de presentación. El carrito y el envío de consultas a WhatsApp funcionan en el navegador, pero no existe todavía una base de datos, inventario en tiempo real, confirmación transaccional de pedidos, pagos en línea ni panel administrativo. GitHub Pages aloja sitios estáticos; para esas funciones se necesitará conectar posteriormente un backend.
