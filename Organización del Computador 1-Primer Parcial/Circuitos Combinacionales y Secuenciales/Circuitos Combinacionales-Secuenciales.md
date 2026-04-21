## **Circuito Combinacional:** 
Es un circuito lógico digital en el cual las decisiones lógicas se toman exclusivamente en base a las combinaciones de las entradas. En este tipo de circuitos sus salidas dependen exclusivamente de sus entradas actuales. No tienen memoria ni noción del tiempo.

## **Circuito Secuencial:** 
Es un circuito que contiene elementos de memoria, por lo que sus salidas dependen tanto de las entradas actuales como de los valores almacenados previamente (su estado anterior).
Se clasifican en:
- ASÍNCRONOS: cambian en cualquier momento en que cambien las entradas.
- SÍNCRONOS: cambian en el momento que lo ordene la señal de un clock Los síncronos pueden ser disparados por el nivel activo de la señal de reloj, se los llama LATCH O ser disparados en la transición de la señal o flanco, se los llama FLIP FLOP.
Un circuito formado por un par de inversores acoplados es una estructura básica de circuito lógico llamado latch o cerrojo. Sin ninguna intervención externa el latch puede permanecer indefinidamente en uno de los dos posibles estados.
![[Pasted image 20260419141542.png]]

**Diferencia principal:** La diferencia fundamental es la memoria. Los combinacionales reaccionan inmediatamente a los cambios en la entrada, mientras que los secuenciales "recuerdan" eventos pasados y cambian su estado de forma controlada (generalmente mediante un reloj).

## Circuito Semisumador
Circuito que suma dos bits de entrada ($A$ y $B$) y produce un bit de suma y un bit de acarreo.

- **Uso:** Sirve para sumar los bits de menor orden (los de la extrema derecha) en una operación aritmética, ya que no contempla un acarreo de entrada previo.
![[Pasted image 20260419140958.png|355]]

## **Sumador Completo (Full-Adder):**
Circuito construido a partir de dos semisumadores que suma tres bits: los dos operandos y un acarreo de entrada proveniente de una posición anterior.

- **Uso:** Es esencial para sumar palabras de varios bits, ya que se pueden conectar en cadena para procesar los acarreos de las posiciones intermedias.
 ![[Pasted image 20260419141044.png|352]]

## **Multiplexor:**
Circuito que tiene $2^n$ entradas de datos, $n$ líneas de control y una sola salida. Las líneas de control actúan como un selector para decidir qué entrada pasa a la salida.
   - Es un selector de datos, selecciona una de varias líneas de entrada que, mediante otras líneas de selección, determina cuál de las entradas se conecta a la salida. 
   - Podemos implementar funciones booleanas por medio de multiplexores.
   
![[Pasted image 20260419141605.png]] ![[Pasted image 20260419141620.png]]

## **Decodificador:**
Circuito que toma un número de $n$ bits como entrada y lo usa para activar una y solo una de sus $2^n$ líneas de salida.
- **Uso:** Se utiliza principalmente para la selección de chips de memoria o módulos de entrada/salida a partir de una dirección específica.
- La salida activada corresponde al número binario codificado en la entrada.
Podemos considerar al decodificador como un generador de minitérminos, donde cada salida es un minitérmino distinto. A veces se introduce una línea de habilitación que fuerza todas las salidas a 0, cuando se le aplica un 0 en la entrada

![[Pasted image 20260419141800.png]]

## ¿La computadora es solo combinacional?

**Totalmente falso.** Una computadora no podría existir únicamente con circuitos combinacionales. El concepto mismo de "computadora digital de programa almacenado" requiere indispensablemente de la memoria para guardar tanto las instrucciones como los datos. La CPU necesita circuitos secuenciales (como registros construidos con flip-flops) para retener el estado de las variables, el contador de programa y los resultados de la Unidad Aritmética Lógica (ALU)

## De la Tabla de Verdad al Sumador

Tiene tres entradas ($A$, $B$, $Acarreo_{in}$) y dos salidas ($Suma$, $Acarreo_{out}$).

- La $Suma$ se obtiene aplicando la operación XOR a las tres entradas.
    
- El $Acarreo_{out}$ es $1$ si la mayoría de las entradas (dos o más) son $1$. Se construye uniendo dos semisumadores y pasando sus posibles acarreos por una compuerta OR.
## **Latches y Flip-Flops**

Ambos son circuitos secuenciales que sirven para almacenar un bit de información, pero operan de manera distinta respecto al tiempo:

- **Latch:** Es un circuito básico con memoria que "recuerda" valores de entrada. Un latch se dispara por **nivel**. Esto significa que, si tiene un reloj o señal de habilitación, el estado del latch puede cambiar continuamente mientras la señal de reloj se mantenga en un nivel alto ($1$).

- **Flip-Flop:** Es una variante que se dispara por **flanco**. Las transiciones de estado no ocurren mientras el reloj está en $1$, sino en el instante exacto en que la señal del reloj hace la transición de $0$ a $1$ (flanco ascendente) o de $1$ a $0$ (flanco descendente).

**Diferencia principal:** Radica en la sincronización. El latch es transparente y sensible al nivel (deja pasar los datos mientras el reloj está activo), mientras que el flip-flop solo captura y almacena el dato en la fracción de segundo que dura el borde de la señal del reloj, permitiendo una sincronización mucho más estricta.

## Latch S-R

El latch S-R (Set-Reset) puede ser construido mediante puertas NOR o NAND. Con puertas NOR el latch responde a entradas activas en ALTA. Con puertas NAND responde a entradas activas en BAJA.
        
![[Pasted image 20260419142025.png]]  ![[Pasted image 20260419142043.png]]