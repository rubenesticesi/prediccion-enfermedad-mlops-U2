# Evidencia de entrega — Semanas 3-4: GitHub + GitHub Actions

Este documento resume la trazabilidad del repositorio para la actividad de MLOps correspondiente a repositorio GitHub y GitHub Actions.

## Repositorio

- Repositorio: `rubenesticesi/prediccion-enfermedad-mlops-U2`
- Rama principal: `main`
- Aplicación: servicio de predicción de estado de enfermedad para médicos.
- Tecnología principal: Python, FastAPI, Docker y GitHub Actions.

## Requisitos funcionales implementados

La solución contiene una función de predicción simulada que retorna cinco categorías:

1. `NO ENFERMO`
2. `ENFERMEDAD LEVE`
3. `ENFERMEDAD AGUDA`
4. `ENFERMEDAD CRÓNICA`
5. `ENFERMEDAD TERMINAL`

La categoría `ENFERMEDAD TERMINAL` corresponde al nuevo requerimiento de la actividad de Semanas 3-4.

## Estadísticas de predicciones

El servicio expone un endpoint de estadísticas en:

```text
/stats
```

El reporte permite consultar:

- número total de predicciones realizadas por cada categoría;
- últimas cinco predicciones realizadas;
- fecha de la última predicción.

## Pruebas unitarias

El repositorio contiene pruebas unitarias con `pytest` en:

```text
tests/test_modelo.py
```

Estas pruebas validan, entre otros puntos:

- que el modelo pueda retornar las cinco categorías;
- que las estadísticas estén vacías antes de realizar predicciones;
- que las estadísticas se actualicen después de ejecutar predicciones;
- que la API valide parámetros incorrectos.

## CI/CD con GitHub Actions

El workflow se encuentra en:

```text
.github/workflows/ci-cd.yml
```

Eventos configurados:

1. `pull_request` contra `main`:
   - comenta en el PR: `CI/CD en acción. Ejecutando tareas …`;
   - ejecuta pruebas unitarias;
   - comenta en el PR: `CI/CD terminado con éxito.`.

2. `push` sobre `main`:
   - ejecuta nuevamente pruebas unitarias;
   - construye la imagen Docker;
   - publica la imagen en GitHub Container Registry (`ghcr.io`).

## Pendientes manuales en GitHub

Algunos pasos se realizan desde la interfaz web del propietario del repositorio:

1. Agregar como colaborador al profesor: `aviladavid28@gmail.com`.
2. Proteger la rama `main` desde `Settings > Branches > Branch protection rules`.
3. Verificar en `Actions` que el workflow de CI/CD se ejecute correctamente.

## Comandos básicos de validación

```bash
pip install -r requirements.txt
pytest tests/test_modelo.py -v
```

```bash
docker build -t modelo-prediccion .
docker run -d -p 8000:8000 --name prediccion modelo-prediccion
```

Luego abrir:

```text
http://localhost:8000
http://localhost:8000/docs
http://localhost:8000/stats
```
