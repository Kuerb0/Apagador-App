# CLAUDE.md — Apagador

Programador de apagado de Windows con interfaz gráfica (Python + tkinter). Eliges minutos o una hora exacta y se puede cancelar, incluso durante la cuenta atrás.

## Reglas
- Idioma: español en docs, commits y respuestas; identificadores en inglés.
- Código de la app: `apagador_app.py` (un solo fichero, tkinter, sin dependencias externas).
- El .exe y el instalador los construye `herramientas-apps` con `app.json` (modo PyInstaller). No reintroducir scripts propios de instalador: `herramientas/` queda solo con plantillas heredadas.
- Versión en `VERSION.txt`; subirla en cada release.
- Antes de publicar, instalar fuera de la ruta por defecto y abrir.

## Ojo
- El apagado usa el `shutdown` de Windows: probar siempre con cancelación inmediata (`shutdown /a`) para no apagar el equipo por error.
- La ventana es `topmost`; no quitarlo sin hablarlo.

## Docs
- `ROADMAP.md` — estado y pendientes.
- `docs/flujograma.md` — flujo de la app y de su construcción.

La versión visible en la UI se lee de VERSION.txt (junto al script o en sys._MEIPASS); no la dupliques.
