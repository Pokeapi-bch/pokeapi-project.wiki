### ✨ ¡Bienvenido al Buscador de Pokémon! - Guía de Inicio Rápido!✨

**¿Qué es este "Buscador de Pokémon"?** Imagina que quieres saber todo sobre tu Pokémon favorito: ¿cuánto pesa?, ¿qué tipo es?, ¿qué habilidades tiene? ¡Este "Buscador de Pokémon" es una pequeña aplicación web que te ayuda a hacer eso!
Solo tienes que escribir el nombre de un Pokémon, y la aplicación irá a una gran base de datos de Pokémon en internet (llamada "PokeAPI") para traerte toda su información y mostrársela de forma sencilla en tu navegador.

¡Es una herramienta divertida y un ejemplo de cómo funcionan las aplicaciones web por dentro!

**¿Qué Necesitas para Empezar?** (ojo) Para que esta aplicación funcione en tu computadora, necesitarás tener instalados algunos programas esenciales que te ayudarán a obtener y ejecutar el proyecto.
Asegúrate de tener:

Python: Es el "idioma" en el que está hecha la aplicación. Necesitas la versión Python 3.10 o superior. Visual Studio Code (VS Code): Es un programa muy útil que usaremos como editor de código y, lo más importante, para escribir los "comandos" (instrucciones) a la computadora de forma sencilla en su "terminal" integrada. 3. Paso 1: Instalar Python (Si Aún No lo Tienes) Si ya tienes Python (versión 3.10 o superior) instalado y funcionando, ¡puedes saltarte este paso! Si no, sigue estas instrucciones:

