# Katas-Python
# Katas Python: Fundamentos y Lógica de Programación

---

## Descripción del Proyecto

Este proyecto consiste en una colección progresiva de 40 katas enfocadas en reforzar la lógica de programación y los fundamentos de Python.

El objetivo es consolidar conocimientos clave como:

● Manejo de tipos de datos básicos y funciones incorporadas.

● Manejo de estructuras de datos en Python y sus métodos.

● Manejo de condicionales.

● Manejo de estructuras de iteración

● Manejo de funciones en Python.

● Manejo de Clases y entendimiento de la programación orientada a objetos.

● Uso de módulos.

● Buenas prácticas
Cada ejercicio resuelve un problema específico aplicando buenas prácticas y control de errores.

---

## Estructura del Proyecto

```
Katas-Python/
│
├── notebooks/        # Jupyter Notebooks con las katas
├── README.md         # Documentación del proyecto
```

---

## Instalación y Requisitos

Este proyecto utiliza:

- Python 3.11
- Anaconda
- NumPy
- Jupyter Notebook

### 1️. Crear entorno virtual

```bash
conda create -n hackio python=3.11
```

### 2️. Activar entorno

```bash
conda activate hackio
```

### 3️. Instalar dependencias

```bash
pip install numpy notebook
```

### 4️. Ejecutar Jupyter

```bash
jupyter notebook
```

Seleccionar el kernel `hackio`.

---

## Resultados y Conclusiones

- Se implementaron correctamente estructuras funcionales como `map()`, `filter()` y `reduce()`.
- Se aplicaron validaciones y manejo de excepciones en múltiples escenarios.
- Se diseñaron clases orientadas a objetos (ej. `Arbol`, `UsuarioBanco`) con control de errores.
- Se reforzó el pensamiento lógico mediante resolución progresiva de problemas.
- Se implementaron funciones reutilizables y escalables.

El proyecto demuestra una comprensión sólida de los fundamentos de Python y su aplicación práctica.

---
## Ejemplos de Ejecución: 

### Kata 17 – Lista de dígitos a número

Entrada:
[5,7,2]

Salida:
572

---

### Kata 30 – Anagramas

Entrada:
"roma", "amor"

Salida:
True

---

### Kata 34 – Clase Árbol

Salida:
{'longitud_tronco': 2, 'numero_ramas': 2, 'longitudes_ramas': [2, 1]}

---

## Próximos Pasos

- Añadir tests automatizados con `pytest`.
- Modularizar el código en scripts dentro de `src/`.
- Añadir documentación tipo docstring profesional.
- Incorporar tipado estático (`type hints`).
- Crear una versión ejecutable desde terminal.

---

## Contribuciones

Las contribuciones son bienvenidas.

---

## Autora

Patricia Romo - Hack(i0) by The Power
- Proyecto de práctica de lógica y fundamentos en Python
