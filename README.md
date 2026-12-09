# Mine Source — Official Website

Sitio oficial del ecosistema de plugins **Mine Source**.

🌐 **Web:** https://mine-source.github.io/

## Proyectos incluidos

El catálogo se mantiene en `index.html` y enlaza directamente a los repositorios oficiales:

- [SourceCore](https://github.com/Mine-Source/Source-Core) — utilidades modulares, protección básica y rendimiento.
- [SourceChat](https://github.com/Mine-Source/Source-Chat) — chat, canales, comunicación y moderación.
- [SourceEconomy](https://github.com/Mine-Source/Source-Economy) — economía multimoneda y mercados.
- [SourceWarp](https://github.com/Mine-Source/Source-Warp) — warps, homes, TPA, RTP, spawn y portales.
- [SourceAdmin](https://github.com/Mine-Source/Source-Admin) — administración, staff, sanciones y auditoría.
- [SourceCosmetics](https://github.com/Mine-Source/Source-Cosmetics) — tienda de cosméticos e integración con plugins de chat.
- [SourceGames](https://github.com/Mine-Source/Source-Games) — minijuegos y eventos.
- [SourceFishing](https://github.com/Mine-Source/Source-Fishing) — simulador de pesca y progresión.
- [SourceTreasure](https://github.com/Mine-Source/Source-Treasure) — eventos y búsquedas del tesoro (el proyecto conserva actualmente el nombre interno TreasureQuest).
- [Source AnticheatVolt](https://github.com/Mine-Source/Source-AnticheatVolt) — proyecto de modernización anticheat para Paper y Velocity.

## Mantenimiento del catálogo

Los datos del catálogo están en el arreglo `PLUGINS` dentro de `index.html`. Cada ficha contiene:

- Identidad, categoría, descripción y características.
- Estado de desarrollo mostrado en la tarjeta.
- Compatibilidad y tecnologías.
- Repositorio y página de Releases de GitHub.
- Comandos de referencia y enlaces externos opcionales.

Los enlaces a plataformas externas se dejan vacíos hasta que exista una página oficial real. No se deben agregar enlaces de descarga o compatibilidad que no estén confirmados.

El sitio consulta las Releases de GitHub para mostrar información de versiones cuando hay una publicación disponible. El estado editorial del catálogo no sustituye las pruebas de aceptación de cada plugin.

## Desarrollo

Es un sitio estático: HTML, CSS y JavaScript, sin proceso de compilación ni dependencias de Node.

1. Edita `index.html`.
2. Comprueba que cada repositorio, descripción y enlace sea correcto.
3. Abre el archivo localmente para revisar diseño y comportamiento.
4. Publica los cambios en la rama `main`; GitHub Pages sirve el contenido del repositorio.

## Identidad y compatibilidad

Mine Source es un proyecto independiente de la comunidad Minecraft. Minecraft es una marca de Mojang Studios/Microsoft; este sitio y sus plugins no están afiliados ni respaldados por Mojang o Microsoft.
