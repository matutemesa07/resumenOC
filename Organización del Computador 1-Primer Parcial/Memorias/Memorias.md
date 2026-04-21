## Jerarquia de Memorias

La solución tradicional para almacenar una gran cantidad de datos es organizar las memorias en una jerarquía de cinco niveles básicos. A medida que bajamos por esta pirámide, cambian tres parámetros clave: **el tiempo de acceso se alarga (menor velocidad), la capacidad de almacenamiento aumenta y el costo por bit disminuye**.

La jerarquía se compone de la siguiente manera (desde la cúspide hasta la base):

- **Registros:** Se encuentran dentro de la CPU. Tienen la menor capacidad (unos cuantos bytes), pero operan a la velocidad máxima de la CPU (unos cuantos nanosegundos) y son los más costosos.
- **Caché:** Memoria de alta velocidad, típicamente del orden de unos cuantos kilobytes a megabytes.
- **Memoria principal (RAM):** Capacidad en el orden de megabytes a gigabytes, con tiempos de acceso de decenas de nanosegundos.
- **Disco magnético:** El "caballito de batalla" del almacenamiento permanente. Gran capacidad (gigabytes a terabytes), bajo costo por bit, pero tiempos de acceso lentos (milisegundos).
- **Cinta magnética y Disco óptico (CD/DVD):** Se usan para almacenamiento de archivos y copias de seguridad. Son los más lentos (el acceso se mide en segundos), pero ofrecen la mayor capacidad al menor costo.

### Registros: ¿Qué son y para qué sirven?**

- **¿Qué son?** Son pequeñas memorias de alta velocidad ubicadas físicamente dentro de la CPU, construidas a partir de flip-flops. Constituyen la unidad básica y más rápida de almacenamiento.
- **¿Para qué sirven?** Su función es retener resultados temporales y cierta información de control necesaria para que la CPU ejecute las instrucciones. Por ejemplo, el _contador de programa_ apunta a la siguiente instrucción a ejecutar, y los registros de entrada/salida de la ALU (Unidad Aritmética Lógica) retienen los operandos con los que se está calculando.
## Clasificación de Memorias según su uso y tecnología**

El almacenamiento primario se divide en memorias volátiles (RAM) y no volátiles (ROM y sus variantes). Aquí tienes las características de cada tipo basándonos en su tecnología:

**Memorias de Lectura y Escritura (Volátiles):**

- **RAM (Random Access Memory):** Término general para memorias que pueden leerse y escribirse. Pierden su información si se corta la energía.
- **SRAM (Static RAM):** Construida con circuitos tipo flip-flop. Conserva los datos mientras haya energía, sin necesidad de refresco. Es muy rápida (pocos nanosegundos), por lo que se usa para memorias caché.
- **DRAM (Dynamic RAM):** Construida con un transistor y un diminuto condensador por bit. Como la carga del condensador se fuga, debe "refrescarse" (recargarse) cada pocos milisegundos. Es más lenta que la SRAM (decenas de nanosegundos), pero permite densidades muy altas (más capacidad) y es más barata, por lo que se usa como memoria principal.
    

**Memorias de Sólo Lectura (No Volátiles):**

- **ROM (Read-Only Memory):** Los datos se insertan durante su fabricación (usando máscaras). No pueden modificarse ni borrarse. Son baratas en producciones masivas y se usan en electrodomésticos o juguetes.
- **PROM (Programmable ROM):** Puede programarse (una sola vez) en el campo quemando diminutos fusibles, lo que elimina la espera de fabricación de una ROM.
- **EPROM (Erasable PROM):** Puede borrarse exponiendo el chip a luz ultravioleta fuerte durante unos 15 minutos, y luego reprogramarse. Muy útil para el desarrollo de prototipos.
- **EEPROM (Electrically Erasable PROM):** Puede borrarse y reprogramarse aplicando pulsos eléctricos, sin necesidad de retirar el chip del circuito. Su desventaja es que es lenta y solo se puede borrar por bytes, no el chip completo a la vez.
- **Flash:** Similar a la EEPROM, se borra y reescribe eléctricamente sin sacarla del circuito, pero lo hace por bloques en lugar de byte por byte. Se usa como medio de almacenamiento (ej. cámaras digitales), pero se desgasta tras unos 10,000 borrados.
## Memoria Caché y el Principio de Localidad

**¿Qué es y qué características tiene?** La caché es una memoria pequeña y muy rápida (generalmente construida con tecnología SRAM) que se sitúa lógicamente entre la CPU y la memoria principal (DRAM). Se divide en bloques de tamaño fijo llamados "líneas de caché". Su función es retener las palabras de memoria más comúnmente usadas para evitar los lentos accesos a la memoria principal.

### **Relación con el Principio de Localidad:**
El éxito de la caché depende del **principio de localidad**, el cual establece que las referencias a la memoria en un periodo corto tienden a usar solo una fracción pequeña del total de la memoria.

- **Localidad Espacial:** Si se hace referencia a la dirección $A$, es muy probable que pronto se haga referencia a direcciones cercanas a $A$ (ej. las instrucciones se ejecutan secuencialmente o se recorren matrices). Por esto, la caché no trae palabras individuales de la RAM, sino líneas de caché enteras.
- **Localidad Temporal:** Si se accede a una palabra, es probable que se vuelva a acceder pronto. Casi todo el tiempo de ejecución de los programas se invierte en ciclos (loops) donde un grupo limitado de instrucciones y variables se usan una y otra vez. Al mantener estos datos en la caché, la CPU los encuentra rápidamente.

### **¿Por qué hace al sistema más eficiente y qué problema soluciona?** 
Históricamente, las CPU siempre han sido más rápidas que las memorias principales, y con el avance tecnológico, la CPU aumenta su velocidad mucho más rápido que la RAM. El problema es que **la CPU pierde tiempo ("muere de inanición") esperando a que la memoria lenta le entregue los datos**.

La memoria caché atenúa este cuello de botella. Los ingenieros combinan una pequeña cantidad de memoria rápida (caché) con una gran cantidad de memoria lenta (RAM principal). Si el sistema logra satisfacer la mayoría de las peticiones de la CPU desde la caché (alta tasa de aciertos), **se obtiene un sistema que ofrece la velocidad de la memoria rápida casi todo el tiempo, pero con la gran capacidad y bajo costo de la memoria lenta**