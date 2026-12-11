---
description: Instala las dependencias de Python (ezdxf, matplotlib, shapely) y prueba una skill con su ejemplo.
allowed-tools: Bash
---

Prepara esta computadora para usar las skills de AutoCAD de este plugin. Hazlo en este orden y reporta cada paso en una línea.

1. **Python.** Averigua qué comando de Python funciona: en Windows prueba `py --version` y luego `python --version`; en Mac/Linux prueba `python3 --version`. Si ninguno funciona, dile al usuario cómo instalarlo (Windows: `winget install Python.Python.3.12` o python.org marcando "Add python.exe to PATH"; Mac: `brew install python`; Linux: el gestor de paquetes de su distro) y detente aquí.

2. **Dependencias.** Con el comando que funcionó, ejecuta `<python> -m pip install ezdxf matplotlib shapely`. Si pip falla por permisos, vuelve a intentarlo con `--user`.

3. **Prueba.** Corre el ejemplo del cuadro de construcción y genera el DXF en una carpeta temporal:

   `<python> "${CLAUDE_PLUGIN_ROOT}/skills/cuadro-de-construccion/scripts/generar.py" "${CLAUDE_PLUGIN_ROOT}/skills/cuadro-de-construccion/ejemplos/terreno_lote.json" <carpeta_temporal>/prueba.dxf`

   Debe imprimir una superficie de 1,680.014 m². Si imprime eso, la instalación está bien. Si falla, muestra el error completo y propón la solución.

4. **Resumen.** Dile al usuario qué comando de Python debe usarse de ahora en adelante y recuérdale las 5 skills disponibles con un ejemplo de qué pedir a cada una:
   - `planta-arquitectonica`: "Hazme la planta de una casa de 2 recámaras en un terreno de 7 × 9 m."
   - `cuadro-de-construccion`: "Te paso las coordenadas del terreno, hazme el cuadro de construcción."
   - `perfil-de-terreno`: "Con estos cadenamientos y elevaciones propón una rasante y calcula corte y terraplén."
   - `brida-mecanica`: "Plano de taller de una brida slip-on de 4 pulgadas clase 150."
   - `diagrama-unifilar`: "Esta es la lista de aparatos de la casa, hazme el cuadro de cargas y el unifilar."

   Y que en AutoCAD el .dxf se abre con **Archivo › Abrir** y después `ZOOM` `E` para ver todo el dibujo.
