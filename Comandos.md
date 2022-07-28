# Comandos de Linux
Texto por desarrollar ...

## Redirecionar entrada-salida de datos
Una práctica común en _**Linux**_ es cambiar la salida estándar de un comando en la terminal para un archivo, esto resulta muy útil al momento de llamar un comando o una función durante la ejecución de un script.

A continuación una tabla con ejemplos de los posibles redireccionamientos en _bash-script_:

| Redireccionamiento | Descripción | Ejemplo |
| --- | --- | --- |
| `< input_file ` | El comando tomará la entrada a partir del archivo `input_file`| `wc < sample.txt` |
| `> success_file` | El resultado del comando se almacena en `success_file` | `ls > file_list.txt` |
| `>> output_file` | Las salidas constantes del comando se almacenan en el archivo `output_file` | `date >> date_log.txt` |
| `2> error_file` | La salida de error es almacenada en `error_file` | `gcc hello.c 2> error_log.txt` |
| `2>> error_file` | Los errores de ejecución se van almacenando en el archivo `error_file` | `node script.js 2>> error_log.txt` |
| `&> output_file` | Esto redirecciona tanto el archivo de salida como el de error en el archivo `output_file` | `find /root/ -name "*.sh" &> files.txt` |
| `>& output_file` | Hace lo mismo que el ejemplo anterior | `find /root/ -name "*.sh" >& files.txt` |
| `2>&1` | Esto redireccionará un error a donde va la salida del comando | `find . -name "*.sh" > log.txt 2>&1` |
| `1>&2` | Esto redireccionará la salida a donde va el error del comando | `echo "File needs an argument" 1>&2` |
| `>\|` | Esto sobre escribe noclobber cuando se redirecciona la salida | [sin ejemplo] |
| `<> inout_file` | Este comando usa el archivo `inout_file` como entrada y salida estandar si un archivo de dispositivo (desde `/dev`) | [sin ejemplo] |
| `> success_file 2> error_file` | El comando crea un archivo diferenciado  | `cat some_file.txt > success_file.txt 2> error_file.txt` |

Uno de los ejemplos de uso más común al redireccionar la salida de datos es mandar los errores de ejecución al archivo `/dev/null` para destruir el error sin presentarlo en la pantalla. El archivo [show-git-branch](https://github.com/codesmasher/ejemplo-bash/blob/development/show-git-branch.sh) es un ejemplo de uso.
