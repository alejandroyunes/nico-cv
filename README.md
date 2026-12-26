# Hoja de vida · Nicolás López Mesa

Sitio estático hecho con **HTML y CSS**, sin dependencias ni JavaScript. Incluye una versión para pantalla (responsive) y una hoja imprimible en **una página A4**.

## Vista previa

![Vista previa de la hoja de vida](preview.png)

## Estructura

```text
nico-cv-html/
├── index.html                              # Contenido de la hoja de vida
├── styles.css                              # Diseño web, responsive e impresión
├── Hoja_de_Vida_Nicolas_Lopez_Mesa.pdf     # PDF listo para descargar
├── preview.png                             # Captura de la versión web
├── assets/
│   ├── favicon.svg
│   ├── foto-perfil.png
│   ├── foto-perfil.webp
│   └── fonts/                              # Montserrat y Open Sans (WOFF2)
└── README.md
```

## Ver la hoja de vida

Puedes abrir `index.html` directamente en el navegador. Para probarla como sitio, ejecuta desde esta carpeta:

```bash
python3 -m http.server 8080
```

Luego abre:

```text
http://localhost:8080
```

## Editar el contenido

- Los textos están en `index.html`.
- Los colores están como variables CSS al principio de `styles.css`; los tamaños, espaciados y la versión móvil están en el resto del archivo.
- Para cambiar la foto, reemplaza `assets/foto-perfil.png` y `assets/foto-perfil.webp` por una imagen cuadrada. La foto actual ya tiene el recorte circular y el aro dorado.
- Si cambias el nombre, el correo o el teléfono, actualiza también el PDF de descarga o vuelve a generarlo.

### Pendientes de confirmar

- **Documento:** la versión actual usa `C.C. 1.040.755.490`. Hay una discrepancia en el escaneo original que conviene confirmar antes de publicar.
- **Universidad y semestre:** no se incluyeron para no inventar información. Se pueden agregar en el primer registro de la sección **Educación**.

## Privacidad

La hoja incluye datos personales del original (documento, fecha de nacimiento, dirección y teléfonos de referencias). Si vas a publicar el sitio en internet, revisa qué datos quieres dejar visibles. El PDF de descarga contiene la misma información.

## Imprimir o generar PDF

Abre la página y usa `Ctrl+P` (`Cmd+P` en macOS):

- Tamaño de papel: **A4**
- Márgenes: **Ninguno**
- Escala: **100 %**
- Activar: **Gráficos de fondo**
- Desactivar: **Encabezados y pies de página**

La hoja está diseñada para salir en una sola página. Para generar el PDF por línea de comandos con Chrome:

```bash
google-chrome --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=Hoja_de_Vida_Nicolas_Lopez_Mesa.pdf \
  file:///ruta/absoluta/a/nico-cv-html/index.html
```

Si después de editar los textos generas un PDF nuevo, reemplaza el archivo que está en la raíz del proyecto para que el botón **Descargar PDF** muestre la versión actualizada.

## Fuentes y licencias

Se incluyen versiones subseteadas en WOFF2 de **Montserrat** (SIL Open Font License 1.1) y **Open Sans** (Apache License 2.0). Las licencias están en `assets/fonts/`.
# nico-cv
# nico-cv
