# NXR SIGNAL

**Social Intelligence & Content Management** — MVP estático para organizar marcas, contenido editorial y métricas registradas manualmente.

## Funcionalidades
- Dashboard con alcance, interacciones, engagement y publicaciones.
- Calendario editorial mensual.
- Gestión de contenido: ideas, borradores, programadas y publicadas.
- Filtros por marca, plataforma y periodo.
- Crear, editar y eliminar publicaciones.
- Crear, editar y eliminar marcas (no permite borrar marcas con publicaciones asociadas).
- Exportación CSV.
- Almacenamiento local en el navegador (`localStorage`).
- Interfaz responsive.

## Datos de demostración
La primera carga incluye seis publicaciones de ejemplo, marcadas como **Demo** y acompañadas de un aviso visible. No representan estadísticas de cuentas reales. Al editar una publicación de ejemplo, pasa a ser un registro propio. Los registros nuevos se guardan como datos propios.

## Publicar con GitHub Pages
1. Sube `index.html`, `favicon.svg`, `README.md` y `.gitignore` a la raíz del repositorio `nxr-signal`.
2. Abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`, y guarda.
5. Espera a que termine el despliegue y abre la URL que muestra GitHub Pages.

## Uso
- Selecciona una marca en el menú lateral para filtrar el contenido.
- Usa **Crear publicación** para capturar título, red, fecha, hora, estado y métricas.
- En Calendario, selecciona una fecha para crear una publicación.
- En Contenido, edita o elimina publicaciones.
- En Marcas, administra los proyectos y clientes.
- En Dashboard, exporta los registros filtrados a CSV.

## Limitaciones
Esta versión no conecta las APIs de Instagram, Facebook, TikTok, YouTube o LinkedIn; no publica automáticamente ni sincroniza datos entre dispositivos. Los datos se guardan únicamente en el navegador donde se utiliza la aplicación. No existe autenticación ni multiusuario.

## Próximas mejoras
1. Reportes y comparativas.
2. Analítica histórica y recomendaciones basadas en datos suficientes.
3. Backend, base de datos y autenticación.
4. Integraciones mediante APIs oficiales y permisos correspondientes.
5. Automatización de publicaciones donde las plataformas lo permitan.

## Stack
HTML, CSS y JavaScript sin dependencias externas. Hosting estático mediante GitHub Pages.

---
NXR SIGNAL · Social Intelligence & Content Management