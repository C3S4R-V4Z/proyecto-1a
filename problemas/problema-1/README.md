# Problema 1: Desplazamiento y distancia

Calcula cambioX, cambioY y distancia entre P1(x1, y1) y P2(x2, y2) usando Scanner en Java.

## Compilacion y ejecucion
javac problemas/problema-1/src/Problema1.java
java -cp problemas/problema-1/src Problema1

## Casos de prueba
Ver pruebas/casos-prueba.md
## Procedimiento de solución
1. Leer las coordenadas de P1 y P2.
2. Calcular `cambioX = xfinal - xinicial`.
3. Calcular `cambioY = yfinal - yinicial`.
4. Calcular la distancia con el teorema de Pitágoras: `distancia = √(cambioX² + cambioY²)`.
5. Mostrar los tres resultados.

Pseudocódigo:
leer xinicial, yinicial, xfinal, yfinal
cambioX <- xfinal - xinicial
cambioY <- yfinal - yinicial
distancia <- raíz(cambioX^2 + cambioY^2)
mostrar cambioX, cambioY, distancia

## Partes principales del programa
- `Scanner` lee los datos que escribe el usuario.
- Las variables `double` guardan coordenadas y resultados.
- `Math.pow` eleva al cuadrado y `Math.sqrt` saca la raíz cuadrada.
- `System.out.println` muestra los resultados.

## Cómo compilar y ejecutar
Desde la raíz del repositorio:

`javac problemas/problema-1/src/Problema1.java`
`java -cp problemas/problema-1/src Problema1`

El programa pide los datos uno por uno; escribe cada número y presiona Enter. Si Windows no acepta el punto decimal, usa coma (1,5).

## Ejemplo explicado
Entrada: P1 = (900, 473) y P2 = (8587, 736).
- Cambio en x: 8587 - 900 = 7687
- Cambio en y: 736 - 473 = 263
- Distancia: √(7687² + 263²) ≈ 7691.4978

Salida real del programa:
Cambio en x: 7687.0
Cambio en y: 263.0
Distancia entre P1 y P2: 7691.497773515897

## Pruebas
Los diez casos de prueba, con su cálculo manual y la comparación de resultados, están en [pruebas/casos-prueba.md](pruebas/casos-prueba.md).
