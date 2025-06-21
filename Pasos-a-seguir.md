Página de Wiki: ✨ Buscador de Pokémon - Guía de Inicio Rápido ✨
1. ¿Qué es este Proyecto?
Una aplicación web que te permite buscar información detallada de Pokémon (ID, tipos, habilidades, imagen) utilizando la base de datos de PokeAPI.

2. Requisitos Previos
Asegúrate de tener instalados en tu computadora:

Python 3.10+
Git
Visual Studio Code (VS Code)
3. Pasos para Ejecutar el Proyecto
Sigue estas instrucciones en la terminal de Visual Studio Code:

Paso 3.1: Descargar el Proyecto
Abre VS Code.

Abre una nueva terminal en VS Code: Ve a Terminal > New Terminal.

Descarga el código del proyecto (clonar repositorio). Puedes ir a la carpeta donde quieras guardarlo (ej: cd Desktop).

Bash

git clone https://github.com/Pokeapi-bch/pokeapi-project.git
Entra a la carpeta del proyecto:

Bash

cd pokeapi-project
Abre la carpeta del proyecto en VS Code:

Ve a File > Open Folder...
Selecciona la carpeta pokeapi-project que acabas de descargar.
Paso 3.2: Configurar el Entorno de Python
Crea el entorno virtual (una "caja" para las librerías del proyecto):

Bash

python -m venv venv
Activa el entorno virtual:

Bash

.\venv\Scripts\activate
Verás (venv) al inicio de la línea de comandos, indicando que está activo.
Instala las dependencias (librerías que el proyecto necesita):

Bash

pip install -r requirements.txt
Paso 3.3: Iniciar la Aplicación
Asegúrate de que tu entorno virtual esté activo ((venv) en la terminal).

Inicia el servidor web de la aplicación:

Bash

uvicorn main:app --reload
Verás un mensaje que indica que el servidor está corriendo en http://127.0.0.1:8000.
Abre la aplicación en tu navegador web:

En la barra de direcciones de tu navegador, escribe:
http://localhost:8000/
Presiona Enter. ¡Listo!
4. Solución Rápida de Problemas
"Comando no reconocido" (ej: python, git, uvicorn):

Si el comando es python o git, asegúrate de que Python y Git estén instalados correctamente y en tu PATH (puedes reinstalar y verificar esa opción).
Si el comando es uvicorn o pip, asegúrate de que tu entorno virtual ((venv)) esté activado y que hayas instalado las dependencias (pip install -r requirements.txt).
Aplicación no inicia (uvicorn da error):

Es posible que el "puerto 8000" ya esté en uso. Intenta reiniciar VS Code o tu computadora.