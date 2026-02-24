# SQL

Gemini ha dicho
¡Perfecto! Vamos a profundizar en la anatomía de estas consultas. Un buen README no solo debe tener el código, sino explicar la lógica detrás de cada palabra clave para que cualquier desarrollador que lea tu repositorio entienda el "porqué".

Aquí tienes la versión extendida y detallada:

📘 Guía Detallada: Operadores y Relaciones en MySQL
Esta guía profundiza en los comandos esenciales para filtrar, conectar y segmentar datos de manera eficiente.

🔗 1. El Corazón de las Relaciones: JOIN y ON
Cuando los datos están repartidos en varias tablas, necesitamos un "puente".

JOIN (La Unión)
Es el comando que le dice a MySQL: "Quiero combinar la fila de la Tabla A con la fila de la Tabla B". Existen varios tipos, pero el más usado es el INNER JOIN, que solo muestra filas donde hay una coincidencia exacta en ambos lados.

ON (La Condición)
Es la regla del puente. Define exactamente qué columnas deben coincidir. Generalmente, es la relación entre una Primary Key y una Foreign Key.

Ejemplo:

SQL
SELECT clientes.nombre, facturas.monto
FROM clientes
JOIN facturas ON clientes.id = facturas.cliente_id;
-- "Une clientes con facturas donde el ID del cliente sea igual al cliente_id de la factura"
🔍 2. Operadores de Filtrado Progresivo
A veces no buscamos un valor exacto, sino un rango o un patrón. Aquí entran los operadores de comparación avanzada:

BETWEEN (Rangos)
Se utiliza para filtrar datos dentro de un rango inclusivo (números, fechas o texto). Es mucho más limpio que usar >= y <=.

Uso común: Ventas en un periodo de tiempo o productos en un rango de precio.

Sintaxis: WHERE precio BETWEEN 10 AND 50;

LIKE (Patrones de Texto)
Busca coincidencias parciales dentro de una cadena. Utiliza comodines:

%: Representa cualquier número de caracteres (cero o más).

_: Representa exactamente un solo carácter.

Ejemplo: WHERE email LIKE '%@gmail.com' (Trae todos los correos de Gmail).

IN (Listas de Opciones)
Permite especificar múltiples valores posibles para una columna. Es como un "OR" múltiple y abreviado.

Ejemplo: WHERE pais IN ('México', 'Colombia', 'España');

🛠 3. Cláusulas de Organización y Agregación
Para que los datos tengan sentido tras ser filtrados, debemos darles forma.

GROUP BY
Colapsa varias filas en una sola basándose en una columna común. Se usa casi siempre con funciones matemáticas como COUNT(), SUM(), o AVG().

HAVING
Es el "WHERE" de los grupos. Si quieres filtrar una consulta que ya tiene un GROUP BY, no puedes usar WHERE para condiciones de agregación; debes usar HAVING.

Ejemplo de flujo completo:

SQL
SELECT categoria, SUM(stock) AS total_productos
FROM inventario
WHERE estado = 'activo'         -- 1. Filtra filas individuales
GROUP BY categoria              -- 2. Agrupa por categoría
HAVING total_productos > 100;   -- 3. Filtra el resultado del grupo
📋 Tabla de Referencia Rápida
Comando	Función Principal	¿Cuándo usarlo?
ON	Define el vínculo entre tablas.	En cualquier JOIN.
LIKE	Busca patrones (ej. nombres que empiecen con 'A').	Búsquedas de texto flexibles.
BETWEEN	Filtra rangos (ej. entre 18 y 25 años).	Fechas y valores numéricos.
IS NULL	Busca campos vacíos.	Limpieza de datos o registros incompletos.
DISTINCT	Elimina duplicados del resultado.	Para obtener listas de valores únicos.
💡 Tip de Pro: El orden de ejecución de MySQL no es el mismo que el de escritura. Aunque escribas SELECT primero, MySQL primero ejecuta el FROM, luego el JOIN, después el WHERE y mucho después el SELECT. ¡Tenlo en cuenta al usar alias!
