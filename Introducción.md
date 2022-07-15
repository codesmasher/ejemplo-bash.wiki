# Mis apuntes sobre Bash-Scripting en Linux
Este repositorio tiene la finalidad de recopilar ejemplos prácticos de scripts para Linux, si encuentras alguno de utilidad no dudes en aplicarlos en tus proyectos.

## Primeros pasos
Antes de iniciar es recomendable crear un directorio denominado `bin` dentro del directorio `/home/usuario/` donde se colocarán los diferentes scripts que estaremos desarrollando y ejecutando en nuestro sistema Linux.

> Es recomendable incluir en la variable **PATH** la dirección del directorio bin personal.
> ```
> export PATH=$PATH:/home/usuario/bin
> ```

Para crear un bash-script solo basta con crear un nuevo archivo con extensión `.sh`. Dentro del archivo se incluirá variables, comandos, estructuras de control, entre otros que serán ejecutados cuando el sistema llame al script, no hay que olvidar que la primera línea de dicho archivo siempre deberá ser:

```
#!/bin/bash
```

Cada vez que se desarrolle un _**bash-script**_ es necesario darle permisos de ejecución, esto se logra usando el comando:

```
chmod +x script.sh
```
Si deseas que todos los usuarios del sistema puedan ejecutar el _**bash-script**_ debes garantizar el permiso de ejecución para todos:  

```
chmod a+x script.sh
```

Por último para ejecutar el _**bash-script**_ debe usar el comando:

```
./script.sh
```
> Si anteriormente fue incluido el directorio `/home/usuario/bin/` podrás llamar al _**bash-script**_ usando únicamente su nombre
> ```
> script.sh
> ```

Puede encontrar un ejemplo de tipo Hello World [aquí](https://github.com/codesmasher/ejemplo-bash/blob/development/hello-world.sh).