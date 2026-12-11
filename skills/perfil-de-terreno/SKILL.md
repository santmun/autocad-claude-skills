---
name: perfil-de-terreno
description: Dibuja en DXF (AutoCAD) un perfil longitudinal de terreno con rasante de proyecto, pendientes, zonas de corte y terraplén y la tabla de cadenamientos y elevaciones. Úsala para caminos, calles, drenajes, canales o tareas de vías terrestres.
---

# Perfil de terreno con rasante (ingeniería civil)

## Requisitos
`pip install ezdxf matplotlib shapely` (o corre `/autocad-skills:instalar`). Usa el comando de Python que funcione
en la computadora del usuario: `py` o `python` en Windows, `python3` en Mac/Linux.

Los archivos de esta skill están en `${CLAUDE_SKILL_DIR}`: el script en `${CLAUDE_SKILL_DIR}/scripts/generar.py`
y el ejemplo en `${CLAUDE_SKILL_DIR}/ejemplos/camino_rural.json`. Guarda el JSON y el DXF en una carpeta del
usuario (por ejemplo Documentos), no dentro de la skill.

Si el usuario tiene AutoCAD abierto en Windows y están disponibles las herramientas `mcp__acad__*` (plugin
acad-mcp), al terminar abre el DXF en AutoCAD con `open_drawing` o `import_file`, haz `zoom_view` a extensión y
muéstrale una captura con `get_view_image`. Si no están, solo entrega el archivo.

## Pasos
1. Pide los datos del terreno: cadenamiento (m) y elevación de cada estación (de nivelación, estación total o un
   Excel). Pide la rasante como puntos de inflexión vertical (PIV): cadenamiento y elevación. Si el usuario no
   tiene rasante, propón una con pendientes razonables (caminos: 0.5 % a 8 %) y dile cuál propusiste.
2. Escribe un JSON como `${CLAUDE_SKILL_DIR}/ejemplos/camino_rural.json` (exageración vertical, escala horizontal, intervalo de la tabla).
3. Ejecuta: `python "${CLAUDE_SKILL_DIR}/scripts/generar.py" datos.json perfil.dxf --png vista.png`
4. Revisa la vista previa. Reporta el área de corte y de terraplén que imprime el script (en el perfil, m²).
5. Entrega el DXF (File > Open en AutoCAD, luego `ZOOM` `E`).

## Qué dibuja
Retícula de elevaciones, terreno natural (naranja), rasante (rojo) con pendiente de cada tramo, achurado de
corte (rojo) y terraplén (verde), y tabla: cadenamiento 0+000.00, elevación de terreno, de rasante, espesor de corte y de terraplén.

## Nivel profesional
- Curvas verticales parabólicas: en `rasante` cada PIV interior puede llevar un tercer valor, la longitud de curva
  L en metros: `[cadenamiento, elevación, L]`. Se rotulan PCV, PIV, PTV y K = L / |p2 − p1|.
- Subrasante: `espesor_pavimento` (m) dibuja la línea de subrasante bajo la rasante.
- Volúmenes de terracerías por áreas medias usando la sección tipo:
  `seccion: {ancho_corona, talud_corte, talud_terraplen}` (taludes como horizontal:vertical, p. ej. 1.5 = 1.5:1).
  La tabla agrega ÁREA CORTE y ÁREA TERRAPLÉN, y el resumen da los m³ totales.
- `membrete` (clave PL-01), marco y notas como en las demás skills.
