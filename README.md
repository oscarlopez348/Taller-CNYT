# Librería de Álgebra Lineal Compleja en Python

Este repositorio contiene la implementación en Python de una librería para realizar operaciones algebraicas sobre espacios vectoriales y matriciales complejos, utilizando el tipo nativo `complex` y la librería NumPy.

## Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Requisitos e Instalación](#requisitos-e-instalación)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Explicación de las Operaciones Implementadas](#explicación-de-las-operaciones-implementadas)
- [Buenas Prácticas y Criterios Numéricos](#buenas-prácticas-y-criterios-numéricos)
- [Entrada Dinámica de Datos](#entrada-dinámica-de-datos)
- [Ejemplo de Ejecución](#ejemplo-de-ejecución)

## Descripción General

El objetivo de este proyecto es proveer un conjunto de funciones modulares y reutilizables para el cómputo de operaciones de álgebra lineal sobre el campo de los números complejos.

Se incluyen validaciones de propiedades estructurales de matrices (como matrices unitarias y hermitianas), transformaciones avanzadas como el producto tensor de Kronecker, y captura dinámica de datos mediante consola.

## Requisitos e Instalación

Para ejecutar los notebooks de Jupyter o scripts de Python incluidos en este repositorio, asegúrate de contar con Python 3.8 o superior y NumPy instalado:

```bash
pip install numpy jupyter
```

## Estructura del Repositorio

```
.
├── README.md
└── notebook_complejos.ipynb
```

## Explicación de las Operaciones Implementadas

A continuación se detalla cada una de las 18 operaciones requeridas:

### 1. Adición de vectores complejos
**Concepto:** Suma elemento a elemento entre dos vectores de la misma dimensión, combinando sus partes reales e imaginarias por separado.
**Función:** `adicion_vectores(v1, v2)`

### 2. Inverso (aditivo) de un vector complejo
**Concepto:** Invierte el signo de cada componente (parte real e imaginaria) del vector.
**Función:** `inverso_aditivo_vector(v)`

### 3. Multiplicación de un escalar por un vector complejo
**Concepto:** Escala cada entrada del vector multiplicándola por un número complejo.
**Función:** `multiplicacion_escalar_vector(c, v)`

### 4. Adición de matrices complejas
**Concepto:** Suma posición a posición dos matrices de las mismas dimensiones.
**Función:** `adicion_matrices(m1, m2)`

### 5. Inversa (aditiva) de una matriz compleja
**Concepto:** Niega todas las entradas de una matriz compleja.
**Función:** `inverso_aditivo_matriz(m)`

### 6. Multiplicación de un escalar por una matriz compleja
**Concepto:** Multiplica cada entrada de la matriz por el escalar complejo especificado.
**Función:** `multiplicacion_escalar_matriz(c, m)`

### 7. Transpuesta de una matriz/vector
**Concepto:** Intercambia filas por columnas sin alterar las partes imaginarias.
**Función:** `transpuesta(array)`

### 8. Conjugada de una matriz/vector
**Concepto:** Cambia el signo de la parte imaginaria de cada elemento.
**Función:** `conjugada(array)`

### 9. Adjunta (daga) de una matriz/vector
**Concepto:** Obtiene la conjugada transpuesta de la matriz/vector.
**Función:** `adjunta(array)`

### 10. Producto de dos matrices
**Concepto:** Multiplicación estándar de matrices de dimensiones compatibles.
**Función:** `producto_matrices(m1, m2)`

### 11. Función para calcular la acción de una matriz sobre un vector
**Concepto:** Aplica la transformación lineal definida por la matriz sobre un vector columna.
**Función:** `accion_matriz_vector(m, v)`

### 12. Producto interno de dos vectores
**Concepto:** Producto escalar complejo donde el primer vector se conjuga. Se implementa usando `np.vdot()`.
**Función:** `producto_interno(v1, v2)`

### 13. Norma de un vector
**Concepto:** Mide la longitud o magnitud del vector en el espacio complejo.
**Función:** `norma_vector(v)`

### 14. Distancia entre dos vectores
**Concepto:** Calcula la norma de la diferencia entre dos vectores.
**Función:** `distancia_vectores(v1, v2)`

### 15. Valores y vectores propios de una matriz
**Concepto:** Calcula los escalares y vectores propios que satisfacen la ecuación de la matriz.
**Función:** `valores_vectores_propios(m)`

### 16. Revisar si una matriz es unitaria
**Concepto:** Comprueba si la inversa de una matriz es igual a su adjunta. Se evalúa numéricamente con `np.allclose()`.
**Función:** `es_unitaria(m)`

### 17. Revisar si una matriz es Hermitiana
**Concepto:** Verifica si una matriz es igual a su propia transpuesta conjugada. Se evalúa con `np.allclose()`.
**Función:** `es_hermitiana(m)`

### 18. Producto tensor de dos matrices/vectores
**Concepto:** Construye el producto de Kronecker de dos matrices o vectores.
**Función:** `producto_tensor(a, b)`

## Buenas Prácticas y Criterios Numéricos

- **Encapsulamiento Modular:** Cada cálculo está delimitado en su propia función pura, evitando variables globales dispersas.
- **Comparación por Tolerancia:** Para las comprobaciones de matrices hermitianas y unitarias no se emplea el operador de igualdad estricta `==`. Se utiliza `np.allclose()`, evitando falsos negativos por imprecisiones en coma flotante (`complex128`).
- **Producto Interno Complejo:** Se hace uso explícito de `np.vdot()`, garantizando que el primer argumento aplique la conjugada compleja según la convención matemática y de la física cuántica.

## Entrada Dinámica de Datos

El programa incluye funciones helper (`pedir_vector`, `pedir_matriz`, `pedir_escalar`) que permiten al usuario o evaluador ingresar vectores, matrices o escalares interactiva y dinámicamente mediante la consola estándar (`input()`).

**Formatos aceptados:**

- **Escalares o Elementos Complejos:** `1+2j`, `3-1j`, `4j`, `5`
- **Vectores o Filas de Matriz:** Elementos separados por comas, por ejemplo: `1+2j, 3-1j`

## Ejemplo de Ejecución

Al ejecutar la celda o script en Jupyter Notebook, la consola solicitará la entrada interactiva:

```
--- Ingrese Vector 1 ---
Ingrese los números separados por comas (Ejemplo: 1+2j, 3-1j, 4):

1+2j, 3-1j

--- Ingrese Escalar c ---
Ejemplo: 3-2j o 5

3-2j
```
