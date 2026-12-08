# Flujograma — Apagador

## Uso de la app

```mermaid
flowchart LR
    A[Abrir Apagador] --> B{Modo}
    B -->|Minutos| C[Elegir duración]
    B -->|Hora exacta| D[Elegir hora del día]
    C --> E[Programar apagado de Windows]
    D --> E
    E --> F[Cuenta atrás visible]
    F -->|Cancelar| G[shutdown /a — apagado cancelado]
    F -->|Llega a 0| H[Windows se apaga]
```

## Construcción y publicación

```mermaid
flowchart LR
    A[Editar apagador_app.py] --> B[Subir VERSION.txt]
    B --> C[herramientas-apps: construir.py exe]
    C --> D[Instalador .exe + actualizador]
    D --> E[Probar en otra carpeta]
    E --> F[Publicar en portal]
```
