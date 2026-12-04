Problema 2: Financiero-Lógico

Enunciado y propósito

Al comprar un equipo informático, el costo final depende de las políticas fiscales y de los esquemas de subsidio educativo. Este programa de consola determina el porcentaje de impuesto que corresponde al comprador y calcula el impuesto y el total a pagar.

La decisión se basa en dos proposiciones lógicas:

- p: el comprador es estudiante acreditado (1 = verdadero, 0 = falso).
- q: el equipo adquirido es de catálogo educativo (1 = verdadero, 0 = falso).

Reglas fiscales

Regla| Condición| Expresión lógica| Tasa
1. Exención total| Estudiante y equipo educativo| p ∧ q| 0 %
2. Impuesto subvencionado| Se cumple exactamente una condición| p ⊕ q| 8 %
3. Impuesto general| No es estudiante ni equipo educativo| ¬p ∧ ¬q| 16 %

Tabla de verdad

p| q| p ∧ q| p ⊕ q| ¬p ∧ ¬q| Tasa
1| 1| V| F| F| 0 %
1| 0| F| V| F| 8 %
0| 1| F| V| F| 8 %
0| 0| F| F| V| 16 %

En cada fila solo una de las tres columnas lógicas es verdadera, por lo que las reglas cubren todos los casos sin traslaparse.

Entradas y salidas

Entradas:

Dato| Tipo en Java| Valores válidos
Precio del equipo| "double"| Número real mayor o igual a 0
p (estudiante acreditado)| "int"| 1 o 0
q (catálogo educativo)| "int"| 1 o 0

Salidas:

- Impuesto aplicable (porcentaje).
- Impuesto a pagar.
- Total a pagar.
- Mensaje de error si algún dato no es válido.

Procedimiento de solución

1. Leer el precio, p y q.
2. Verificar que el precio no sea negativo.
3. Verificar que p y q solamente tengan valores de 0 o 1.
4. Convertir p y q a valores booleanos.
5. Determinar la tasa de impuesto:
   - Si p y q son verdaderos, la tasa es 0 %.
   - Si solamente uno es verdadero, la tasa es 8 %.
   - Si ambos son falsos, la tasa es 16 %.
6. Calcular el impuesto y el total a pagar.
7. Mostrar los resultados.

Fórmulas

"Impuesto = Precio × Tasa / 100"

"Total a pagar = Precio + Impuesto"

Pseudocódigo

INICIO
  LEER precio, p, q

  SI precio < 0 ENTONCES
    MOSTRAR error
  SINO SI p o q no son 0 ni 1 ENTONCES
    MOSTRAR error
  SINO
    SI p = 1 Y q = 1 ENTONCES
      tasa = 0
    SINO SI solo uno es 1 ENTONCES
      tasa = 8
    SINO
      tasa = 16
    FIN SI

    impuesto = precio * tasa / 100
    total = precio + impuesto

    MOSTRAR tasa, impuesto, total
  FIN SI
FIN

Explicación del programa

- Scanner: permite leer los datos ingresados por el usuario.
- double precio: almacena el precio del equipo y permite valores decimales.
- int p e int q: almacenan las proposiciones lógicas mediante 1 y 0.
- Validaciones: comprueban que el precio y las condiciones sean válidos.
- boolean: permite representar las condiciones como valores verdaderos o falsos.
- &&: representa la conjunción lógica.
- ^: representa la disyunción exclusiva cuando se utiliza con valores booleanos.
- if y else: permiten seleccionar la tasa de impuesto correspondiente.
- Cálculos: determinan el impuesto y el total a pagar.

Cómo compilar y ejecutar

Desde la raíz del repositorio:

cd problemas/problema-2/src
javac Problema2.java
java Problema2

El programa solicita los datos en el siguiente orden: precio, p y q.

Ejemplo explicado

Un estudiante acreditado compra un equipo de $1,000,000 que no pertenece al catálogo educativo.

Precio del equipo: 1000000
Comprador estudiante acreditado (1 = si, 0 = no): 1
Equipo de catalogo educativo (1 = si, 0 = no): 0
Impuesto aplicable: 8%
Impuesto a pagar: 80000.0
Total a pagar: 1080000.0

Se cumple solamente una condición, por lo que corresponde una tasa del 8 %. El impuesto es de $80,000 y el total a pagar es de $1,080,000.

Limitaciones

- Si se introduce un dato que no corresponde al tipo solicitado, el programa puede generar un error de entrada.
- El programa realiza un cálculo por ejecución.
- El tipo "double" puede presentar pequeñas diferencias de precisión en cantidades decimales.

Pruebas

Los diez casos de prueba, con su cálculo manual y la comparación de resultados, están en "pruebas/casos-prueba.md" (pruebas/casos-prueba.md).
