# --- Escritura de Archivo de Texto ---
# Creamos (o sobrescribimos) un archivo llamado my_notes.txt
archivo = open("my_notes.txt", "w", encoding="utf-8")

# Escribimos tres líneas de notas personales
archivo.write("1. Hoy aprendí a trabajar con archivos en Python.\n")
archivo.write("2. La función open() permite crear y manipular archivos.\n")
archivo.write("3. Es importante cerrar los archivos después de usarlos.\n")

# Cerramos el archivo después de escribir
archivo.close()

# --- Lectura de Archivo de Texto ---
# Abrimos el archivo en modo lectura
archivo = open("my_notes.txt", "r", encoding="utf-8")

# Leemos línea por línea e imprimimos en consola
print("Contenido del archivo my_notes.txt:\n")
for linea in archivo:
    print(linea.strip())  # strip() elimina saltos de línea adicionales

# Cerramos el archivo después de leer
archivo.close()
