Problema 2: Cálculo del impuesto de un equipo

Propósito

Desarrollar un programa en Java que calcule el impuesto y el total a pagar por la compra de un equipo, tomando en cuenta si el comprador es estudiante acreditado y si el equipo pertenece al catálogo educativo.

Entradas

El programa solicita los siguientes datos:

- Precio del equipo: número decimal que representa el costo del equipo.
- Comprador estudiante acreditado: valor entero, donde 1 significa sí y 0 significa no.
- Equipo de catálogo educativo: valor entero, donde 1 significa sí y 0 significa no.

El precio no debe ser negativo y las respuestas de las dos condiciones deben ser 0 o 1.

Salidas

El programa muestra:

- El porcentaje de impuesto aplicable.
- El impuesto que se debe pagar.
- El total a pagar por el equipo.

También muestra mensajes de error cuando el precio es negativo o cuando las respuestas no son válidas.

Procedimiento de solución

1. Solicitar el precio del equipo.
2. Solicitar si el comprador es estudiante acreditado.
3. Solicitar si el equipo pertenece al catálogo educativo.
4. Verificar que el precio no sea negativo.
5. Comprobar que las respuestas de las condiciones sean 0 o 1.
6. Determinar el porcentaje de impuesto de acuerdo con las condiciones del comprador y del equipo.
7. Calcular el impuesto y el total a pagar.
8. Mostrar los resultados en pantalla.

Fórmulas utilizadas:

Impuesto = Precio × Porcentaje / 100

Total a pagar = Precio + Impuesto

Partes principales del programa

- "Scanner": permite leer los datos ingresados por el usuario.
- Variables: almacenan el precio, las respuestas y el porcentaje de impuesto.
- Condicionales "if" y "else if": validan los datos y determinan el porcentaje correspondiente.
- Operaciones aritméticas: calculan el impuesto y el total.
- "System.out.println": muestra los resultados.

Compilación y ejecución

Desde la carpeta del proyecto, entrar a la carpeta del código:

cd problemas/problema-2/src

Compilar el programa:

javac Problema2.java

Ejecutarlo:

java Problema2

Ejemplo de ejecución

El programa solicita el precio del equipo y las dos condiciones del comprador y del equipo. Después de ingresar los datos válidos, muestra el porcentaje de impuesto aplicable, el impuesto a pagar y el total.

Casos de prueba

Los casos de prueba manuales se encuentran en el siguiente archivo:

"Consultar casos de prueba" (pruebas/casos-prueba.md)

