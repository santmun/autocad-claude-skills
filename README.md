<p align="center">
  <img src="assets/banner.png" alt="5 skills de Claude para AutoCAD" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-5-FFD60A?style=flat-square&labelColor=0B0B0C" alt="5 skills">
  <img src="https://img.shields.io/badge/Claude_Code-compatible-0B0B0C?style=flat-square&logo=claude&logoColor=D97757" alt="Claude Code">
  <img src="https://img.shields.io/badge/Claude_app_y_web-zips-0B0B0C?style=flat-square" alt="Claude app y web">
  <img src="https://img.shields.io/badge/AutoCAD-.dxf-0B0B0C?style=flat-square" alt="AutoCAD .dxf">
  <img src="https://img.shields.io/badge/Windows_·_Mac_·_Linux-0B0B0C?style=flat-square" alt="Windows, Mac y Linux">
  <img src="https://img.shields.io/badge/licencia-MIT-FFD60A?style=flat-square&labelColor=0B0B0C" alt="Licencia MIT">
</p>

<h3 align="center">Describe el plano. Claude hace los cálculos y te entrega un <code>.dxf</code> listo para AutoCAD.</h3>

<p align="center">
  De una descripción, una foto de la libreta, un Excel o la lista que te manda un cliente,<br>
  a un plano con capas, cotas, tablas y membrete.
</p>

---

## Las 5 skills

| Vista | Skill |
|:---:|---|
| <a href="skills/planta-arquitectonica"><img src="assets/skills/planta-arquitectonica.png" width="340" alt="Planta arquitectónica"></a> | <sub>01 · ARQUITECTURA</sub><br>**[Planta arquitectónica](skills/planta-arquitectonica)**<br>Planta amueblada con ejes, cotas, cuadro de áreas, cancelería (puertas y ventanas) y membrete<br><sub><code>planta-arquitectonica</code></sub> |
| <a href="skills/cuadro-de-construccion"><img src="assets/skills/cuadro-de-construccion.png" width="340" alt="Cuadro de construcción"></a> | <sub>02 · TOPOGRAFÍA</sub><br>**[Cuadro de construcción](skills/cuadro-de-construccion)**<br>Polígono del terreno con rumbos, distancias, colindancias, superficie y cuadro de construcción<br><sub><code>cuadro-de-construccion</code></sub> |
| <a href="skills/perfil-de-terreno"><img src="assets/skills/perfil-de-terreno.png" width="340" alt="Perfil de terreno"></a> | <sub>03 · INGENIERÍA CIVIL</sub><br>**[Perfil de terreno](skills/perfil-de-terreno)**<br>Perfil del camino con rasante, curvas verticales, corte, terraplén y volúmenes en m³<br><sub><code>perfil-de-terreno</code></sub> |
| <a href="skills/brida-mecanica"><img src="assets/skills/brida-mecanica.png" width="340" alt="Brida mecánica"></a> | <sub>04 · INGENIERÍA MECÁNICA</sub><br>**[Brida mecánica](skills/brida-mecanica)**<br>Plano de taller de una brida ASME: vista frontal, corte A-A, tolerancias y peso<br><sub><code>brida-mecanica</code></sub> |
| <a href="skills/diagrama-unifilar"><img src="assets/skills/diagrama-unifilar.png" width="340" alt="Diagrama unifilar"></a> | <sub>05 · INGENIERÍA ELÉCTRICA</sub><br>**[Diagrama unifilar](skills/diagrama-unifilar)**<br>Cuadro de cargas, pastillas, calibres, tierra física, balanceo de fases y unifilar<br><sub><code>diagrama-unifilar</code></sub> |

<sub>Las imágenes son los ejemplos incluidos en cada skill (<code>ejemplos/</code>), generados por su propio script.</sub>

## Instalación como plugin de Claude Code (recomendado)

Este repositorio es un plugin de Claude Code y su propio marketplace. En Claude Code escribe:

