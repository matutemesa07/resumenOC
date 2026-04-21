Word es una unidad básica de datos que una computadora puede procesar y manejar de una sola vez, su tamaño depende de la arquitectura del procesador y puede variar, siento típicos los tamaños de 16, 32 o 64 bits. 
1. Tamaño: El tamaño de la word afecta la cantidad máxima de datos que el procesador puede manipular en una sola operación. 
2. La word influye como se direcciona y organiza la memoria, ya que cada dirección de memoria suele corresponder a una word o una fracción de ella (como en el caso de los bytes). 
3. Determina la velocidad de procesamiento, ya que procesadores con words más grandes pueden manejar datos de mayor tamaño en menos ciclos. 
**USOS**: La word se usa como medida para el ancho de registros, tamaños de buses y capacidad de procesamiento de la CPU. La ALU, por ejemplo, procesa datos en bloques de una word, lo que facilita operaciones aritméticas y lógicas en grandes conjuntos de datos.

## Relacion entre [[4 Registros]] y Palabras
 La relación principal es que, en casi todos los diseños de CPU, **los registros internos tienen exactamente el tamaño de una palabra de la máquina**.
 - **Si la computadora es de 32 bits:** Sus registros (como el PC, el Acumulador o los registros de uso general) miden 32 bits. Por lo tanto, su "palabra" es de 32 bits.
 - **Si la computadora es de 64 bits:** Sus registros son de 64 bits y su "palabra" es de 64 bits.

### Ordenamiento de las palabras en los registros (Endianness)

Como una palabra suele estar compuesta por varios bytes (por ejemplo, una palabra de 32 bits son 4 bytes), surge el problema de cómo se guardan esos bytes en la memoria y cómo se cargan en los registros. Aquí es donde entran los conceptos que mencionaste antes: 
- **Big Endian:** El byte "más pesado" (significativo) se guarda en la dirección más baja. Es como escribimos nosotros los números (el 100 tiene el '1' al principio.
- **Little Endian:** El byte "más ligero" (menos significativo) se guarda en la dirección más baja. Es el estándar de los procesadores Intel.