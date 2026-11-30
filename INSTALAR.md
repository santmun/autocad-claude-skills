# Instrucciones de instalación (para Claude)

Si eres Claude y el usuario te pidió instalar estas skills, haz esto:

1. Clona el repositorio en una carpeta temporal:
   `git clone --depth 1 https://github.com/santmun/autocad-claude-skills /tmp/autocad-claude-skills`
2. Crea la carpeta de skills del usuario si no existe: `~/.claude/skills/`.
3. Copia cada carpeta de `skills/` a `~/.claude/skills/`:
   planta-arquitectonica, cuadro-de-construccion, perfil-de-terreno, brida-mecanica y diagrama-unifilar.
   Si ya existe una con el mismo nombre, pregúntale al usuario antes de reemplazarla.
4. Instala las dependencias de Python: `python3 -m pip install ezdxf matplotlib shapely`.
5. Prueba una skill: corre
   `python3 ~/.claude/skills/cuadro-de-construccion/scripts/generar.py ~/.claude/skills/cuadro-de-construccion/ejemplos/terreno_lote.json /tmp/prueba.dxf`
   Debe imprimir una superficie de 1,680.014 m².
6. Dile al usuario qué quedó instalado y que reinicie Claude Code para que cargue las skills. Dale un ejemplo de qué puede pedir.

Si el usuario usa Claude en la app o la web y no Claude Code, dile que descargue los zips de la carpeta `zips/` y los suba en Configuración › Capacidades › Skills.