```text
/plugin marketplace add santmun/autocad-claude-skills
/plugin install autocad-skills@autocad-claude-skills
```

Después corre `/autocad-skills:instalar`: instala las dependencias de Python (`ezdxf`, `matplotlib`, `shapely`) y prueba
una skill con su ejemplo. Las skills quedan disponibles como `/autocad-skills:planta-arquitectonica`,
`/autocad-skills:cuadro-de-construccion`, etc., y Claude también las usa solo cuando le pides un plano.

Para actualizar: `/plugin marketplace update autocad-claude-skills`. Para quitarlo: `/plugin uninstall autocad-skills@autocad-claude-skills`.

Si además tienes el plugin [acad-mcp](https://github.com/thurdevv/acad-mcp) y AutoCAD abierto en Windows, las skills abren
el `.dxf` directamente en tu AutoCAD y te muestran una captura.

## Otras formas de instalarlas

**Claude Code sin plugin (copiando las skills).** Copia este mensaje y Claude hace todo (clona el repo, copia las skills a `~/.claude/skills/`, instala las dependencias de Python y prueba un ejemplo):

```text
Instala las skills de AutoCAD de este repositorio: https://github.com/santmun/autocad-claude-skills
Sigue las instrucciones de INSTALAR.md.
```

**Claude en la app o en la web.**
1. Descarga el zip de la skill que quieras desde [`zips/`](zips).
2. En Claude ve a **Configuración › Capacidades** y activa la ejecución de código.
3. En **Skills**, sube el zip. Repite con cada skill.

## Requisitos

- **Una suscripción de Claude**, para usar Claude Code o las skills en la app.
- **AutoCAD** (Windows o Mac) para abrir el `.dxf`.
- **Python 3** con `ezdxf`, `matplotlib` y `shapely`, solo si las corres en tu computadora. Claude Code los instala; en Windows te dice cómo instalar Python si no lo tienes.

## Ejemplos de lo que puedes pedir

Pídele el plano como se lo pedirías a un compañero:

| Skill | Prompt |
|---|---|
| planta-arquitectonica | *"Mi profe me dejó esta casa de 3 recámaras en un terreno de 10 × 20 m, hazme la planta."* |
| cuadro-de-construccion | *"Te paso la foto de la libreta, hazme el cuadro de construcción."* |
| perfil-de-terreno | *"Con este Excel de nivelación propón una rasante y calcula corte y terraplén."* |
| brida-mecanica | *"Plano de taller de una brida slip-on de 4 pulgadas clase 150."* |
| diagrama-unifilar | *"Mi cliente me mandó esta lista de aparatos, hazme el cuadro de cargas y el unifilar."* |

Claude te entrega el `.dxf`. En AutoCAD: **Archivo › Abrir**, eliges el archivo y escribes `ZOOM` y luego `E` para ver todo el dibujo.

Para cambiar algo, solo díselo: *"haz la recámara 50 cm más ancha"*, *"ahora de 6 pulgadas"*, *"agrega otro minisplit"*.

<details>
<summary><b>Así se ven en AutoCAD</b> (fondo oscuro del espacio modelo)</summary>
<br>
<img src="muestrario.png" alt="Muestrario de las 5 skills en AutoCAD">
</details>

## Qué trae el plugin

```text
.claude-plugin/
├── plugin.json         manifiesto del plugin (autocad-skills)
└── marketplace.json    el repo como marketplace de un solo plugin
commands/instalar.md    /autocad-skills:instalar: dependencias de Python y prueba
skills/<skill>/
├── SKILL.md            instrucciones para Claude
├── scripts/generar.py  genera el .dxf (y una vista previa .png con --png)
└── ejemplos/*.json     un proyecto de ejemplo listo para correr
```

## Importante

> **No reemplaza el criterio de un profesional.** Los planos y los cálculos son un punto de partida. Medidas de norma (ASME, NOM-001-SEDE) y cálculos estructurales o eléctricos los revisa y firma un profesional responsable.

## Licencia

MIT: úsalas, modifícalas y compártelas.
