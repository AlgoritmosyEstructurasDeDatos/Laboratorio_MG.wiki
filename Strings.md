# Strings

- Los **strings**, cadenas de caracteres, son arreglos de tipo `char` en C, es decir, arreglos de caracteres.

- En C, las comillas simples son para representar caracteres, mientras que las comillas dobles, son para representar strings: `'a'`, por ejemplo, es un caracter, pero `"a"` es un string.

- Se diferencian de los arreglos habituales en que el compilador, si nosotros no lo hacemos, siempre le agrega el caracter nulo `\0` al final, pues este es el caracter que indica el final de un string. Esto implica dos cosas:

  - Si nuestro string necesita N caracteres, necesitamos N+1 en nuestro arreglo de caracteres.
  - Si nuestro arreglo tiene más caracteres de los que hacen falta para llegar al caracter nulo del string, los posteriores serán ignorados.

- Por ejemplo, podemos necesitar un string corto:

  ```C
  // Necesitamos el caracter extra para '\ 0'
  char texto_1[5] = "holi"
  ```

  O un string un poco más largo, suficiente como para almacenar una cadena de tamaño considerable:

  ```C
  // Dejamos más espacio del que necesitamos
  char buffer[50] = "Un texto largo, pero no tanto"
  ```

  O dejamos que el mismo compilador determine cuántos caracteres necesitamos:

  ```C
  // El compilador añade '\0' y su tamaño
  char text[] = "A la víbora de la mar, por aquí puede pasar"
  ```

- La característica de terminar con el caracter nulo puede ser aprovechada para determinar cuántos caracteres tiene un string sin necesidad de saberlo de antemano. Por ejemplo, podemos hacer:

  ```C
  size_t length = 0;
  while (text[length] != '\0'){
      length++;
  }
  ```

  Tras el ciclo, `length` tiene la cantidad de caracteres en el string.

- Una alternativa muy útil es utilizar la biblioteca `string.h`, que contiene varias operaciones comunes sobre strings, como copias, concatenación de strings, comparación, etc. Particularmente, contiene la instrucción `strlen`, que permite determinar el tamaño del string:

  ```C
  #import <string.h>
  // El resto del código va aquí
  size_t length = strlen(text);
  ```