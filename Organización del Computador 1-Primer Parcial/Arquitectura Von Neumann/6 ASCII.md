## ASCII (American Standard Code for Information Interchange)

Es el estándar "abuelo". Fue diseñado cuando la memoria era carísima y solo se pensaba en el idioma inglés.
- **Tamaño:** Originalmente de **7 bits**.

- **Capacidad:** $2^7 = 128$ caracteres (del 0 al 127).

- **Qué incluye:** Letras mayúsculas y minúsculas (A-Z, a-z), números (0-9), signos de puntuación básicos y caracteres de control (como el "Enter" o el "Espacio").

- **El problema:** No tiene "ñ", ni tildes, ni caracteres de otros idiomas.

- **Nota técnica:** Aunque es de 7 bits, en la práctica se guarda en **1 byte (8 bits)**, dejando el octavo bit en cero o para control de paridad.

## ASCII Extendido

Para solucionar la falta de tildes y eñes, se decidió usar el octavo bit que sobraba.

- **Tamaño:** **8 bits (1 byte)*
- **Capacidad:** $2^8 = 256$ caracteres.
- **Limitación:** Como solo hay 256 espacios, no alcanzan para todos los idiomas del mundo. Por eso surgieron distintas "páginas de códigos" (ISO-8859-1 para español, otras para cirílico, etc.). Si abrías un archivo con la página equivocada, veías símbolos raros.

## El estándar Unicode (UTF-8 y UTF-16)

Unicode no es un código en sí, sino una "bolsa" enorme donde cada carácter del mundo (incluidos emojis) tiene un número asignado. **UTF-8 y UTF-16** son las formas de _escribir_ esos números en binario.

#### **UTF-8 (El más usado en la Web)**

- **Es de longitud variable:** Puede usar desde 1 hasta 4 bytes.
- **Eficiencia:** Es **el más eficiente para el español**.
    - Si el carácter es inglés (ASCII), usa solo **1 byte**.
    - Si es una "ñ" o una vocal con tilde, usa **2 bytes**.    
- **Ventaja:** Es 100% compatible con ASCII. Un archivo de texto ASCII es, al mismo tiempo, un archivo UTF-8 válido.

#### **UTF-16**

- **Tamaño:** Usa **2 o 4 bytes**. Nunca usa solo 1.
- **Uso:** Se usa mucho internamente en Windows y Java.
- **¿Es solo para chino/árabe?** **No.** Puede representar castellano perfectamente, pero es **ineficiente** para nosotros.
    - _Ejemplo:_ Para escribir la letra "A", UTF-8 usa 1 byte (01000001), mientras que UTF-16 usa 2 bytes (00000000 01000001). Estás desperdiciando el doble de espacio para decir lo mismo.

## ¿Importa cuál uso?

**Sí, y mucho.** Si guardas un archivo en UTF-8 y lo intentas leer con un programa que solo entiende ASCII, las tildes se verán como caracteres extraños (ej: `Ã±` en lugar de `ñ`). Esto es porque el programa intenta leer un solo byte donde hay dos.

**Pregunta de examen típica:** _¿Por qué UTF-8 es preferible a UTF-16 para un texto en español?_

- **Respuesta:** Porque UTF-8 es de longitud variable y utiliza solo 1 byte para la mayoría de los caracteres del alfabeto latino, reservando los 2 bytes solo para caracteres especiales (tildes, eñe). UTF-16, en cambio, utiliza al menos 2 bytes para **cualquier** carácter, duplicando el tamaño del archivo innecesariamente.