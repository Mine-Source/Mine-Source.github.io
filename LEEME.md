# Portafolio Mine Source

El portafolio ya está configurado en la raíz de este repositorio y se publica con GitHub Pages.

- Sitio: https://mine-source.github.io/
- Catálogo: incluye los 10 repositorios públicos de Mine Source.
- Releases: el sitio consulta automáticamente la última release pública de cada plugin y muestra su JAR cuando existe.
- Actualización del catálogo: cada 30 minutos y también al ejecutar manualmente el workflow **Publicar portafolio** en la pestaña Actions.

## Publicar una versión de un plugin

Los diez repositorios tienen un workflow `.github/workflows/release.yml`.

Para los proyectos Maven, publica una etiqueta de versión con el formato `vX.Y.Z` (por ejemplo, `v1.0.0`). GitHub compilará el proyecto y adjuntará el JAR a una Release.

**Source-AnticheatVolt usa Gradle** y conserva su workflow específico; no copies sobre él el workflow Maven.

Después de publicar la Release, el portafolio la mostrará automáticamente en un máximo aproximado de 30 minutos. No necesitas crear un token personal para el funcionamiento normal.

## Importante

- Las releases deben ser públicas para que el sitio pueda consultarlas.
- No publiques JAR de plugins de pago en repositorios públicos.
- Antes de publicar una versión, revisa que el workflow de compilación del plugin esté en verde.
- El contenido original del paquete de referencia se conserva en las carpetas `1-repo-portafolio` y `2-repo-de-cada-plugin`; el sitio que se publica es el `index.html` de la raíz.
