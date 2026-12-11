# Instrucciones de instalación manual (para Claude)

> La forma recomendada es instalar el repositorio como plugin de Claude Code:
> `/plugin marketplace add santmun/autocad-claude-skills` y luego `/plugin install autocad-skills@autocad-claude-skills`,
> seguido de `/autocad-skills:instalar`. Esta página es la alternativa manual: copiar las skills a la carpeta de skills del usuario.

Si eres Claude y el usuario te pidió instalar estas skills copiándolas a mano, haz esto. Funciona en Windows, Mac y Linux: revisa el sistema operativo y usa los comandos que le tocan.

1. Clona el repositorio en una carpeta temporal:
   - Mac / Linux: `git clone --depth 1 https://github.com/santmun/autocad-claude-skills /tmp/autocad-claude-skills`
   - Windows (PowerShell): `git clone --depth 1 https://github.com/santmun/autocad-claude-skills $env:TEMP\autocad-claude-skills`
   - Si no hay git, descarga el zip del repositorio y descomprímelo.
2. Crea la carpeta de skills del usuario si no existe:
   - Mac / Linux: `~/.claude/skills/`
   - Windows: `%USERPROFILE%\.claude\skills\` (por ejemplo `C:\Users\<usuario>\.claude\skills\`)
3. Copia cada carpeta de `skills/` a esa carpeta:
   planta-arquitectonica, cuadro-de-construccion, perfil-de-terreno, brida-mecanica y diagrama-unifilar.
   Si ya existe una con el mismo nombre, pregúntale al usuario antes de reemplazarla.
4. Instala las dependencias de Python:
   - Mac / Linux: `python3 -m pip install ezdxf matplotlib shapely`
   - Windows: `py -m pip install ezdxf matplotlib shapely` (o `python -m pip ...`)
   - Si no hay Python en Windows, dile al usuario que lo instale desde python.org marcando "Add python.exe to PATH", o con `winget install Python.Python.3.12`.
5. Prueba una skill con el ejemplo del cuadro de construcción:
   - Mac / Linux: `python3 ~/.claude/skills/cuadro-de-construccion/scripts/generar.py ~/.claude/skills/cuadro-de-construccion/ejemplos/terreno_lote.json /tmp/prueba.dxf`
   - Windows: `py "$env:USERPROFILE\.claude\skills\cuadro-de-construccion\scripts\generar.py" "$env:USERPROFILE\.claude\skills\cuadro-de-construccion\ejemplos\terreno_lote.json" "$env:TEMP\prueba.dxf"`
   Debe imprimir una superficie de 1,680.014 m².
6. Dile al usuario qué quedó instalado y que reinicie Claude Code para que cargue las skills. Dale un ejemplo de qué puede pedir.

Al correr las skills después, usa el comando de Python que funcionó aquí (`python3` en Mac/Linux, `py` o `python` en Windows) y guarda los archivos donde el usuario los pueda abrir, por ejemplo en su carpeta de Documentos.

Si el usuario usa Claude en la app o la web y no Claude Code, dile que descargue los zips de la carpeta `zips/` y los suba en Configuración › Capacidades › Skills.
