# Conceptos Básicos
Las instancias de los programas en ejecución son denominados como procesos, es decir, al momento de ejecutarse un programa se crea un proceso. Una vez que se inicia la PC, el BIOS ejecuta el programa _boot loader_. Este programa una vez que ha cargado el kernel a la memoria ejecuta la función `start_kernel()`.

El primer proceso del Sistema Operativo se llama _init_ y su ID es `1`, cada proceso tiene asociado un número único denominado `PID` para conocer los procesos en el sistema se utiliza el comando:
```
ps -ef
```
En Linux los nuevos procesos se crean mediante la función `fork()`. Cada proceso además de tener su `PID` cuentan con el `PPID` es decir el ID del proceso padre que los creo. Utilizando el comando `pstree` podremos visualizar el árbol de procesos del S.O.

## Tipos de procesos
**Procesos Huérfanos:** Si un proceso padre es terminado y su proceso hijo no es eliminado este queda como un proceso huérfano. El proceso abuelo queda ahora como su padre, en caso que no exista el proceso abuelo, _init_ será su proceso padre.

**Procesos Zombis:** Cada proceso tiene una tabla de control de procesos la cual contiene información sobre sus procesos hijos, esta tabla es gestionada por el S.O. Puede que ocurra el caso en el que el proceso padre se encuentre suspendido o durmiendo y su proceso hijo es terminado, si esto ocurre el proceso padre no recibe aviso del suceso por lo que el proceso hijo es denominado proceso zombi. Cuando el proceso padre vuelve a estar activo recibe información sobre la eliminación del proceso hijo, actualiza la tabla de control y la eliminación del proceso hijo es completada.  

**Procesos Demonios:** Los procesos demonios son aquellos que no están asociados a ninguna terminal y se ejecutan en segundo plano. Una ventaja de este tipo de procesos es que no son afectados por cambios en el `Bash shell`que los creo.

## Monitorear procesos
Se puede monitorear los procesos mediante el uso del comando `ps`, a continuación listare ejemplos de su uso y la información que es desplegada en la terminal:
1.  Listar los procesos asociados a la terminal, la información incluye el `PID` y el `PPID`.
```
ps -f
```
2. 
```
ps -lf
```
