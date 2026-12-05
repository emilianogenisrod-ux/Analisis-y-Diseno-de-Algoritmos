# Asistencia 09/11/2026

## Problema

Resolver el problema del cambio con programación dinámica.

- Cantidad: C = 6
- Monedas: M = {1, 3, 4}

Se busca el menor número de monedas para formar 6.

---

## Idea

Se arma una tabla `dp[x]` = menor cantidad de monedas para formar la cantidad x.

Al inicio:

- `dp[0] = 0` (para formar 0 no se necesita ninguna moneda)
- `dp[1]` a `dp[6]` empiezan en un número grande (como “imposible”)

Luego, para cada cantidad de 1 a 6, se prueba cada moneda que quepa y se queda con la mejor opción:

`dp[x] = mínimo entre dp[x] y dp[x - moneda] + 1`

---

## Tabla

| Cantidad | Mejor forma | Monedas usadas |
| :---: | --- | :---: |
| 0 | — | 0 |
| 1 | 1 | 1 |
| 2 | 1 + 1 | 2 |
| 3 | 3 | 1 |
| 4 | 4 | 1 |
| 5 | 4 + 1 | 2 |
| 6 | 3 + 3 | 2 |

---

## Cómo se llena el 6

Opciones que se revisan:

- usar 1 → queda 5 → `dp[5] + 1 = 2 + 1 = 3`
- usar 3 → queda 3 → `dp[3] + 1 = 1 + 1 = 2`
- usar 4 → queda 2 → `dp[2] + 1 = 2 + 1 = 3`

La mejor es **2 monedas**: **3 + 3**.

---

## Comparación rápida con el voraz

El voraz toma la moneda más grande que quepa:

- 4
- faltan 2 → 1 + 1
- total: **3 monedas** (4 + 1 + 1)

Con PD sale mejor: **2 monedas** (3 + 3).

En este conjunto de monedas el voraz no da la mejor respuesta.

---

## Respuesta

Para C = 6 y M = {1, 3, 4}, la solución óptima con programación dinámica es **2 monedas**: **3 + 3**.
