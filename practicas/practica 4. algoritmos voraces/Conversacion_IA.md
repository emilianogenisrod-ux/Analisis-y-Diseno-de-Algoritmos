# Conversación con IA — Práctica 4 (Algoritmos voraces / Huffman)

**Nombre:** Emiliano Genis Rodriguez  
**Boleta:** 2026630467  
**Herramienta:** Cursor / asistente de código  
**Fecha:** noviembre 2026

> Esta es la conversación usada para la Fase 2 del PDF. Se deja completa porque el examen/práctica pide adjuntarla.

---

## Turno 1 — Prompt ingenuo (trampa de cadenas de texto)

**Yo:**

Escribe una función en C++ que recorra el archivo de entrada, sustituya cada carácter por su código de Huffman devuelto como std::string (ejemplo: "01011"), concatene todas las cadenas en un gran string de texto y luego lo guarde en disco. Muestra el código completo.

**IA:**

Te dejo una versión directa. Va leyendo el archivo, busca el código de cada carácter en un mapa y va armando un string grande con ceros y unos en texto. Al final lo escribe a disco.

```cpp
#include <fstream>
#include <string>
#include <unordered_map>

void compress_file_naive(
    const std::string& input_path,
    const std::string& output_path,
    const std::unordered_map<char, std::string>& codes
) {
    std::ifstream in(input_path, std::ios::binary);
    std::string bits = "";
    char ch;
    while (in.get(ch)) {
        bits = bits + codes.at(ch); // ejemplo: "01011"
    }
    std::ofstream out(output_path, std::ios::binary);
    out << bits;
}
```

Así cada letra se cambia por su código y todo queda en un solo string.

**Yo (auditoría, con mis palabras):**

Esto no comprime. Al contrario, crece.

- En un `std::string`, cada `'0'` o `'1'` ocupa 1 byte, no 1 bit.
- Entonces si Huffman debía guardar 5 bits, esta versión guarda 5 bytes.
- Multiplica el tamaño por 8 respecto al flujo real de bits.
- Además, hacer `bits = bits + code` una y otra vez puede copiar todo el string muchas veces y se pone lento en archivos grandes.

Ejemplo rápido: si el código Huffman total son 133 bits, esto guarda 133 caracteres = 133 bytes. El original del mensaje de la Fase 1 tiene 36 bytes, así que la “compresión” queda más grande que el archivo.

---

## Turno 2 — Contra-prompt: BitWriter / BitReader

**Yo:**

Esa solución no sirve porque guarda los bits como texto y no comprime. Quiero una clase BitWriter y otra BitReader en C++. Deben empaquetar bits reales en un buffer de uint8_t usando desplazamientos << >> y máscaras & |. También quiero que el compresor use eso, no un string de "0" y "1".

**IA:**

Correcto. Aquí va el empaquetado real:

```cpp
class BitWriter {
    std::vector<uint8_t> buffer;
    uint8_t current = 0;
    int count = 0; // bits ya puestos en current
public:
    void writeBit(int bit) {
        current = (current << 1) | (bit & 1);
        count++;
        if (count == 8) {
            buffer.push_back(current);
            current = 0;
            count = 0;
        }
    }
    void flush() {
        if (count > 0) {
            current <<= (8 - count); // relleno a la derecha
            buffer.push_back(current);
            current = 0;
            count = 0;
        }
    }
    const std::vector<uint8_t>& data() const { return buffer; }
};

class BitReader {
    const std::vector<uint8_t>& buffer;
    size_t index = 0;
    int count = 0;
    uint8_t current = 0;
public:
    explicit BitReader(const std::vector<uint8_t>& b) : buffer(b) {}
    int readBit() {
        if (count == 0) {
            if (index >= buffer.size()) return -1;
            current = buffer[index++];
            count = 8;
        }
        int bit = (current >> 7) & 1;
        current <<= 1;
        count--;
        return bit;
    }
};
```

Con esto, 8 bits lógicos caben en 1 byte real.

**Yo:**

Bien. Eso sí empaqueta. Lo voy a integrar en `huffman.cpp` junto con el árbol.

---

## Turno 3 — Bug del último byte (padding)

**Yo:**

Al empaquetar bits en bytes de 8, casi nunca el total es múltiplo exacto de 8. Si sobran 3 bits útiles, se rellenan 5 con ceros. Cuando la IA decodifica, ¿no va a inventar caracteres basura al final por esos ceros?

