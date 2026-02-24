Aquí tienes el contenido listo para copiar y pegar en un archivo llamado `README.md`. He estructurado la información de forma técnica y visual para que sea una excelente referencia en tu repositorio de GitHub.

---

```markdown
# 🗄️ Guía Maestra de Consultas MySQL: Relaciones y Filtrado

Esta guía proporciona una referencia rápida y detallada sobre cómo estructurar consultas en MySQL, desde la unión de tablas hasta el filtrado avanzado de datos.

---

## 🔗 1. Consultas Relacionales (Joins)
Las relaciones permiten consultar datos distribuidos en múltiples tablas mediante una columna común (llave foránea).

### `JOIN` y `ON`
El **`JOIN`** es el comando de unión, mientras que **`ON`** establece la condición de igualdad para que esa unión ocurra.



* **INNER JOIN**: Devuelve solo las filas donde hay una coincidencia en ambas tablas.
* **LEFT JOIN**: Devuelve todas las filas de la tabla izquierda, y las coincidencias de la derecha (si no hay, rellena con `NULL`).
* **RIGHT JOIN**: Devuelve todas las filas de la tabla derecha y las coincidencias de la izquierda.

**Ejemplo Práctico:**
```sql
SELECT 
    u.nombre AS usuario, 
    p.nombre_producto AS pedido
FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id;

```

---

## 🔍 2. Operadores de Filtrado Avanzado

Cuando no necesitas relacionar tablas, pero sí extraer datos específicos mediante patrones o rangos.

### `LIKE` (Búsqueda de Patrones)

Se usa con columnas de texto para encontrar coincidencias parciales.

* `%`: Comodín para cualquier número de caracteres.
* `_`: Comodín para un solo carácter.

```sql
-- Busca usuarios cuyo nombre empiece con 'A'
SELECT * FROM usuarios WHERE nombre LIKE 'A%';

-- Busca correos que terminen en '@gmail.com'
SELECT * FROM usuarios WHERE email LIKE '%@gmail.com';

```

### `BETWEEN` (Rangos Inclusivos)

Filtra valores dentro de un rango definido (números, fechas o texto). Es más eficiente y legible que usar `>=` y `<=`.

```sql
-- Productos con precio entre 10 y 50
SELECT * FROM productos WHERE precio BETWEEN 10 AND 50;

-- Pedidos realizados en un rango de fechas
SELECT * FROM pedidos WHERE fecha BETWEEN '2023-01-01' AND '2023-12-31';

```

### `IN` (Conjuntos de Valores)

Permite verificar si un valor coincide con cualquier elemento de una lista definida.

```sql
-- Usuarios de países específicos
SELECT * FROM usuarios WHERE pais IN ('México', 'España', 'Argentina');

```

---

## 📊 3. Organización y Agregación de Datos

### `GROUP BY`

Agrupa filas que tienen los mismos valores en columnas específicas. Se usa junto a funciones como `COUNT()`, `SUM()`, `AVG()`.

### `HAVING`

Es el filtro para los grupos creados por `GROUP BY`. **No puedes usar `WHERE` con resultados de funciones de agregación.**

**Ejemplo Combinado:**

```sql
SELECT 
    categoria, 
    COUNT(*) AS total_productos, 
    AVG(precio) AS precio_promedio
FROM productos
WHERE estado = 'disponible'       -- Filtra antes de agrupar
GROUP BY categoria                -- Agrupa por categoría
HAVING precio_promedio > 100;     -- Filtra el grupo resultante

```

---

## 💡 Resumen de Operadores

| Operador | Función | Uso Ideal |
| --- | --- | --- |
| **`ON`** | Define el vínculo de la relación. | Siempre que uses `JOIN`. |
| **`DISTINCT`** | Elimina resultados duplicados. | Listar categorías o países únicos. |
| **`IS NULL`** | Busca campos vacíos. | Encontrar registros incompletos. |
| **`ORDER BY`** | Ordena los resultados (ASC/DESC). | Presentación final de datos. |
| **`LIMIT`** | Restringe el número de filas. | Paginación o ver los "Top 10". |

---

*Guía creada para referencia rápida en desarrollo de Bases de Datos SQL.*

```

---

**¿Te gustaría que añada una sección sobre cómo usar subconsultas (consultas anidadas) o sobre cómo optimizar estas consultas con Índices?**

```
