# Práctica 07: Línea del tiempo del 2° NEXT UTXJ

**Actividad:** elaboración de una línea del tiempo y portafolio de evidencias del 2° Congreso Internacional NEXT UTXJ 2026.  
**Periodo del evento:** 23 al 27 de noviembre de 2026.  
**Entregable:** sitio web interactivo con recorrido cronológico, reflexiones, ponentes y galería de evidencias.

## Enlaces del proyecto

- [Abrir la línea del tiempo](https://brisgregorio.github.io/Practicas_Integradora_230362/LineadelTiempo/index.html)
- [Abrir el sitio local](index.html)
- [Consultar la estructura HTML](index.html)
- [Consultar los estilos](css/styles.css)
- [Consultar los datos y la interacción](js/script.js)

> El enlace público requiere que GitHub Pages esté habilitado para publicar la rama `main` desde la raíz del repositorio.

## Objetivo

Organizar cronológicamente las actividades del 2° NEXT UTXJ y presentar una experiencia visual que permita consultar conferencias, talleres, ponentes y evidencias del evento.

## Contenido

El sitio incluye una presentación del congreso, una ficha de perfil académico y una línea del tiempo distribuida en los cinco días del evento:

- **23 de noviembre:** conferencias magistrales virtuales.
- **24 de noviembre:** conferencia magistral presencial.
- **25 de noviembre:** conferencias magistrales en el Centro Cultural Xicotepec.
- **26 de noviembre:** taller de construcción de modelos de Machine Learning con Scikit-Learn.
- **27 de noviembre:** conferencias magistrales presenciales.

Cada actividad puede abrir una ventana con información de la sesión, el ponente, la ubicación, su descripción y una reflexión personal editable.

## Galería de evidencias

La galería organiza fotografías y capturas en categorías:

- Conferencias virtuales.
- Fotografías del evento.
- Talleres.
- Ponentes.

Los elementos permiten abrirlas en una vista ampliada y navegar entre imágenes. Las fotografías y los materiales se encuentran en `assets/img/` y `image/`.

## Tecnologías utilizadas

- HTML5 para la estructura semántica.
- CSS3 para el diseño, la adaptación a dispositivos y la impresión.
- JavaScript nativo para generar la línea del tiempo, las tarjetas, los filtros y las ventanas de detalle.
- Recursos gráficos locales para ponentes, portada, identidad y evidencias.

## Ejecución local

1. Abre la carpeta `LineadelTiempo/` en Visual Studio Code.
2. Ejecuta `index.html` con Live Server.
3. También puede abrirse directamente desde un navegador moderno.

Desde esta carpeta se puede iniciar un servidor local con:

```bash
python -m http.server 8000
```

Después visita `http://localhost:8000`.

## Publicación en GitHub Pages

1. Entra al repositorio de GitHub.
2. Abre **Settings → Pages**.
3. Selecciona la rama `main` y la carpeta raíz `/` como fuente de publicación.
4. Guarda los cambios y espera a que termine el despliegue.
5. Accede al enlace público indicado al inicio de este README.

---

**Repositorio:** [Practicas_Integradora_230362](https://github.com/Brisgregorio/Practicas_Integradora_230362)

**Estudiante:** Brisa Nallely García Gregorio  
**Matrícula:** 230362  
**Grupo:** 10.º A — Ingeniería en Desarrollo y Gestión de Software
