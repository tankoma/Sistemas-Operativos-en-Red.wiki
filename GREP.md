####Qué es?
El comando grep nos permite buscar, dentro de los archivos, las líneas que coinciden con el patrón indicado.
Por defecto, grep imprime las líneas encontradas en la salida estándar. Es decir, que podemos verlo directamente la pantalla, o redireccionar la salida estándar a un archivo.

####Opciones Básicas
**grep -c:** Muestra el número de líneas que coinciden

**grep -e:** Nos permite seleccionar varios patrones o proteger los que comienzen con el signo -

**grep -r:** Busca recursivamente dentro de todos los sudirectorios del directorio actual

**grep -v:** Muestra las líneas que NO coinciden con el patrón

**grep -i:** Ignora la distinción entre mayúsculas y minúsculas

**grep -n:** Numera las líneas en la salida

**grep -E:** Permite usar expresiones regulares.Equivalente a usar **egrep**

**grep -o:** Indica a grep que nos muestre sólo la parte de la línea que coincide con el patrón

**grep -f:** Extrae los patrones del archivo que especifiquemos. Debe ir uno por linea

**grep -H:** Nos imprime el nombre del archivo con cada coincidencia


#####De Interés
http://enavas.blogspot.com.es/2008/04/el-shell-de-linux-comando-grep.html