# Manejo de Variables
## Variables de entorno (env)
## Variable local y su ambito
La declaración de variables locales siguen las siguientes reglas:

* No deben iniciar con numero.
* Pueden ser una combinación de letras y números, se puede incluir el caracter _.
* Usar letras en minúscula, las mayúsculas están reservadas para las variables de entorno.

En cuanto el ambito de las variables declaradas por el usuario estas solo están disponibles en el script o en la terminal donde fueron declaradas, si se ejecuta otro script u otra terminal dicha variable será visible desde ahí.

Para ampliar el ambito de este tipo de variables es necesario exportar dicha variable, para hacerlo simplemente se debe indicarlo con la palabra reservada `export`. Por ejemplo:

```
person="Enrique Sotelo Ponce"
export person
```

Con ello las terminales hijas de la actual o los scripts que son llamados desde el que se encuentra en ejecución podran hacer uso de la variable declarada anteriormente.

El código [script1.sh](https://github.com/codesmasher/ejemplo-bash/blob/development/variables/export1.sh) es un ejemplo de ello 

