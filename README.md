# Sultanes Nazaríes de Granada

![CI/CD](https://github.com/TU_USUARIO/sultanes/actions/workflows/ci-cd.yml/badge.svg)

Aplicación web Flask que muestra información sobre los emires y sultanes nazaríes de Granada.

## Rutas

| Ruta | Descripción |
|---|---|
| `GET /` | Página principal con la lista de sultanes |
| `GET /health` | Endpoint de salud: devuelve `{"status": "ok"}` |

## Requisitos

- Python 3.12
- Docker (opcional)

## Ejecución local

```bash
pip install -r requirements.txt
flask run
```

## Tests

```bash
pytest tests/ -v
```
