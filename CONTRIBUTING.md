# Cómo contribuir

## Una rama por cambio

Crea una rama desde `main` para cada cambio con:

```bash
git switch -c nombre-del-cambio
```

## Mensajes de commit

- Un resumen en imperativo, de 50 caracteres como mucho, con prefijo:
  - `feat:` si añade algo nuevo
  - `fix:` si corrige un error
  - `docs:` si actualiza la documentación
- Una línea en blanco.
- Un cuerpo opcional que explique por qué se realiza el cambio.

## Pull requests

1. Sube tu rama con `git push -u origin nombre-del-cambio`.
2. Abre una pull request hacia `main` en GitHub.
3. Solicita una revisión antes de fusionar.
