Todo en orden — Plantilla web ligera

Resumen
-------
Este repositorio contiene una plantilla HTML estática `todo_en_orden.html` basada en la estructura y componentes analiz
ados de limpiezaxhoras.com, adaptada para tu empresa "Todo en orden".

Archivos
-------
- `todo_en_orden.html` — página principal (editar contenidos e imágenes en la misma carpeta)

Qué cambiar (lista de prioridades)
---------------------------------
1. Logo
   - Archivo: reemplaza `logo.png` en la misma carpeta por tu logo (mismo nombre) o edita la etiqueta <img> en el header.

2. Imagen principal (hero)
   - Archivo: reemplaza `hero.jpg` o cambia el atributo src en la sección hero.

3. Textos principales
   - Header: el nombre "Todo en orden" y el subtítulo.
   - Hero: descripción corta y párrafo informativo.
   - Secciones: servicios, cómo funciona, precios y contacto. Actualiza teléfono y email.

4. Enlaces de reserva / contacto
   - Cambia `href="#reservar"` por la URL de tu sistema de reservas o formulario.
   - Añade enlace directo a WhatsApp: `https://wa.me/<tu-numero>` si lo deseas.

5. Publicación
   - Opción rápida: comprime la carpeta con `todo_en_orden.html` y las imágenes en ZIP y envíala por WhatsApp.
   - Opción profesional: subir a Netlify o GitHub Pages para obtener una URL pública.
     - Netlify: arrastra la carpeta o el HTML a https://app.netlify.com/drop y publicar.
     - GitHub Pages: crea un repo y sube el archivo; activa Pages en la rama `main`.

6. Opcionales
   - Integrar Google Analytics o GTM (añadir scripts en <head> según tus credenciales).
   - Añadir formulario real con backend o servicio como Google Forms / Typeform.

Cómo probar localmente
---------------------
Abre `todo_en_orden.html` en tu navegador (doble clic) para una prueba básica. Para servirlo con un servidor local (recomendado):

PowerShell (Windows):

```powershell
# desde la carpeta que contiene el HTML
python -m http.server 8000
# luego abre http://localhost:8000/todo_en_orden.html
```

Siguientes pasos que puedo hacer por ti
-------------------------------------
- Personalizar los textos con la información real de la empresa si me la proporcionas.
- Integrar formularios o un sistema de reservas básico.
- Publicar la página en Netlify o GitHub Pages y devolverte la URL pública.

Si quieres, pasa los textos (dirección, teléfono, tarifas y descripción) y yo los edito directamente en `todo_en_orden.html`.
