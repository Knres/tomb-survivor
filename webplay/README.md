# Tomb Survivor - itch.io Web Play

Este directorio contiene los archivos necesarios para publicar Tomb Survivor como juego jugable desde el navegador en itch.io.

## Preparar la carpeta

1. Compila el proyecto y genera el archivo ROM `survive.gb`.
2. Dejar la ROM `survive.gb` dentro de esta carpeta.
3. Comprobar que el ZIP final que se publicara incluye:

```text
webplay/
├── index.html
├── survive.gb
├── favicon.png
└── THIRD-PARTY-NOTICES.txt
```

## Web emulator

La página carga el ROM desde `survive.gb` mediante EmulatorJS.

- En itch.io el emulador carga automáticamente la ROM `survive.gb`.

- Al abrir el HTML localmente desde `file://`, aparecerá un selector para elegir manualmente la ROM `survive.gb`.