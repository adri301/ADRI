def mostrar_menu():
print("""\n MENU

Agregar país
Actualizar población y superficie
Buscar país
Filtrar país
Ordenar países
Mostrar estadísticas
Salir
""")
def filtrar_menu():
print("""\n Filtrar países por:
Continente
Rango de población
Rango de superficie
Salir
""")
def ordenar_menu():
print("""\n Ordenar países por:
Nombre
Población
Superficie
Salir
""")
def estadistica_menu():
print("""\n Mostrar estadísticas:
País con mayor y menor población
Promedio de población
Promedio de superficie
Cantidad de países por continente
Salir
""")
import csv
import os
Nombre por defecto del archivo de datos
ARCHIVO_CSV = "paises.csv"

def cargar_datos(nombre_archivo):
"""Lee datos desde un archivo CSV y los carga en una lista de diccionarios."""
paises = []
if not os.path.exists(nombre_archivo):
# Si el archivo no existe, crea uno base de ejemplo
print(f"\n[!] Archivo '{nombre_archivo}' no encontrado. Creando base de datos inicial...")
crear_archivo_base(nombre_archivo)

try:
    with open(nombre_archivo, mode='r', encoding='utf-8', newline='') as file:
        reader = csv.DictReader(file)
        
        # Validación de formato del encabezado
        campos_esperados = {'nombre', 'poblacion', 'superficie', 'continente'}
        if not reader.fieldnames or not campos_esperados.issubset(set(reader.fieldnames)):
            raise ValueError("El formato de las columnas en el CSV es inválido.")
            
        for nr, fila in enumerate(reader, start=2):
            try:
                # Validar que no existan campos vacíos
                if not fila['nombre'] or not fila['continente'] or not fila['poblacion'] or not fila['superficie']:
                    print(f"[!] Fila {nr} omitida: contiene campos vacíos.")
                    continue
                    
                pais = {
                    'nombre': fila['nombre'].strip(),
                    'poblacion': int(fila['poblacion']),
                    'superficie': int(fila['superficie']),
                    'continente': fila['continente'].strip()
                }
                paises.append(pais)
            except ValueError:
                print(f"[!] Fila {nr} omitida: error de formato numérico en población o superficie.")
except Exception as e:
    print(f"[-] Error crítico al leer el archivo CSV: {e}")
return paises
def guardar_datos(nombre_archivo, paises):
"""Guarda la lista de países actual de vuelta en el archivo CSV."""
try:
with open(nombre_archivo, mode='w', encoding='utf-8', newline='') as file:
campos = ['nombre', 'poblacion', 'superficie', 'continente']
writer = csv.DictWriter(file, fieldnames=campos)
writer.writeheader()
for pais in paises:
writer.writerow(pais)
print("[+] Base de datos CSV actualizada correctamente.")
except Exception as e:
print(f"[-] Error al guardar los datos en el archivo: {e}")

def crear_archivo_base(nombre_archivo):
"""Genera el dataset base de ejemplo mencionado en la consigna."""
datos_iniciales = [
{"nombre": "Argentina", "poblacion": 45376763, "superficie": 2780400, "continente": "América"},
{"nombre": "Japón", "poblacion": 125800000, "superficie": 377975, "continente": "Asia"},
{"nombre": "Brasil", "poblacion": 213993437, "superficie": 8515767, "continente": "América"},
{"nombre": "Alemania", "poblacion": 83149300, "superficie": 357022, "continente": "Europa"}
]
try:
with open(nombre_archivo, mode='w', encoding='utf-8', newline='') as file:
campos = ['nombre', 'poblacion', 'superficie', 'continente']
writer = csv.DictWriter(file, fieldnames=campos)
writer.writeheader()
writer.writerows(datos_iniciales)
except Exception as e:
print(f"[-] Error al crear el archivo base: {e}")

def solicitar_entero_positivo(mensaje):
"""Valida la entrada de un número entero estrictamente positivo."""
while True:
try:
valor = int(input(mensaje))
if valor <= 0:
print("[-] El valor debe ser un número entero mayor a cero.")
continue
return valor
except ValueError:
print("[-] Entrada inválida. Por favor, ingrese un número entero.")

