# AutoCAD + Claude: 5 skills gratis

Planos de AutoCAD de nivel profesional a partir de lo que ya tienes: una descripción, una foto de la libreta, un Excel o la lista que te manda un cliente. Claude hace los cálculos y te entrega un archivo `.dxf` que abres en AutoCAD (Windows o Mac), con capas, cotas, tablas y membrete.

![Muestrario de las 5 skills](muestrario.png)

| Skill | Carrera | Qué te entrega |
|---|---|---|
| [planta-arquitectonica](skills/planta-arquitectonica) | Arquitectura | Planta amueblada con ejes, cotas, cuadro de áreas, cancelería (puertas y ventanas) y membrete |
| [cuadro-de-construccion](skills/cuadro-de-construccion) | Topografía | Polígono del terreno con rumbos, distancias, colindancias, superficie y cuadro de construcción |
| [perfil-de-terreno](skills/perfil-de-terreno) | Ingeniería civil | Perfil del camino con rasante, curvas verticales, corte, terraplén y volúmenes en m³ |
| [brida-mecanica](skills/brida-mecanica) | Ingeniería mecánica | Plano de taller de una brida ASME: vista frontal, corte A-A, tolerancias y peso |
| [diagrama-unifilar](skills/diagrama-unifilar) | Ingeniería eléctrica | Cuadro de cargas, pastillas, calibres, tierra física, balanceo de fases y unifilar |

## Instalación

### Opción 1 · Claude Code (la más fácil)
Copia este mensaje en Claude Code y él hace todo:

```
Instala las skills de AutoCAD de este repositorio: https://github.com/santmun/autocad-claude-skills
Sigue las instrucciones de INSTALAR.md.
```

### Opción 2 · Claude en la app o en la web
1. Descarga el zip de la skill que quieras desde la carpeta [`zips/`](zips).
2. En Claude ve a **Configuración › Capacidades** y activa la ejecución de código.
3. En **Skills**, sube el zip. Repite con cada skill que quieras.

## Cómo se usa
Pídele el plano como se lo pedirías a un compañero:

- "Mi profe me dejó esta casa de 3 recámaras en un terreno de 10 × 20 m, hazme la planta."
- "Te paso la foto de la libreta, hazme el cuadro de construcción."
- "Con este Excel de nivelación propón una rasante y calcula corte y terraplén."
- "Plano de taller de una brida slip-on de 4 pulgadas clase 150."
- "Mi cliente me mandó esta lista de aparatos, hazme el cuadro de cargas y el unifilar."

Claude te entrega el `.dxf`. En AutoCAD: **Archivo › Abrir**, eliges el archivo y escribes `ZOOM` y luego `E` para ver todo el dibujo.

Para hacer cambios solo díselo: "haz la recámara 50 cm más ancha", "ahora de 6 pulgadas", "agrega otro minisplit".

## Importante
Los planos y los cálculos son un punto de partida. Medidas de norma (ASME, NOM-001-SEDE) y cálculos estructurales o eléctricos los revisa y firma un profesional responsable.

## Requisitos (solo si las corres tú)
Python 3 con `pip install ezdxf matplotlib shapely`. Cada skill trae su script en `scripts/generar.py` y un ejemplo en `ejemplos/`.

Funciona en **Windows, Mac y Linux**: el `.dxf` abre igual en AutoCAD para Windows o Mac. En Windows, si no tienes Python, Claude Code te dice cómo instalarlo.

Licencia MIT: úsalas, modifícalas y compártelas.
