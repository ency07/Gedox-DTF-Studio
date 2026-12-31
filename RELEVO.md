# Ficha de relevo — Gedox DTF Studio

**Lee esto antes de tocar nada y actualízalo antes de terminar.**
Fecha de esta ficha: **31 de diciembre de 2026**. Si algo no está aquí ni en los archivos, di "no sé": no lo inventes.

## 1. Qué es
Prepara artes para estampar en DTF: quita el fondo, pone tramas, bordes y desgaste, muestra el diseño en la camiseta, revisa antes de imprimir y arma la hoja de film con sus costos. Lo usa su dueño (diseñador gráfico, no programa). Antes se llamaba "Espadan DTF Studio". Tiene dos formas con **la misma pantalla**:

- **Web:** https://gedox-dtf-studio.vercel.app (la dirección vieja `espadan-dtf-studio.vercel.app` sigue sirviendo). Manual: `/manual.html`.
- **Programa de PC (Windows 10/11):** una ventana que muestra esa pantalla y usa el Python del equipo.

## 2. Cómo funciona
La pantalla está en `web/`. El motor de imagen está en los `.py` de la raíz. La pantalla le habla al motor por `web_bridge.py` (única puerta de entrada).

- **En la web:** `web/worker.js` corre los `.py` dentro del navegador con Pyodide. No hay servidor y la imagen no sale del equipo.
- **En el PC:** `desktop_web.py` abre un servidor local (puerto 47831) y una ventana; ahí `worker.js` se cambia por `desktop_worker.js`.

| Archivo | De qué se encarga |
|---|---|
| `web/index.html`, `web/app.js`, `web/style.css` | La pantalla |
| `web/cut.js`, `web/editor.js` | Recorte: varita, mano alzada, pinceles |
| `web/board.js` | Acomodar la hoja de film a mano |
| `web/presets.js`, `project.js`, `history.js`, `textures.js` | Preajustes, guardado solo, deshacer, texturas propias (quedan en el equipo) |
| `web/shirt.js`, `zoom.js`, `names.js`, `sw.js` | Camiseta, zoom, nombres de archivo, uso sin internet |
| `halftone_core.py`, `halftone_library.py` | Procesado y tramas |
| `cut_clean.py`, `edges.py`, `wear.py`, `contour.py`, `recolor.py`, `color_adjust.py` | Orilla tras quitar fondo, bordes, desgaste, contorno, pocas tintas y duotono, color |
| `preflight.py`, `sheet.py`, `vector_prep.py`, `previews.py` | Revisión y tira de prueba, hoja y costos, salida para Vector Magic, miniaturas |
| `simple.py`, `presets.py`, `texts.py` | Telas, estilos de un clic, valores permitidos y **todos los textos en español** |

**Trampa al añadir un archivo:** un `.py` nuevo del motor va en `web/worker.js` (FILES), `web/sw.js` (SHELL) y `vercel.json` (buildCommand). Un `.js` nuevo de `web/` va en `web/sw.js` (SHELL).

**Interfaz vieja (Qt):** `main.py`, `halftone_ui.py`, `sheet_ui.py`, `style.py` y `build.ps1` (arma un `.exe` con esa interfaz). **No es lo que usa el dueño.** Varias pruebas todavía la usan: no borrarla sin preguntar.

## 3. Abrir, probar y publicar
**Abrir en PC:** doble clic en `Instalar Gedox.bat` (una vez, con internet) y luego en el icono "Gedox DTF Studio" o `Ejecutar Gedox.bat`.

**Probar** (Python 3.10–3.13; para la web, Node 22):
```
python -m unittest discover -s tests          # motor; usa QT_QPA_PLATFORM=offscreen sin pantalla
node --test tests/*.mjs                       # pantalla
pip install playwright pillow numpy
playwright install chromium
python tests/navegador.py                     # web en navegador, celular y sin internet
```
En el PC del dueño el Python instalado es `dtf_env\Scripts\python.exe`.

**Publicar:** Vercel (proyecto que aún se llama `espadan-dtf-studio`) publica solo desde GitHub `ency07/Gedox-DTF-Studio`. Subir a una rama crea una vista previa; lo que llega a `main` sale a la web pública. No usa claves de API. Plan de Vercel gratis (Hobby: uso no comercial).

## 4. Dónde quedó (31-12-2026)
- Último cambio de código: **26-12**, zoom con Alt + rueda (`c6a7e65`).
- `main`, la rama de trabajo `claude/ventana-pc`, la web publicada y la copia del PC (`E:\Espadan-DTF-Studio`) tenían ese mismo código (comprobado el 31-12).
- Pruebas corridas el 31-12: 304 de Python, 43 de JavaScript y la del navegador, todas bien.
- Hecho: las 5 fases del plan de producción (mejoras, PC igual que la web, acabados, hoja de film y trabajo diario, manual + celular + sin internet + pruebas automáticas). Detalle en `CHANGELOG.md`.

## 5. Qué falta, en orden
1. Imprimir la **tira de prueba** ("Descargar tira de prueba") en una maquila DTF. Falta que el dueño la mande; quedó pendiente si quiere ayuda para buscar maquila.
2. Con fotos de ese impreso, ajustar los valores de fábrica (punto mínimo, trama, orilla, color).
3. Antes de vender con él: decidir el plan de Vercel.
4. Opcional: logo propio para el icono.

## 6. Reglas del dueño y lo que no se toca
- Hablarle en español, directo y sin tecnicismos; dar los pasos y los enlaces, y el porqué de cada mejora.
- Cambios en una rama, verificar en la vista previa. **No tocar `main` sin un sí suyo, cada vez.**
- No quitar ni dañar lo que ya funciona sin preguntar.
- La pantalla debe ser fácil de entender, con ayudas; PC y web iguales.
- Los preajustes vienen con el programa (salen de lo más usado) y el usuario puede modificarlos.
- Commits en español. El crédito del autor original (Iman Shirani, MIT) se queda en `LICENSE`.
- Pruebas e investigación limitadas. No mezclar con otros proyectos suyos.

## 7. Probado, cambiado o descartado
- Nombre "Espadan": cambiado a Gedox DTF Studio; el repositorio ya no es un fork.
- El `.exe` antiguo ya no se entrega: se instala con el `.bat`.
- `PLAN_MEJORAS.md` y `comparativa.md` son del **plan inicial, ya viejo**: no seguirlos.
- Subir la resolución (upscaling) dentro de la herramienta: se habló y no está.
- VectorPOD (otro proyecto) no le sirvió: aquí solo se prepara la imagen para Vector Magic.
- Sincronizar preajustes o texturas entre equipos (p. ej. con Supabase): no está; se usa Exportar/Importar en preajustes.

## 8. Sin confirmar
- No consta ninguna impresión en DTF real (solo una hoja en impresora de casa, que se veía bien).
- El dueño no ha confirmado que probó el zoom con Alt + rueda.
- Si las pruebas automáticas de GitHub (`.github/workflows/`) están pasando: no se pudo leer el resultado el 31-12.
- Si las texturas de ejemplo lo convencieron: no sé.
