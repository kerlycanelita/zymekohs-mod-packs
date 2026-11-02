# Experimental Zymekoh ModPack 26.1.2

Pack experimental de mods para Minecraft Java 26.1.2 con Fabric.

## Descarga

[Descargar Experimental Zymekoh ModPack 26.1.2](https://github.com/kerlycanelita/zymekohs-mod-packs/releases/download/experimental-26.1.2/Experimental-Zymekoh-ModPack-26.1.2.zip)

El paquete contiene **49 JAR activos** tomados de la carpeta `mods` del perfil. Se excluyeron todos los archivos `*.disabled` y el contenido completo de la subcarpeta `disbleds`.

No se incluyeron configuraciones, cuentas, mundos, logs, resource packs ni otros datos del perfil.

## Requisitos

- Minecraft Java 26.1.2
- Fabric Loader 0.19.3
- Java compatible con esa versión de Minecraft

## Instalación

1. Instala o selecciona un perfil de Minecraft 26.1.2 con Fabric Loader.
2. Descarga y abre el ZIP.
3. Copia sus 49 archivos `.jar` dentro de la carpeta `mods` del perfil.
4. No mezcles el pack con versiones deshabilitadas o duplicadas de los mismos mods.

Consulta [MODS.md](MODS.md) para ver el inventario completo y las versiones incluidas.

## Mods todavía no aprobados por Modrinth

Estos mods se incluyen desde sus repositorios oficiales, pero al publicar este pack todavía no habían sido aprobados por Modrinth:

- [Herzium](https://github.com/kerlycanelita/Herzium) — 1.8.4
- [KoHs Death Effects](https://github.com/kerlycanelita/KoHs-Death-Effects) — 1.0.0+mc26.1.2
- [KoHs Inventory Tweaks](https://github.com/kerlycanelita/KoHs-Inventory-Tweaks) — 1.0.0+mc26.1.2

## Compatibilidad y reportes

El arranque de verificación del 9 de agosto de 2026 cargó correctamente Minecraft 26.1.2, Fabric Loader 0.19.3 y los 49 JAR incluidos. Los tres mods indicados arriba se inicializaron correctamente y no se produjo ningún crash ni incompatibilidad de resolución del cargador.

Se observaron avisos opcionales de clases ausentes y tres errores no fatales del pipeline `minecraft:pipeline/gui_text`. El arranque continuó hasta cargar audio y texturas y luego terminó limpiamente. En esa prueba estaba activo el resource pack externo `Crystal Vanilla Tweaks 26.1.zip`, que **no está incluido** en este paquete. Si aparecen problemas con el texto, prueba primero sin resource packs.

Si encuentras otra incompatibilidad, abre un reporte en [Issues de este modpack](https://github.com/kerlycanelita/zymekohs-mod-packs/issues) e incluye `latest.log`, la lista de mods añadidos y los pasos para reproducirla. Para fallos aislados de uno de los mods experimentales, también puedes usar:

- [Issues de Herzium](https://github.com/kerlycanelita/Herzium/issues)
- [Issues de KoHs Death Effects](https://github.com/kerlycanelita/KoHs-Death-Effects/issues)
- [Issues de KoHs Inventory Tweaks](https://github.com/kerlycanelita/KoHs-Inventory-Tweaks/issues)

## Integridad del archivo

- Archivo: `Experimental-Zymekoh-ModPack-26.1.2.zip`
- SHA-256: `F254A63AD3011304D39EF5600EAC96F9890189C6B99F535096D7D2FB0D4A7CA3`
