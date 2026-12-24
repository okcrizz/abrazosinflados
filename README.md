# Globos a medida

Sitio web (prototipo) de un emprendimiento de decoraciones con globos sin helio en Santiago, con foco en la zona poniente.

Es una sola página HTML, sin dependencias ni proceso de compilación. Se abre directo en el navegador.

## Qué incluye

- Portada, precios de referencia, colección y carrusel de productos.
- Configurador paso a paso para decoraciones (ocasión, adorno, tamaño, colores, relleno, fecha y comuna).
- Estudio del globo bobo en caja, con carrusel de 89 peluches y 155 globos temáticos.
- Taller libre para armar cajas y canastillos con globos, peluches y dulces.
- Catálogo de peluches, cajas y canastillos en existencia, con fotos de referencia.
- Carro de compras de ejemplo (sin pago real).

## Estructura

```
index.html            La página completa (HTML, CSS y JavaScript)
img/catalogo/          Fotos de referencia del catálogo (420 px, JPG)
img/catalogo/peluches/ Peluches del globo bobo, pNNN.webp (89)
img/catalogo/globos/   Globos temáticos del globo bobo, tNNN.webp (155)
.nojekyll             Hace que GitHub Pages sirva los archivos tal cual
```

## Verlo en tu computador

Abre `index.html` con doble clic. No necesita servidor.

## Publicarlo con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `globos-a-medida`).
2. Sube todos los archivos de esta carpeta a la rama `main`, respetando la carpeta `img/`.
3. En el repositorio entra a **Settings → Pages**.
4. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
5. En uno o dos minutos el sitio queda en `https://TU-USUARIO.github.io/globos-a-medida/`.

Desde la terminal, dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Primera versión del sitio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/globos-a-medida.git
git push -u origin main
```

## Cómo editar

Los datos están al inicio del bloque `<script>` de `index.html`:

| Qué cambiar | Dónde buscar |
|---|---|
| Colores de globos en bodega | `ALLCOLORS` (los con `inv=1` son los que hay en inventario) |
| Productos y precios del configurador | `ITEMS`, `FILLS`, `EXTRAS` |
| Despacho por comuna | `COMUNAS`, `ZON` |
| Cajas y canastillos | `BASES` (`cost` = costo de compra, `p` = precio de venta) |
| Peluches | `PELU` |
| Fotos del catálogo | `PHOTO` (nombre del archivo en `img/catalogo/`, sin `.jpg`) |
| Globo bobo | `BBSZ`, `BBTEX`, `bbPrice` |

Para cambiar una foto, reemplaza el archivo en `img/catalogo/` con el mismo nombre.

## Antes de publicarlo de verdad

- Los precios son de ejemplo. Falta una hoja de costos real (insumos, horas, mermas).
- El pago, el carro y el formulario de contacto son de demostración: no cobran ni guardan datos.
- Las fotos del catálogo son de referencia, tomadas en tienda. Reemplázalas por fotos de tus propios armados.
- Faltan el nombre definitivo, el WhatsApp y las redes del negocio.
- Las tipografías se cargan desde Google Fonts.
