RayoAI para Windows (wxPython)
==============================

Aplicación de escritorio accesible para Windows con atajos globales para:

- Tomar una foto con la cámara
- Describir la imagen del portapapeles
- Tomar una captura de pantalla

Arquitectura
------------

- Paquete: ``rayoai_win``
- UI: ``wxPython`` (global hotkeys mediante ``RegisterHotKey`` en MSW)
- Servicios de imagen: captura de pantalla y portapapeles con wx; cámara con OpenCV opcional
- IA: integración con Google Gemini (chat con múltiples imágenes)
- Configuración: ``%APPDATA%/RayoAI/config.ini``
- i18n: ``gettext`` con plantilla ``.pot`` y ``.po`` (es/en)
- Bandeja del sistema y cerrar-a-bandeja (opcional)
- TTS opcional (SAPI) para leer descripciones

Requisitos
----------

- Python 3.10+
- wxPython (necesario): ``pip install -U wxPython``
- Opcional (cámara): ``pip install opencv-python``
- Gemini: ``pip install google-genai``
- Opcional (TTS Windows): ``pip install pywin32``

Instalación
-----------

1. Crear venv (opcional) e instalar dependencias mínimas::

   python -m venv .venv
   .venv\\Scripts\\activate
   pip install -U wxPython

2. (Opcional) Cámara y Gemini::

   pip install opencv-python google-genai

Ejecución
---------

Ejecuta la app con::

   python -m rayoai_win

Internacionalización
--------------------

- Mensajes definidos con gettext. Plantilla: ``rayoai_win/locales/rayoai.pot``
- Traducciones de ejemplo: ``rayoai_win/locales/es/LC_MESSAGES/rayoai.po`` y ``.../en/.../rayoai.po``
- Para activar traducciones reales, compila ``.po`` a ``.mo`` y colócalos en las mismas rutas::

   msgfmt rayoai_win/locales/es/LC_MESSAGES/rayoai.po -o rayoai_win/locales/es/LC_MESSAGES/rayoai.mo
   msgfmt rayoai_win/locales/en/LC_MESSAGES/rayoai.po -o rayoai_win/locales/en/LC_MESSAGES/rayoai.mo

La app usa español por defecto; puedes cambiar a inglés editando el archivo de configuración o el idioma del sistema.

Atajos Globales (por defecto)
-----------------------------

- Ctrl+Alt+C: Cámara
- Ctrl+Alt+V: Portapapeles
- Ctrl+Alt+S: Captura de pantalla

Estos atajos se registran de forma global (funcionan aunque la ventana no tenga foco). Puedes cambiarlos editando ``%APPDATA%/RayoAI/config.ini``.

También puedes cambiarlos desde el diálogo de Ajustes (Archivo → Ajustes...).

Gemini
------

- Configura tu API Key de Gemini en el menú Archivo → Ajustes…

Notas de Accesibilidad
----------------------

- Controles con etiquetas claras, atajos de teclado (&) y tooltips.
- Mensajes en barra de estado y área de salida legible.
- Sin dependencias de TTS para mantener instalación mínima (puede añadirse si lo deseas).
- TTS opcional: activa "Leer descripciones por voz" en Ajustes (requiere ``pywin32``).
- Cerrar a bandeja: activa la opción en Ajustes para ejecutar en segundo plano con atajos globales.

Empaquetado (opcional)
----------------------

Puedes generar un ejecutable con PyInstaller::

   pip install pyinstaller
   pyinstaller -F -w -n RayoAI --hidden-import=wx --hidden-import=wx.adv rayoai_win\app.py

Revisa rutas de locales y recursos si necesitas distribuir traducciones compiladas ``.mo``.


Atajos dentro de la ventana
---------------------------

- Alt+1: Inicio
- Alt+2: Historial
- Alt+3: Acerca de
- Alt+4: Ajustes
- Alt+F4: Salir (si no está activado "minimizar a bandeja")

Nota: la navegación con Tab es cíclica e incluye la barra de pestañas del cuaderno (Notebook), para que siempre puedas encontrarlas al tabular.
