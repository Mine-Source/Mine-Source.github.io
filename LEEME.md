# Portafolio de plugins · Qué subir y dónde

Este paquete tiene dos carpetas. Cada una va a un repositorio distinto de GitHub.

```
1-repo-portafolio/            → va al repo  TU-USUARIO.github.io
   index.html
   .nojekyll
   .github/workflows/pages.yml

2-repo-de-cada-plugin/        → va a CADA repo de plugin (SourceWarp, EconomyCore, ...)
   .github/workflows/release.yml
```

## Antes de subir: edita index.html
Ábrelo con el Bloc de notas o VS Code y busca `tu-usuario` (Ctrl + H) para reemplazarlo por tu usuario real de GitHub.
Después, al inicio del `<script>`, completa los bloques `SITE` y `PLUGINS`
(tu nombre, bio, plugins, enlaces de tiendas, perfiles). Lo que no uses, déjalo como `""`.

## Paso 1 · Repo del portafolio
1. GitHub → New repository → nombre EXACTO: `tu-usuario.github.io` → Public → Create.
2. Sube el contenido de la carpeta `1-repo-portafolio` (index.html, .nojekyll y la carpeta .github).
   Si al arrastrar no te aparece la carpeta oculta `.github`, créala a mano:
   Add file → Create new file → escribe `.github/workflows/pages.yml` → pega el contenido de pages.yml → Commit.
3. Settings → Pages → Source: **GitHub Actions**.
4. Pestaña Actions: espera el check verde de "Publicar portafolio". Luego abre https://tu-usuario.github.io

## Paso 2 · Cada repo de plugin
1. Crea `.github/workflows/release.yml` con el contenido de `2-repo-de-cada-plugin/.github/workflows/release.yml`
   (Add file → Create new file → escribe la ruta completa → pega → Commit).
2. El plugin debe compilar con Maven y Java 21 (pom.xml en la raíz). Si usas Gradle, hay que adaptar el archivo.
3. Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save.

## Paso 3 · Publicar una versión
```
git tag v1.0.0
git push origin v1.0.0
```
La etiqueta debe empezar por "v". GitHub compila, crea la release con el .jar y el portafolio la muestra
(como máximo 30 minutos después; al instante si configuras el paso opcional).

## Opcional · Actualización instantánea
1. GitHub → tu foto → Settings → Developer settings → Fine-grained tokens → Generate new token.
2. Repository access: solo `tu-usuario.github.io`. Permissions → Contents: Read and write. Copia el token.
3. En CADA repo de plugin: Settings → Secrets and variables → Actions → New repository secret
   → Name: `PORTFOLIO_TOKEN` → pega el token.
4. El token caduca (máximo 1 año): ponte un recordatorio para renovarlo.

## Importante
- Plugins de pago: no dejes su .jar en una release de un repo público; cualquiera podría descargarlo gratis.
- Solo se ven repos públicos y releases publicadas (no borradores ni pre-releases).
- Probar index.html con doble clic funciona, pero las versiones solo aparecen ya publicado en GitHub Pages.
