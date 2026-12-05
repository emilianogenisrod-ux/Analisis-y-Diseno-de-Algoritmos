# Examen parcial de Análisis y Diseño de Algoritmos B

**Parte 2. Uso de IA**

Instituto Politécnico Nacional  
Escuela Superior de Cómputo

Nombre: Emiliano Genis Rodriguez  
Boleta: 2026630467

---

## 1. Par de puntos más cercanos (60 puntos)

### a) Implementación

El algoritmo parte los puntos en dos mitades según su posición en x. En cada mitad busca el par más cercano y se queda con la menor de esas dos distancias. Después revisa la franja del centro, porque el par más cercano puede quedar con un punto de cada lado.

Las listas de cada mitad ya van ordenadas por y, y al regresar solo se juntan. Así no se vuelve a ordenar toda la franja en cada nivel.

Lenguaje: Python.

```python
import math

def distancia(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1])

def par_mas_cercano(puntos):
    px = sorted(puntos, key=lambda p: (p[0], p[1]))

    def resolver(px):
        n = len(px)
        if n <= 3:
            mejor = float("inf")
            par = None
            for i in range(n):
                for j in range(i + 1, n):
                    d = distancia(px[i], px[j])
                    if d < mejor:
                        mejor = d
                        par = (px[i], px[j])
            py = sorted(px, key=lambda p: (p[1], p[0]))
            return mejor, par, py

        mitad = n // 2
        x_medio = px[mitad][0]
        d_izq, par_izq, py_izq = resolver(px[:mitad])
        d_der, par_der, py_der = resolver(px[mitad:])

        if d_izq <= d_der:
            d, par = d_izq, par_izq
        else:
            d, par = d_der, par_der

        # Juntar las dos listas que ya vienen ordenadas por y
        py = []
        i = j = 0
        while i < len(py_izq) and j < len(py_der):
            if (py_izq[i][1], py_izq[i][0]) <= (py_der[j][1], py_der[j][0]):
                py.append(py_izq[i])
                i += 1
            else:
                py.append(py_der[j])
                j += 1
        py.extend(py_izq[i:])
        py.extend(py_der[j:])

        franja = [p for p in py if abs(p[0] - x_medio) < d]
        for a in range(len(franja)):
            b = a + 1
            while b < len(franja) and (franja[b][1] - franja[a][1]) < d:
                dd = distancia(franja[a], franja[b])
                if dd < d:
                    d = dd
                    par = (franja[a], franja[b])
                b += 1
        return d, par, py

    d, par, _ = resolver(px)
    return d, par


dataset = [
    ("A", 0.0, 0.0),
    ("B", 1.0, 3.0),
    ("C", 2.0, 1.0),
    ("D", 3.5, 4.0),
    ("E", 4.0, 0.5),
    ("P", 4.8, 2.0),
    ("Q", 5.3, 2.2),
    ("F", 6.0, 5.0),
    ("G", 7.5, 1.0),
    ("H", 8.0, 3.5),
    ("I", 9.0, 0.0),
    ("J", 10.0, 4.0),
]

puntos = [(x, y) for _, x, y in dataset]
nombres = {(x, y): nombre for nombre, x, y in dataset}
d, par = par_mas_cercano(puntos)
print(nombres[par[0]], par[0], nombres[par[1]], par[1], d)
```

**Dataset de prueba**

Los puntos están repartidos de izquierda a derecha. P y Q quedan uno de cada lado de la división del medio y están más juntos que el resto. Así se prueba que el algoritmo no solo mira dentro de cada mitad, sino también la franja.

| Punto | x | y |
| --- | --- | --- |
| A | 0.0 | 0.0 |
| B | 1.0 | 3.0 |
| C | 2.0 | 1.0 |
| D | 3.5 | 4.0 |
| E | 4.0 | 0.5 |
| P | 4.8 | 2.0 |
| Q | 5.3 | 2.2 |
| F | 6.0 | 5.0 |
| G | 7.5 | 1.0 |
| H | 8.0 | 3.5 |
| I | 9.0 | 0.0 |
| J | 10.0 | 4.0 |

**Resultado**

Par más cercano: **P (4.8, 2.0)** y **Q (5.3, 2.2)**.

