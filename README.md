# ToDo List Testing

Sistema de Gestión de Tareas en Python con PyTest, TDD, SOLID y cobertura de pruebas.

## Requisitos
- Python 3.8+ (probado con 3.10.6)
- pip

## Entorno recomendado (Windows + Git Bash)
Para evitar problemas con el PATH del ejecutable `pytest`, se recomienda ejecutar **vía módulo** dentro de un **entorno virtual**.

```bash
# 1) Crear y activar entorno virtual
python -m venv .venv
# Activar en Git Bash
source .venv/Scripts/activate

# 2) Actualizar pip e instalar dependencias
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# 3) Ejecutar pruebas y cobertura (vía módulo)
python -m pytest -v --cov=src --cov-report=term-missing --cov-report=html

# 4) Abrir el reporte de cobertura
# Windows
start coverage/index.html
```
> Nota: Si usa CMD/PowerShell, active el entorno con `.venv\Scripts\activate`.

## Instalación (alternativa rápida)
```bash
pip install -r requirements.txt
```
> Si `pytest` no se encuentra como comando, utilice `python -m pytest` o active el entorno virtual.

## Ejecutar Tests y Cobertura (forma estándar)
```bash
pytest -v --cov=src --cov-report=term-missing --cov-report=html
# El reporte HTML queda en coverage/index.html
```
**Sugerencia:** En Windows + Git Bash, prefiera:
```bash
python -m pytest -v --cov=src --cov-report=term-missing --cov-report=html
```

## Estructura
```
src/
  task.py
  task_manager.py
tests/
  test_task.py
  test_manager.py
docs/
  design.md
```
## Evidencia de IMG
- **Files covertura**
![alt text](image.png)
- **Functions Covertura**
![alt text](image-1.png)
- **Classes Covertura**
![alt text](image-2.png)
## Solución de problemas (FAQ)
- **`bash: pytest: command not found`**  
  Use `python -m pytest` y verifique que el entorno virtual esté activo (`source .venv/Scripts/activate`).
- **`ModuleNotFoundError: No module named 'src'`**  
  Ejecute los tests desde la raíz del proyecto (`todo-list-testing/`).

## CI/CD
Incluye workflow de GitHub Actions para ejecutar tests y cobertura en cada push/PR.
