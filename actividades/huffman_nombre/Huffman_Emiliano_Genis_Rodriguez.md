# Actividad 29/10/2026: Codificación Huffman de mi nombre

**Nombre:** Emiliano Genis Rodriguez  
**Boleta:** 2026630467

---

## 1. Qué hice

Tomé mi nombre completo, con apellidos, y lo convertí en ceros y unos usando el método Huffman. Conté los espacios como un caracter más, tal como pidió la actividad. En mi nombre no hay acentos, así que no hubo que quitar ninguno.

Mi nombre tiene **24 caracteres** (contando los 2 espacios).

---

## 2. Cómo funciona, en pocas palabras

1. **Contar.** Conté cuántas veces aparece cada letra y el espacio. Por ejemplo, la "i" aparece 4 veces y la "E" solo 1.
2. **Juntar de a dos.** Tomé los dos caracteres que menos aparecen y los uní en un grupo. El grupo suma lo que aparecían sus dos partes.
3. **Repetir.** Seguí juntando los dos grupos más chicos hasta que quedó uno solo, que es el total de 24.
4. **Asignar códigos.** Cada vez que el camino va a la izquierda se escribe un **0** y cada vez que va a la derecha se escribe un **1**. Así cada letra queda con su propio código.

---

## 3. Árbol generado

El árbol se lee de arriba hacia abajo. Un **0** significa ir a la izquierda y un **1** ir a la derecha. Los números entre paréntesis son cuántas veces aparecen esas letras juntas.

```
(24) TODO EL NOMBRE
├── 0 → (8)
│   ├── 0 → (4)
│   │   ├── 0 → (2)
│   │   │   ├── 0 → d
│   │   │   └── 1 → g
│   │   └── 1 → (2)
│   │       ├── 0 → l
│   │       └── 1 → m
│   └── 1 → (4)
│       ├── 0 → (2)
│       │   ├── 0 → r
│       │   └── 1 → s
│       └── 1 → (2)
│           ├── 0 → u
│           └── 1 → z
└── 1 → (16)
    ├── 0 → (8)
    │   ├── 0 → i (4 veces)
    │   └── 1 → (4)
    │       ├── 0 → espacio (2 veces)
    │       └── 1 → e (2 veces)
    └── 1 → (8)
        ├── 0 → (4)
        │   ├── 0 → n (2 veces)
        │   └── 1 → o (2 veces)
        └── 1 → (4)
            ├── 0 → (2)
            │   ├── 0 → E
            │   └── 1 → G
            └── 1 → (2)
                ├── 0 → R
                └── 1 → a
```

---

## 4. Tabla de símbolos, frecuencias y códigos

| Símbolo | Veces que aparece | Código | Bits que ocupa en total |
| :---: | :---: | :---: | :---: |
| i | 4 | 100 | 12 |
| espacio | 2 | 1010 | 8 |
| e | 2 | 1011 | 8 |
| n | 2 | 1100 | 8 |
| o | 2 | 1101 | 8 |
| E | 1 | 11100 | 5 |
| G | 1 | 11101 | 5 |
| R | 1 | 11110 | 5 |
| a | 1 | 11111 | 5 |
| d | 1 | 0000 | 4 |
| g | 1 | 0001 | 4 |
| l | 1 | 0010 | 4 |
| m | 1 | 0011 | 4 |
| r | 1 | 0100 | 4 |
| s | 1 | 0101 | 4 |
| u | 1 | 0110 | 4 |
| z | 1 | 0111 | 4 |

Las letras que aparecen más veces tienen códigos más cortos. Por eso la "i", que aparece 4 veces, tiene un código de solo 3 bits. Las que aparecen una vez tienen códigos de 4 o 5 bits.

---

## 5. Mi nombre en ceros y unos

**Emiliano Genis Rodriguez**

Escrito todo seguido, sin espacios entre grupos:

```
111000011100001010011111110011011010111011011110010001011010111101101000001001000001011010110111
```

Separado en bloques de 8 bits para que se lea mejor:

```
11100001 11000010 10011111 11001101 10101110 11011110
01000101 10101111 01101000 00100100 00010110 10110111
```

---

## 6. Comparación de tamaños

- Si cada caracter se guardara normal, ocupando 8 bits, mi nombre sería de **24 × 8 = 192 bits**.
- Con Huffman ocupa **96 bits**.
- Es decir, quedó a la mitad del tamaño.

---

## 7. Comprobación

Para comprobar, se puede hacer el camino inverso: tomar los bits de dos en dos o de uno en uno, seguir el árbol y anotar la letra cada vez que llegues a una hoja. Si se siguen los códigos de la tabla, se recupera el nombre "Emiliano Genis Rodriguez".