Distancia:

- diferencia en x: 5.3 − 4.8 = 0.5
- diferencia en y: 2.2 − 2.0 = 0.2
- d = √(0.5² + 0.2²) = √(0.25 + 0.04) = √0.29 ≈ **0.539**

La misma corrida con fuerza bruta (comparar todos contra todos) devolvió el mismo par y la misma distancia.

---

### b) Por qué cambia el orden

La recurrencia del algoritmo es:

T(n) = 2T(n/2) + f(n)

El 2T(n/2) es partir en dos mitades. f(n) es el trabajo extra de cada llamada, fuera de la recursión. El tamaño se parte a la mitad unas log n veces, así que hay cerca de log n niveles. En cada nivel, entre todas las mitades, se tocan unos n puntos.

**Si se reordena la franja por y en cada nivel.** Ordenar esos puntos cuesta del orden de n log n. Ese costo es f(n). Como se paga en cada nivel, el log n de ordenar se multiplica por el log n de los niveles y el total queda del orden de **n (log n)²**, que es lo mismo que O(n log² n).

**Si el orden por y se conserva.** Cada mitad regresa su lista ya ordenada por y y solo se mezclan, como en merge sort. Mezclar dos listas ordenadas recorre cada punto una vez, así que f(n) baja a n. Con n de trabajo por nivel y log n niveles, el total queda del orden de **n log n**.

La diferencia no está en cómo se parte el problema. Está en f(n): ordenar mete un log n de más en cada nivel, y juntar listas ya ordenadas no.

---

### c) Experimento

Se usó la versión que mantiene el orden por y. Se generaron 8000 puntos al azar en un cuadrado y se midió la misma función con los primeros 250, 500, 1000, 2000, 4000 y 8000. Cada tiempo es el promedio de varias corridas. También se contaron las comparaciones internas (casos chicos, mezcla de las listas y revisiones de la franja).

Con n = 250 se comparó contra fuerza bruta y coincidió la distancia.

| n | Tiempo (ms) | Operaciones | Operaciones / (n log₂ n) |
| --- | ---: | ---: | ---: |
| 250 | 1.19 | 1831 | 0.92 |
| 500 | 2.53 | 4157 | 0.93 |
| 1000 | 5.74 | 9330 | 0.94 |
| 2000 | 12.27 | 20690 | 0.94 |
| 4000 | 27.77 | 45451 | 0.95 |
| 8000 | 68.50 | 98833 | 0.95 |

De 250 a 8000 el tamaño crece 32 veces. El tiempo pasó de 1.19 ms a 68.50 ms, unas 58 veces. Si el costo fuera n², el tiempo tendría que crecer cerca de 32² = 1024 veces, y no pasó eso.

La columna de operaciones / (n log₂ n) se queda casi quieta, entre 0.92 y 0.95. Si el crecimiento fuera n log² n o n², ese cociente iría subiendo. Como se mantiene, lo que se observó sí cuadra con O(n log n).

---

## 2. Error en la respuesta de la IA (40 puntos)

Respuesta de la IA:

> Para dar cambio con monedas {1, 5, 12, 25}, el algoritmo voraz toma siempre la moneda más grande posible, lo que garantiza el mínimo número de monedas. Para C = 15: toma 12, luego 1, 1, 1 → 4 monedas, que es óptimo.

El error está en las dos afirmaciones: que el voraz garantiza el mínimo con esas monedas, y que 4 es lo mejor para 15.

Con C = 15 el voraz sí hace lo que dice la IA:

- 12, porque 25 ya no cabe
- faltan 3, y ni 12 ni 5 caben
- tres monedas de 1
- total: **4 monedas**

Pero hay otra forma:

- 5 + 5 + 5 = 15
- total: **3 monedas**

Tres es menor que cuatro, así que 4 no es óptimo. El voraz se queda con la moneda de 12 y ya no puede usar los 5, que en este caso convienen más.

Eso pasa porque el conjunto {1, 5, 12, 25} no es de los que el voraz siempre resuelve bien. Con monedas como 1, 5, 10 y 25 suele funcionar, pero al meter el 12 esa garantía se pierde. Tomar siempre la más grande no asegura el menor número de monedas.
