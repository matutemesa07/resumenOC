##  1. Pilares del Modelo

- **Memoria Única:** Los datos y las instrucciones se guardan en el mismo espacio de memoria (no hay memorias separadas para cada uno).
- **Codificación Binaria:** Toda la información se representa mediante 0 y 1.
- **Ejecución Secuencial:** Las instrucciones se procesan una tras otra, controladas por un contador de programa.
## La estructura básica: 
1) ==Memoria Principal (MP)
2) ==La Unidad de Procesamiento Central (CPU) 
3) ==Sistema de Entrada/Salida (UE/S) Unidad de Interconexión Buses (UB)
![[Pasted image 20260418112429.png]]

## Memoria Principal
==Es un espacio de almacenamiento lineal donde residen tanto los datos como las instrucciones (el concepto de "programa almacenado").==
• Es una dispositivo electrónico de almacenamiento. Se divide en celdas, cada celda tiene asociada una dirección para identificarla. 
• El elemento mínimo de almacenamiento es el bit.
• Todas las celdas son del mismo tamaño 8 bits y una vez seleccionada se emplean para almacenar datos o instrucciones.

### Sistema de Entrada /Salida
Realiza las transferencias de información con las unidades exteriores denominadas periféricos.
La Unidad de Interconexión de Buses cumple la función de transportar información entre las unidades del Sistema.
Por el tipo de información, podrían clasificarse en:
- Bus de Datos: 
     Transporta la información (instrucciones o números). Es **bidireccional**, ya que los datos fluyen hacia y desde la CPU. Su ancho (ej.: 64 bits) determina la **palabra** de la máquina.
     
- Bus de Direcciones: 
     Transporta la ubicación (la dirección de memoria) donde se quiere leer o escribir. Es **unidireccional** (la CPU dice a qué dirección ir).
     - **Capacidad máx. de direccionamiento:** Si el bus tiene $n$ líneas, puede direccionar $2^n$ celdas de memoria.
     - **Relación:** Un bus de 32 bits permite acceder a $2^{32}$ (4GB) de RAM.
    
- Bus de Control:
     Transporta señales de estado y órdenes (ejemplo: la señal de "Lectura" o "Escritura", o señales de reloj para sincronizar).

En las arquitecturas se usan distintas vías físicas que interconectan los componentes y transportan datos El uso de múltiples buses incrementa significativamente el rendimiento al permitir transferencias paralelas simultáneas, atenuando cuellos de botella y eficientizando el rendimiento, la cantidad de ciclos de reloj necesarios por instrucción .
![[Pasted image 20260418115201.png]]

### **¿Deben ser iguales el de datos y el de direcciones?** 
**No**. Son independientes. El de datos depende de la potencia de procesamiento (tamaño de palabra), y el de direcciones de cuánta memoria RAM puede soportar el sistema.
La relacion que hay es que el bus de direcciones indica donde se necesita acceder o almacenar un dato, mientras que el bus de datos es el medio por el cual el dato se transfiere el destino o se recibe desde el origen.
La CPU usa ambos buses en conjunto para realizar operaciones de lectura y escritura, a través del bus de direcciones la CPU envía la dirección de la ubicación de memoria deseada, una vez que la dirección fue identificada, la CPU usa el bus de datos para enviar o recibir el dato de esa dirección.
## Unidad Central de Procesos CPU
Controla las operaciones de los componentes y realiza funciones de procesamiento y transferencia de datos.
- ALU – Logic Aritmetic Unit 
- Registros 
- Unidad de control

### ==ALU- Logic Aritmetic Unit==
Unidad aritmético-lógica: circuito digital que permite realizar operaciones aritméticas y lógicas. Los operandos de las instrucciones se presentan a la ALU contenidos en registros.
-Los resultados de la ALU suelen depositarse en un registro especial llamado **Acumulador**.

### [[4 Registros]]

### ==Unidad de Control==
La Unidad de Control se asegura de que las instrucciones sean decodificadas y ejecutadas correctamente y que los datos sean movidos desde, hacia y cuando sea necesario.
Una instrucción es una orden de procesamiento de información, por lo que su ejecución obliga a realizar una temporización.

## ¿Cómo funciona el llamado Ciclo de instrucción de Von Neumann?

1) Traer de memoria la siguiente instrucción 
2) Decodificarla e incrementar el registro PC 
3) Si usa un parámetro en memoria calcular la ubicación y obtenerlo. 
4) Ejecutar la instrucción. 
5) Almacenar el resultado. 
6) Volver a 1

## Camino de datos (Datapath)

Es donde la CPU manipula y transforma datos, ejecutando operaciones aritmético-lógicas y transfiriendo información entre registros y la ALU. Los componentes que intervienen incluyen a la ALU, registros (banco de registros), buses internos, etc.

![[Pasted image 20260419115334.png|358]]



## Cuello de botella de Von Neumann

El cuello de botella de Von Neumann se refiere a la limitación en la velocidad de transferencia de datos entre la CPU y la memoria principal, ya que ambos comparten un solo canal para instrucciones y datos, esta limitación genera una espera cuando la CPU necesita datos rápidamente y estos no pueden ser proporcionados con la misma velocidad.

### ¿Como se puede evitar?
Esto no se puede evitar completamente pero si se puede atenuar con varias técnicas:
- Implementar Memoria Cache.
- Los Pipelines.
- El prefetch.

#### Pipelines
Es una técnica de diseño en las CPU modernas, permite procesar múltiples instrucciones al mismo tiempo, dividiendo el ciclo de ejecución en varias etapas, cada una esta dedicada a una parte especifica del proceso de instrucción (por ejemplo, búsqueda decodificación, ejecución, almacenamiento)

![[Pasted image 20260419120629.png|410]]

- Los bloques funcionales trabajan en paralelo operando en forma simultánea pero cada uno en una instrucción diferente. 
- El pipeline no reduce el tiempo de ejecución de cada instrucción individual, sino que al aplicarse en paralelo al flujo de instrucciones, incrementa el número de instrucciones completadas por unidad de tiempo. Este concepto es el conocido como Paralelismo a Nivel de instrucciones ILP ( Instruction Level Paralelism)

## Taxonomía de Flynn
### Clasifico según flujo de datos e instrucciones
- Esta taxonomía de las arquitecturas está basada en la clasificación atendiendo al flujo de datos e instrucciones en un sistema. Un flujo de instrucciones es el conjunto de instrucciones secuenciales que son ejecutadas por un único procesador, y un flujo de datos es el flujo secuencial de datos requeridos por el flujo de instrucciones

### Clasifico según su de arquitectura –Breve descripción y uso

![[Pasted image 20260419121400.png|430]]

- SISD (Single Instruction, Single Data ) Flujo único de instrucciones y flujo único de datos--Computadoras con un solo procesador.
- SIMD (Single Instruction, Multiple Data) Una única instrucción es aplicada sobre diferentes datos al mismo tiempo.--Procesadores vectoriales 
- MISD (Multiple Instruction, Single Data) Varias instrucciones actúan sobre el mismo y único bloque de datos.--Ejecución fuera de orden 
- MIMD (Multiple Instruction, Multiple Data) Máquinas con varias unidades procesadoras que pueden realizar múltiples instrucciones sobre datos diferentes de forma simultánea potencialmente ofrecen una mayor eficiencia en la ejecución concurrente o paralela. --Multiprocesadores, multicomputadoras.
