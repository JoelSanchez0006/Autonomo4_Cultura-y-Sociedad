# Documentación básica del proyecto
# Análisis de ventas
 
## Descripción
Programa en Python que lee un archivo CSV y calcula el total general de ventas,
el importe acumulado por producto y el promedio por registro válido.
 
## Requisitos
- Python 3.
- Archivo ventas.csv con las columnas: producto, cantidad y precio_unitario.
 
## Ejemplo del archivo CSV
```csv
producto,cantidad,precio_unitario
Cuaderno,3,1.50
Esfero,5,0.75
Cuaderno,2,1.50
```
 
## Ejecución
1. Guardar ventas.csv en la misma carpeta que el programa.
2. Abrir una terminal en esa carpeta.
3. Ejecutar: `python main.py`
 
## Resultados
El programa muestra el total de ventas, el acumulado de cada producto
y el promedio por registro válido.
 
## Validaciones
Los registros con datos vacíos, cantidades o precios no numéricos,
o valores negativos se omiten y generan un aviso.
 
## Manejo de errores
Se informa cuando el archivo no existe, no hay permisos de lectura
o se produce un error de entrada/salida.
 
## Estructura
- main.py: ejecución principal.
- lectura.py: lectura del archivo.
- procesamiento.py: validación y cálculos.
- reportes.py: presentación de resultados.
