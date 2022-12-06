# PingPong
## Integrantes:

- Damian Feigelmuller
   - damian.feigelmuller@mi.unc.edu.ar

- Cristian Ariel Muñoz
   - cristian.munoz@mi.unc.edu.ar

- Santiago Torres
   - santitorres460@mi.unc.edu.ar

- Santiago Troiano
   - stroiano@mi.unc.edu.ar

## Introducción
Implementamos los semaforos en xv6 con array de structs llamado semaphore, el cual contiene 3 campos,
el primero es un int con el que se inicializa el semaforo, el segundo es un lock de xv6 (struct spinlock)
y el tercero es el valor maximo que puede llegar el valor del semaforo (que resulta ser el mismo valor con
el que se inicializa) 
La posicion del array determina la ID del semaforo. 

### Syscalls sem_  
Las syscall implementadas son: 

- Sem_open: Setea los campos .init_value y .value igual al segundo parametro, 'value'. 
Si la ID especificada en el primer parametro es mayor a MAX_SEM, devuelve -1 (Error).

- Sem_down: Decrementa el campo .value en 1, en el caso de > 0. En caso contrario, pone a dormir el proceso actual, hasta que haya un espacio 
(Que el campo .value sea '> 0') y decrementa .value en 1.

- Sem_up: Chequea que el campo .value sea menor al .init_value caso en el cual se suma 1 al campo .value, de no ser asi, devuelve Error (-1).
   
- Sem_close: Setea los campos .value e init_value en 0. Si el lock esta cerrado, indicando que el semaforo esta en uso, devuelve Error.

### PingPong
La implementacion utilizada abre 2 semaforos inicializados en 1. El semaforo que sera utilizado por el padre se le aplica sem_down(). 
Se hace fork y el proceso hijo bloquea su semaforo, imprime 'ping', y desbloquea el semaforo del padre, para que este realize el proceso analogo,
imprimiendo 'pong'.

## Syscalls Utilizadas.
- acquire(): Espera a que un lock este disponible y lo adquiere. 

- release(): Setea el campo .locked de un spinlock a 0, liberandolo.

- sleep(): Pone a dormir el proceso asignandole un canal 

- wakeup(): Despierta todos los procesos en el canal especificado. 

- argint(): Sirve para leer los parametros de una funcion que toma (void) como parametro.


## Decisiones de implementacion que ameritan explicacion.
Decidimos añadir un tercer campo ".init_value" el cual nos serviria para guardar el valor con el que se inicializa el semaforo, es decir,
la cantidad de espacios que tiene este mismo.
Si un semaforo se inicializo con una n cantidad de espacios, no tendria sentido excederse de este, porque serian recursos que no tenemos.