def mostrar_tabla_paises(lista_paises):
"""Imprime una lista de países formateada en consola de manera limpia."""
if not lista_paises:
print("\n No se encontraron registros para mostrar.")
return
print(f"\n{'Nombre':<20} | {'Continente':<15} | {'Población':<15} | {'Superficie (km²)':<15}")
print("-" * 72)
for p in lista_paises:
print(f"{p['nombre']:<20} | {p['continente']:<15} | {p['poblacion']:<15,} | {p['superficie']:<15,}")
print(f"Total: {len(lista_paises)} país(es).\n")

=== FUNCIONALIDADES DEL SISTEMA ===
def agregar_pais(paises):
print("\n--- Agregar Nuevo País ---")
nombre = input("Ingrese el nombre del país: ").strip()
if not nombre:
print("[-] Error: El nombre del país no puede estar vacío.")
return

# Evitar duplicados exactos
for p in paises:
    if p['nombre'].lower() == nombre.lower():
        print("[-] Error: El país ya se encuentra registrado.")
        return

continente = input("Ingrese el continente: ").strip()
if not continente:
    print("[-] Error: El continente no puede estar vacío.")
    return

poblacion = solicitar_entero_positivo("Ingrese la población: ")
superficie = solicitar_entero_positivo("Ingrese la superficie en km²: ")

nuevo_pais = {
    'nombre': nombre,
    'poblacion': poblacion,
    'superficie': superficie,
    'continente': continente
}
paises.append(nuevo_pais)
print(f"[+] '{nombre}' ha sido agregado exitosamente.")
guardar_datos(ARCHIVO_CSV, paises)
def actualizar_pais(paises):
print("\n--- Actualizar Datos de un País ---")
nombre = input("Ingrese el nombre exacto del país a modificar: ").strip()

encontrado = None
for p in paises:
    if p['nombre'].lower() == nombre.lower():
        encontrado = p
        break
        
if not encontrado:
    print("[-] Error: País no encontrado en los registros.")
    return

print(f"\nPaís seleccionado: {encontrado['nombre']} ({encontrado['continente']})")
print(f"Población actual: {encontrado['poblacion']:,} | Superficie actual: {encontrado['superficie']:,} km²")

encontrado['poblacion'] = solicitar_entero_positivo("Ingrese la nueva población: ")
encontrado['superficie'] = solicitar_entero_positivo("Ingrese la nueva superficie en km²: ")

print(f"[+] Datos de '{encontrado['nombre']}' actualizados con éxito.")
guardar_datos(ARCHIVO_CSV, paises)
def buscar_pais(paises):
print("\n--- Buscar País ---")
criterio = input("Ingrese el nombre del país (búsqueda parcial o exacta): ").strip().lower()
if not criterio:
print("[-] Criterio de búsqueda vacío.")
return

resultados = [p for p in paises if criterio in p['nombre'].lower()]
mostrar_tabla_paises(resultados)
def filtrar_paises(paises):
print("\n--- Opciones de Filtrado ---")
print("1. Por Continente")
print("2. Por Rango de Población")
print("3. Por Rango de Superficie")
opcion = input("Seleccione el tipo de filtro: ").strip()

if opcion == '1':
    continente = input("Ingrese el nombre del continente a filtrar: ").strip().lower()
    resultados = [p for p in paises if p['continente'].lower() == continente]
    mostrar_tabla_paises(resultados)
elif opcion == '2':
    min_pob = solicitar_entero_positivo("Ingrese la población MÍNIMA: ")
    max_pob = solicitar_entero_positivo("Ingrese la población MÁXIMA: ")
    if min_pob > max_pob:
        print("[-] El rango ingresado es inválido (Mínimo mayor que máximo).")
        return
    resultados = [p for p in paises if min_pob <= p['poblacion'] <= max_pob]
    mostrar_tabla_paises(resultados)
elif opcion == '3':
    min_sup = solicitar_entero_positivo("Ingrese la superficie MÍNIMA: ")
    max_sup = solicitar_entero_positivo("Ingrese la superficie MÁXIMA: ")
    if min_sup > max_sup:
        print("[-] El rango ingresado es inválido (Mínimo mayor que máximo).")
        return
    resultados = [p for p in paises if min_sup <= p['superficie'] <= max_sup]
    mostrar_tabla_paises(resultados)
