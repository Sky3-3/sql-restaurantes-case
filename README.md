# Proyecto SQL: Clasificación Condicional de Restaurantes

Este repositorio contiene un proyecto práctico enfocado en el uso de estructuras condicionales en SQL para segmentar y clasificar datos en base a calificaciones cualitativas. El objetivo es transformar datos numéricos de reseñas en categorías legibles y descriptivas para un análisis de negocio más claro.

---

## Código SQL del Proyecto

El siguiente bloque de código realiza una consulta sobre la tabla de restaurantes, evaluando la puntuación de cada registro para asignarle una categoría específica mediante la instrucción CASE:

```sql
-- Consultar el nombre y generar una clasificación basada en las reseñas
SELECT name,
   CASE
    WHEN review > 4.5 THEN 'Extraordinary'
    WHEN review > 4 THEN 'Excellent'
    WHEN review > 3 THEN 'Good'
    WHEN review > 2 THEN 'Fair'
    ELSE 'Poor'
   END AS 'Review'
FROM nomnom;
```

## Simulación del Flujo de Datos

Para comprender cómo se transforman los datos al ejecutar el código anterior, se presenta el estado de la tabla origen y el resultado final esperado.

### 1. Tabla Origen (nomnom)

Esta es una muestra de cómo se estructuran los datos originales antes de la consulta:

| name | review | neighborhood | cuisine |
| --- | --- | --- | --- |
| Golden Lotus | 4.6 | Downtown | Chinese |
| Bella Ciao | 4.2 | Midtown | Italian |
| Burger Palace | 3.5 | Brooklyn | American |
| Taco Express | 2.3 | Queens | Mexican |
| Quick Bite | 1.8 | Downtown | Fast Food |

### 2. Tabla Resultado (Luego de ejecutar el código)

Al aplicar la sentencia condicional CASE, el motor de la base de datos evalúa cada fila y genera la columna calculada 'Review', ocultando las columnas que no fueron solicitadas en el SELECT:

| name | Review |
| --- | --- |
| Golden Lotus | Extraordinary |
| Bella Ciao | Excellent |
| Burger Palace | Good |
| Taco Express | Fair |
| Quick Bite | Poor |

---

## Explicación de los Comandos Utilizados

* **SELECT name**: Selecciona la columna del nombre del restaurante para identificar cada registro en el resultado final.
* **CASE / WHEN / THEN**: Funciona como una estructura lógica condicional (si ocurre X, entonces haz Y). Evalúa las puntuaciones de las reseñas de arriba hacia abajo de forma secuencial. En el momento en que se cumple una condición, se asigna el texto correspondiente y se pasa al siguiente registro.
* **ELSE**: Actúa como un caso base por defecto. Si la calificación del restaurante no cumple con ninguna de las condiciones anteriores (es decir, es igual o menor a 2), se clasifica automáticamente como 'Poor'.
* **END AS 'Review'**: Finaliza la estructura condicional y le asigna un alias o nombre temporal a la nueva columna generada en los resultados.
* **FROM nomnom**: Especifica la tabla de origen desde la cual se extraen los datos de los restaurantes.