Dame la rutina de decodificación y dime si falla con el padding.

**IA:**

Sí puede fallar. Si el decodificador sigue leyendo hasta acabar el archivo, los ceros de relleno se pueden interpretar como caminos del árbol y sacar letras que no existían.

Una rutina ingenua sería:

```cpp
// peligroso: sigue hasta que se acaben los bytes
while (hayBits) {
    bajar por el árbol con cada bit;
    si llega a hoja, emitir carácter y volver a la raíz;
}
```

Eso no sabe cuántos bits del último byte son válidos.

**Yo:**

Oblígalo a corregirlo. Usa una de estas dos:

1. Guardar en la cabecera cuántos bits válidos tiene el último byte, o  
2. Guardar el número total de caracteres originales (uint64_t).

Prefiero las dos, por seguridad.

**IA:**

Queda así la cabecera:

- `uint64_t original_size` → cuántos caracteres había
- `uint8_t valid_last_bits` → bits útiles del último byte (1 a 8)

Al descomprimir:

```cpp
uint64_t escritos = 0;
while (escritos < original_size) {
    leer un bit;
    bajar en el árbol;
    si es hoja:
        escribir carácter;
        escritos++;
        volver a la raíz;
}
```

Así, aunque el último byte tenga ceros de relleno, el programa se detiene cuando ya recuperó exactamente `original_size` caracteres. No inventa basura al final.

**Yo:**

Perfecto. Eso cierra el padding trap. También lo dejé en `huffman.cpp`.

---

## Turno 4 — Benchmarks

**Yo:**

Necesito comprobar el compresor con 3 casos:

A) Un archivo de texto con mucha repetición (código fuente o texto largo).  
B) Un archivo ya comprimido (.zip, .jpg o .mp4).  
C) Un archivo extremo con muchas letras 'A' repetidas.

Quiero el ratio BytesComprimidos / BytesOriginales × 100%, y que no se caiga en el caso de un solo símbolo.

**IA:**

A) En texto con repetición, Huffman suele bajar el tamaño. El ratio queda por debajo de 100%.  
B) En .zip / .jpg / .mp4 la entropía ya está cerca de 8 bits/byte. Huffman casi no encuentra patrones y el archivo puede crecer por la cabecera del árbol. Ratio > 100%.  
C) Si el archivo es solo 'A', el alfabeto tiene 1 símbolo. Hay que cuidar el árbol: si no se crea un hijo dummy o un caso especial, el programa puede fallar o no saber qué bit emitir. En la implementación se fuerza un nodo interno con un solo hijo para ese caso.

**Yo:**

Corrí esas pruebas con el programa. Resumen:

| Caso | Qué pasó |
| --- | --- |
| A. Texto / código | Comprime. Ratio menor a 100%. |
| B. Archivo ya comprimido | Casi no baja, a veces crece por la cabecera. Cuadra con H(X) ≈ 8. |
| C. Solo letras 'A' | Con el caso borde del árbol, no se cuelga ni divide entre cero. |

---

## Turno 5 — Ajustes finales del código

**Yo:**

Junta todo en un solo `huffman.cpp`:

- construir árbol
- BitWriter / BitReader
- cabecera con tamaño original y bits válidos del último byte
- serializar el árbol
- benchmarks A, B y C
- caso de un solo símbolo

**IA:**

Listo. La estructura queda:

1. Contar frecuencias  
2. Armar el árbol (min-heap)  
3. Generar códigos  
4. Escribir cabecera + árbol + bits empaquetados  
5. Leer cabecera + árbol + bits y recuperar exactamente `original_size` caracteres  

**Yo:**

Con eso cierro la Fase 2. La Fase 1 la resolví sin IA (frecuencias, entropía, árbol, códigos y desigualdad de Shannon del mensaje ABRACADABRA_ALGORITMO_AVANZADO_ESCOM).

---

## Conclusión corta de la conversación

1. Guardar Huffman como texto `"01011"` no comprime; multiplica el tamaño.  
2. Hay que empaquetar bits reales con BitWriter/BitReader.  
3. El padding del último byte se controla guardando el tamaño original (y/o los bits válidos).  
4. En archivos ya comprimidos Huffman no ayuda mucho.  
5. El caso de un solo símbolo se tiene que tratar aparte para que no falle el árbol.