else:
    print("[-] Opción de filtrado no válida.")
def ordenar_paises(paises):
if not paises:
print("[-] No hay datos cargados para ordenar.")
return

print("\n--- Opciones de Ordenamiento ---")
print("1. Por Nombre")
print("2. Por Población")
print("3. Por Superficie")
criterio = input("Seleccione el criterio de orden: ").strip()

print("\n1. Ascendente")
print("2. Descendente")
sentido = input("Seleccione el sentido: ").strip()

descendente = True if sentido == '2' else False

# Copia de la lista original para no alterar el orden del archivo a menos que sea deseado
paises_ordenados = list(paises)

if criterio == '1':
    paises_ordenados.sort(key=lambda x: x['nombre'].lower(), reverse=descendente)
elif criterio == '2':
    paises_ordenados.sort(key=lambda x: x['poblacion'], reverse=descendente)
elif criterio == '3':
    paises_ordenados.sort(key=lambda x: x['superficie'], reverse=descendente)
else:
    print("[-] Criterio inválido.")
    return

mostrar_tabla_paises(paises_ordenados)
def mostrar_estadisticas(paises):
if not paises:
print("[-] No existen datos suficientes para calcular estadísticas.")
return

print("\n===============================================")
print("           ESTADÍSTICAS DEL SYSTEMA            ")
print("===============================================")

# 1. País con mayor y menor población
pais_max_pob = max(paises, key=lambda x: x['poblacion'])
pais_min_pob = min(paises, key=lambda x: x['poblacion'])

print(f" País con MAYOR población: {pais_max_pob['nombre']} ({pais_max_pob['poblacion']:,} habs.)")
print(f" País con MENOR población: {pais_min_pob['nombre']} ({pais_min_pob['poblacion']:,} habs.)")

# 2. Promedios
total_pob = sum(p['poblacion'] for p in paises)
total_sup = sum(p['superficie'] for p in paises)
promedio_pob = total_pob / len(paises)
promedio_sup = total_sup / len(paises)

print(f" Promedio de población global: {promedio_pob:,.2f} habs.")
print(f" Promedio de superficie global: {promedio_sup:,.2f} km²")

# 3. Cantidad de países por continente
conteos_continente = {}
for p in paises:
    cont = p['continente']
    conteos_continente[cont] = conteos_continente.get(cont, 0) + 1

print("\n Cantidad de países por continente:")
for continente, cantidad in conteos_continente.items():
    print(f"   • {continente}: {cantidad}")
print("===============================================\n")
=== MENÚ PRINCIPAL ===
def menu_principal():
# Carga inicial de datos
paises_data = cargar_datos(ARCHIVO_CSV)

while True:
    print("┌──────────────────────────────────────────────┐")
    print("│       MENÚ GESTIÓN DE DATOS DE PAÍSES        │")
    print("└──────────────────────────────────────────────┘")
    print(" 1. Mostrar todos los países")
    print(" 2. Agregar un nuevo país")
    print(" 3. Actualizar población y superficie de un país")
    print(" 4. Buscar un país por nombre")
    print(" 5. Filtrar países (Continente / Población / Superficie)")
    print(" 6. Ordenar países")
    print(" 7. Mostrar estadísticas generales")
    print(" 8. Salir del programa")
    print("────────────────────────────────────────────────")
    
    opcion = input("Seleccione una opción (1-8): ").strip()

    if opcion == '1':
        mostrar_tabla_paises(paises_data)
    elif opcion == '2':
        agregar_pais(paises_data)
    elif opcion == '3':
        actualizar_pais(paises_data)
    elif opcion == '4':
        buscar_pais(paises_data)
    elif opcion == '5':
        filtrar_paises(paises_data)
    elif opcion == '6':
        ordenar_paises(paises_data)
    elif opcion == '7':
        mostrar_estadisticas(paises_data)
    elif opcion == '8':
        print("\n[+] Saliendo del sistema. ¡Buen día!")
        break
    else:
        print("[-] Opción inválida. Intente nuevamente de 1 a 8.")
        print()
if name == "main":
menu_principal()
