# CEDIBISA

Sitio web del Centro de Diabetes Bienestar y Salud. La página presenta los servicios del centro y sus canales de contacto. Está hecha con HTML, CSS y JavaScript.

## Ver el sitio en tu computadora

1. En GitHub, selecciona **Code → Download ZIP** y extrae el archivo. También puedes clonar el repositorio con `git clone https://github.com/Everardo-Cruz/Cedibisa.git`.
2. Abre una terminal en la carpeta que contiene `index.html`. Con Python 3 instalado, ejecuta el comando de tu sistema.

   **Windows**

   ```powershell
   py -3 -m http.server 8000 --bind 127.0.0.1
   ```

   **macOS o Linux**

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

3. Abre la [vista previa local](http://127.0.0.1:8000/) en tu navegador. Para cerrar el servidor, pulsa `Ctrl+C` en la terminal.

Las fuentes, los iconos y algunas animaciones se cargan desde servicios externos y requieren conexión a internet.

## Dónde hacer cambios

| Archivo o carpeta | Contenido |
| --- | --- |
| `index.html` | Secciones de la página, navegación y enlaces de contacto. |
| `styles.css` | Colores, tipografía y distribución en móvil y escritorio. |
| `scrip.js` | Interacciones del menú, el video y los carruseles. |
| `img/` | Logotipo, fotografías y videos del sitio. |

Al agregar un recurso de `img/` en el HTML, usa una ruta relativa como `img/historiaCedibisa.mp4`. Así el navegador encuentra el archivo tanto en el dominio del sitio como en una vista previa bajo `/Cedibisa/`.
