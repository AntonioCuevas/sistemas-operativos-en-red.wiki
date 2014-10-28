

```
-E o egrep: usa expresiones regulares extendidas
-F o fgrep: interpreta los patrones no como expresiones regulares sino como cadenas de caracteres fijas
-R o rgrep: lee todos los ficheros bajo cada directorio, recursivamente
-i o --ignore-case: busca ignorando diferencias entre mayúsculas y minúsculas
-w o --word-regexp: para forzar que la cadena reconocida sea una palabra completa
-l o --files-with-matches: no muestra el contenido de la linea encontrada pero si que muestra el fichero que contiene la cadena buscada
-n o --line-number: muestra el número de línea dentro del fichero
-v o --invert-match: en lugar de sacar la lineas que cumplen la búsqueda sacará las que no cumplen
```