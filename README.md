# Librería de Álgebra Lineal Compleja en Python

Este repositorio contiene la implementación en Python de una librería para realizar operaciones algebraicas sobre espacios vectoriales y matriciales complejos, utilizando el tipo nativo `complex` y la librería `NumPy`.

---

## Tabla de Contenidos

- [Descripcion General](#descripcion-general)
- [Requisitos e Instalacion](#requisitos-e-instalacion)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Explicacion de las Operaciones Implementadas](#explicacion-de-las-operaciones-implementadas)
- [Buenas Practicas y Criterios Numericos](#buenas-practicas-y-criterios-numericos)
- [Entrada Dinamica de Datos](#entrada-dinamica-de-datos)
- [Ejemplo de Ejecucion](#ejemplo-de-ejecucion)

---

## Descripcion General

El objetivo de este proyecto es proveer un conjunto de funciones modulares y reutilizables para el cómputo de operaciones de álgebra lineal sobre el campo de los números complejos ($\mathbb{C}$). 

Se incluyen validaciones de propiedades estructurales de matrices (como matrices unitarias y hermitianas), transformaciones avanzadas como el producto tensor de Kronecker, y captura dinámica de datos mediante consola.

---

## Requisitos e Instalacion

Para ejecutar los notebooks de Jupyter o scripts de Python incluidos en este repositorio, asegúrate de contar con Python 3.8 o superior y NumPy instalado:

```bash
pip install numpy jupyter

Explicacion de las Operaciones ImplementadasA continuación se detalla cada una de las 18 operaciones requeridas, explicando su concepto matemático y su implementación en código:1. Adición de vectores complejosConcepto: Suma elemento a elemento entre dos vectores de la misma dimensión, combinando sus partes reales e imaginarias por separado.Fórmula: $(u + v)_i = u_i + v_i$Función: adicion_vectores(v1, v2)2. Inverso (aditivo) de un vector complejoConcepto: Invierte el signo de cada componente (parte real e imaginaria) del vector.Fórmula: $(-v)_i = -v_i$Función: inverso_aditivo_vector(v)3. Multiplicación de un escalar por un vector complejoConcepto: Escala cada entrada del vector multiplicándola por un número complejo $c \in \mathbb{C}$.Fórmula: $(c \cdot v)_i = c \cdot v_i$Función: multiplicacion_escalar_vector(c, v)4. Adición de matrices complejasConcepto: Suma posición a posición dos matrices de las mismas dimensiones.Fórmula: $(A + B)_{i,j} = A_{i,j} + B_{i,j}$Función: adicion_matrices(m1, m2)5. Inversa (aditiva) de una matriz complejaConcepto: Niega todas las entradas de una matriz compleja.Fórmula: $(-A)_{i,j} = -A_{i,j}$Función: inverso_aditivo_matriz(m)6. Multiplicación de un escalar por una matriz complejaConcepto: Multiplica cada entrada de la matriz por el escalar complejo especificado.Fórmula: $(c \cdot A)_{i,j} = c \cdot A_{i,j}$Función: multiplicacion_escalar_matriz(c, m)7. Transpuesta de una matriz/vectorConcepto: Intercambia filas por columnas sin alterar las partes imaginarias.Fórmula: $(A^T)_{i,j} = A_{j,i}$Función: transpuesta(array)8. Conjugada de una matriz/vectorConcepto: Cambia el signo de la parte imaginaria de cada elemento ($a + bi \to a - bi$).Fórmula: $(\bar{A})_{i,j} = \overline{A_{i,j}}$Función: conjugada(array)9. Adjunta (daga) de una matriz/vectorConcepto: Obtiene la conjugada transpuesta de la matriz/vector ($A^\dagger = (\bar{A})^T$).Fórmula: $(A^\dagger)_{i,j} = \overline{A_{j,i}}$Función: adjunta(array)10. Producto de dos matricesConcepto: Multiplicación estándar de matrices de dimensiones compatibles $(m \times n) \times (n \times p)$.Fórmula: $(A \cdot B)_{i,j} = \sum_{k} A_{i,k} B_{k,j}$Función: producto_matrices(m1, m2)11. Función para calcular la "acción" de una matriz sobre un vectorConcepto: Aplica la transformación lineal definida por la matriz $A$ sobre un vector columna $v$.Fórmula: $w = A \cdot v$Función: accion_matriz_vector(m, v)12. Producto interno de dos vectoresConcepto: Producto escalar complejo donde el primer vector se conjuga ($\langle u, v \rangle = u^\dagger v$). Se implementa usando np.vdot().Fórmula: $\langle u, v \rangle = \sum_{i} \overline{u_i} \cdot v_i$Función: producto_interno(v1, v2)13. Norma de un vectorConcepto: Mide la longitud o magnitud del vector en el espacio complejo $\mathbb{C}^n$.Fórmula: $\Vert{}v\Vert{} = \sqrt{\langle v, v \rangle} = \sqrt{\sum_i \vert{}v_i\vert{}^2}$Función: norma_vector(v)14. Distancia entre dos vectoresConcepto: Calcula la norma de la diferencia entre dos vectores.Fórmula: $d(u, v) = \Vert{}u - v\Vert{}$Función: distancia_vectores(v1, v2)15. Valores y vectores propios de una matrizConcepto: Calcula los escalares $\lambda$ y vectores $v \neq 0$ que satisfacen la ecuación $A v = \lambda v$.Función: valores_vectores_propios(m)16. Revisar si una matriz es unitariaConcepto: Comprueba si la inversa de una matriz es igual a su adjunta ($U^\dagger U = I$). Se evalúa numéricamente con np.allclose().Función: es_unitaria(m)17. Revisar si una matriz es HermitianaConcepto: Verifica si una matriz es igual a su propia transpuesta conjugada ($A = A^\dagger$). Se evalúa con np.allclose().Función: es_hermitiana(m)18. Producto tensor de dos matrices/vectoresConcepto: Construye el producto de Kronecker de dos matrices o vectores ($A \otimes B$).Función: producto_tensor(a, b)Buenas Practicas y Criterios NumericosEncapsulamiento Modular: Cada cálculo está delimitado en su propia función pura, evitando variables globales dispersas.Comparación por Tolerancia: Para las comprobaciones de matrices hermitianas y unitarias no se emplea el operador de igualdad estricta ==. Se utiliza np.allclose(), evitando falsos negativos por imprecisiones en coma flotante (complex128).Producto Interno Complejo: Se hace uso explícito de np.vdot(), garantizando que el primer argumento aplique la conjugada compleja según la convención matemática y de la física cuántica.Entrada Dinamica de DatosEl programa incluye funciones helper (pedir_vector, pedir_matriz, pedir_escalar) que permiten al usuario o evaluador ingresar vectores, matrices o escalares interactiva y dinámicamente mediante la consola estándar (input()).Formatos aceptados:Escalares o Elementos Complejos: 1+2j, 3-1j, 4j, 5Vectores o Filas de Matriz: Elementos separados por comas, por ejemplo: 1+2j, 3-1jEjemplo de EjecucionAl ejecutar la celda o script en Jupyter Notebook, la consola solicitará la entrada interactiva:
