Un registro es un tipo de memoria pequeña, rápida y de tamaño fijo que se encuentra directamente dentro de la CPU, Están diseñados para almacenar temporalmente datos e instrucciones de forma rápida y eficiente. Esto permite que la CPU acceda a ellos mucho más rápido que la memoria cache o la memoria RAM, los registros son esenciales para la ejecución de instrucciones y el procesamiento de datos en el ciclo de ejecución. Se utilizan para:
- **Almacenamiento temporal de datos**: los registros guardan temporalmente los datos que la CPU necesita para ejecutar instrucciones, por ejemplo en una operación aritmética la CPU coloca los operando en registros antes de realizar la operación. 
- **Guardar instrucciones y Direcciones**: Algunos registros almacenan direcciones de memoria que indican donde encontrar las próximas instrucciones o datos necesarios para la ejecución. Otros registros pueden almacenar la propia instrucción que la CPU está a punto de ejecutar.
- **Optimizar la velocidad de Procesamiento**: Al reducir la necesidad de acceder constantemente a la memoria principal, los registros ayudan a acelerar el procesamiento de instrucciones. La CPU puede acceder y manipular los datos en los registros en unos pocos ciclos de reloj, mejorando el rendimiento en general.

### **Tipos de registros:**

1. **De Uso General:** El programador los usa para cualquier dato (ej.: operaciones aritméticas).
    
2. **De Uso Específico (o de Control/Estado):** Tienen una tarea fija.
    
    - **PC (Program Counter):** **No es de uso general**. Su función es almacenar la dirección de memoria de la _próxima_ instrucción a ejecutar.
    - **IR (Instruction Register):** Contiene la instrucción que se está ejecutando actualmente.
    - **MAR y MDR:** Interfaz con la memoria (direcciones y datos respectivamente)
    - **Acumulador**: Almacena el resultado de operaciones aritméticas y lógicas realizadas por la ALU.  
    - **Registro de Pila (SP)**: Apunta a la parte superior de la pila en la memoria, útil para el manejo de llamadas y retornos de funciones.
    - **Registro de Estados (Flags)**: Indica el estado de la CPU después de una operación, por ejemplo si el resultado es cero o negativo.
