# Parte A — Repaso de los 3 Pilares
## Aplicación deliberada de los 3 Pilares en una micro-tarea

*Micro-tarea:* Parser sencillo de CSV

*Pilar 1 — Herramienta:* Claude Code (terminal)
 Es categoria B, adecuado para tarea y muy recomendado para el tipo de trabajo que haremos en el master.
Ademas tenia ganas de probarlo hace tiempo. 

*Pilar 2 — Contexto:* 
- Carpeta de archivo/s de entrada y carpeta de archivos de salida.
- Nada mas porque no lo veo relevante para una tarea sencilla de parseo de CSV.

*Pilar 3 — Prompt:*
### Tarea
- Haz una nueva versión del archivo S01_arvhivo_entrada.csv
- Dale el nombre S01_archivo_salida.csv
- Añade una fila con el total de las celdas de las filas anteriores para las columnas debe y haber


### Criterios de éxito
- [x] En la última fila, la celda de la columna DEBE tiene la suma de las celdas de dicha columna.
- [x] En la última fila, la celda de la columna HABER tiene la suma de las celdas de dicha columna.

### Restricciones
- No modificar el archivo original
- En la copia, no modificar ninguna celda de las existentes, solo añadir la nueva fila.

### Notas


*Resultado:* 
- funcionó a la primera
- Como mejora le añadiría que pusiera "Total" en algún lugar de la fila.
- También le pediría que revisara los datos de la columna de saldo porque deben estar mal ;P.