**¿Para qué?** Es el "motor" que hace funcionar nuestra aplicación. Descarga: Abre tu navegador de internet (Chrome, Firefox, Edge, etc.). Ve a la página oficial de Python: [Descargar Python (python.org)](https://www.python.org/downloads/windows/) Busca el botón amarillo para descargar la última versión estable de Python 3.10 o superior para Windows. (Por ejemplo, "Python 3.10.x"). Instalación (¡muy importante!): Abre el archivo que descargaste (suele llamarse python-3.10.x.exe). Al inicio de la instalación, ¡ASEGÚRATE de marcar la casilla que dice Add Python.exe to PATH (o similar)! Esto es crucial para que tu computadora sepa dónde encontrar Python. Luego, haz clic en Install Now (Instalar ahora) y sigue las instrucciones hasta que termine. 4. Paso 2: Descargar el Proyecto a tu Computadora Ahora que tienes Python (y ya cuentas con VS Code), ¡vamos a conseguir el código del Buscador de Pokémon!

Abre Visual Studio Code (VS Code). Abre la "Terminal" en VS Code: Ve al menú superior, haz clic en Terminal y luego en New Terminal (Nueva Terminal). Aparecerá una ventana de comandos en la parte inferior de VS Code. ¡Aquí escribiremos las instrucciones! Elige dónde guardar el proyecto: En la terminal, necesitas decidir en qué carpeta de tu computadora quieres guardar el proyecto. Por ejemplo, si quieres guardarlo en tu "Escritorio", puedes escribir: Bash

cd Desktop (Y presiona Enter). Si no estás seguro, la carpeta que aparece por defecto en la terminal suele ser tu carpeta de usuario. Descarga el proyecto (¡Clonar el repositorio!): En la terminal, escribe este comando. Esto le dice a Git que se conecte a GitHub y traiga una copia completa del proyecto a tu computadora: Bash

git clone https://github.com/Pokeapi-bch/pokeapi-project.git (Y presiona Enter). Verás unos mensajes mientras descarga. Cuando termine, tendrás una nueva carpeta llamada pokeapi-project en la ubicación donde estabas en la terminal. Entra a la carpeta del proyecto: Ahora, entra a la carpeta que acabas de descargar: Bash

cd pokeapi-project (Y presiona Enter). Tu terminal ahora mostrará que estás dentro de esa carpeta. Abre el proyecto en VS Code: Ve al menú superior de VS Code, haz clic en File (Archivo) y luego Open Folder... (Abrir Carpeta...). Navega hasta la carpeta pokeapi-project que acabas de descargar (por ejemplo, si la guardaste en Escritorio, busca C:\Users\TuUsuario\Desktop\pokeapi-project). Haz clic en Select Folder (Seleccionar Carpeta). 5. Paso 3: Configurar el "Entorno" Especial del Proyecto (¡Casi Listo!) Las aplicaciones de Python suelen necesitar un "entorno virtual" para funcionar bien. Piensa en ello como una "caja especial" o un "espacio de trabajo limpio" donde guardamos todas las piezas (librerías) que solo este proyecto necesita. Así, no se mezclan con otras aplicaciones de Python que puedas tener.

Asegúrate de que la terminal de VS Code está abierta y que tu estás en la carpeta pokeapi-project. Crea el entorno virtual: Escribe este comando : Bash

python -m venv venv (Y presiona Enter). Puede que tarde unos segundos en crearse la carpeta venv. Activa el entorno virtual: Escribe este comando (¡así la preparamos para usar!): Bash

.\venv\Scripts\activate (Y presiona Enter). ¡Verás un (venv) al inicio de la línea de comandos! Eso significa que tu "caja especial" está activa. Si no aparece, algo salió mal. Instala las "dependencias" del proyecto: Las dependencias son las piezas extras o "ingredientes" que la aplicación necesita para funcionar (como la parte que se conecta a internet o la que muestra cosas en la web). Las tenemos listadas en un archivo llamado requirements.txt. Escribe este comando : Bash

pip install -r requirements.txt (Y presiona Enter). Verás muchos mensajes mientras descarga e instala. ¡Es normal y puede tardar un poco! 6. Paso 4: ¡Ejecutar el Buscador de Pokémon! ¡Ya casi terminamos! Es hora de encender la aplicación.

Asegúrate de que tu "caja especial" esté activa ((venv) al inicio de la terminal).

Inicia la aplicación:

Escribe este comando en la terminal: Bash

uvicorn main:app --reload (Y presiona Enter). Verás algunos mensajes, incluyendo una línea que dice: Uvicorn running on http://127.0.0.1:8000/ (Press CTRL+C to quit) ¡Eso significa que la aplicación está funcionando en tu computadora! Abre la aplicación en tu navegador:

Abre tu navegador de internet (Chrome, Firefox, Edge, etc.). En la barra de direcciones (donde escribes las páginas web), escribe http://localhost:8000/ Presiona Enter. ¡Deberías ver la página del Buscador de Pokémon en tu navegador!

¿Tienes Preguntas o Problemas Comunes? Si algo no funciona, no te preocupes, ¡es normal! Aquí hay algunas soluciones rápidas para problemas comunes:
"Comando no reconocido" (ej: python no funciona en la terminal): Causa: Es posible que no se hayan instalado correctamente, o la opción "Add to PATH" no se marcó durante la instalación de Python. Solución: Desinstala el programa y vuelve a instalarlo, ¡asegurándote de marcar "Add to PATH" al inicio! O, si ya tienes Python, puedes intentar usar py -3.10 en lugar de python. ModuleNotFoundError: No module named 'fastapi' (o similar) después de activar (venv): Causa: Las "dependencias" no se instalaron correctamente en tu "caja especial" (entorno virtual). Solución: Asegúrate de que el (venv) aparece en tu terminal y vuelve a ejecutar: Bash

pip install -r requirements.txt La aplicación no inicia con uvicorn (ej: "Address already in use" o da un error): Causa: A veces, el "puerto 8000" (la "puerta" que usa la aplicación en tu computadora) está siendo usado por otra aplicación. Solución: Intenta reiniciar VS Code o tu computadora. También puedes cerrar otras aplicaciones que puedan estar usando ese puerto. Espero te haya ayudado y puedas utilizar mi proyecto!.









































