```markdown
# Análisis de Datos de Clientes - Store 1 (Fase 2)

📋 Descripción del Proyecto
Este proyecto forma parte de la segunda fase del análisis de datos para Store 1, enfocándose en técnicas avanzadas de procesamiento y análisis de datos de clientes. El objetivo es limpiar, procesar y analizar información de compras para generar insights estratégicos de negocio.

🎯 Objetivos
Implementar limpieza avanzada de datos de clientes
Desarrollar funciones reutilizables para procesamiento de datos
Calcular métricas de ingresos totales de la empresa
Segmentar clientes por edad y patrones de gasto
Analizar comportamiento de compra por categorías
Identificar oportunidades de marketing segmentado
📊 Conjunto de Datos
Estructura de datos de clientes:

user_id: Identificador único del cliente
user_name: Nombre completo (requiere limpieza y separación)
user_age: Edad del cliente (conversión a entero)
fav_categories: Lista de categorías favoritas (normalización a minúsculas)
total_spendings: Lista de gastos por categoría
Volumen de datos: 10 registros de clientes para análisis completo

🛠️ Tecnologías Utilizadas
Python 3.9+
Jupyter Notebook: Entorno de desarrollo
Métodos de strings: strip(), replace(), split(), lower()
Funciones built-in: sum(), int(), append()
Estructuras de control: bucles for, condicionales if
🔧 Procesos de Limpieza Implementados
1. Limpieza de Nombres
Eliminación de espacios: strip() para espacios iniciales/finales
Normalización: Conversión a minúsculas con lower()
Reemplazo de separadores: Guiones bajos (_) por espacios
Separación: División en nombre y apellido usando split()
2. Normalización de Categorías
Conversión a minúsculas: Todas las categorías en formato uniforme
Consistencia: Eliminación de variaciones en mayúsculas/minúsculas
3. Validación de Datos Numéricos
Conversión de tipos: Float a integer para edades
Cálculos de gastos: Suma total por cliente usando sum()
📈 Resultados del Análisis
Métricas Generales
Ingresos totales de la empresa: $9,189
Clientes menores de 30 años: 5 usuarios (kate, samantha, emily, jose, james)
Clientes jóvenes con alto gasto (>$1000): 2 usuarios (samantha, james)
Análisis por Categorías
Categoría "clothes":

Compradores: 5 clientes
Edades: 24-35 años
Usuarios: kate (24), samantha (29), maria (33), lisa (35), james (28)
Categoría "home":

Compradores: 5 clientes
Gasto promedio: $839.8
Usuarios: john ($678), david ($806), emily ($951), jose ($917), lisa ($847)
🚀 Funciones Desarrolladas
clean_user(user)
Función principal de limpieza que procesa:

Limpieza y separación de nombres
Conversión de edad a entero
Normalización de categorías a minúsculas
get_clients_by_category(users_list, category)
Función de filtrado que retorna:

ID del usuario
Nombre completo
