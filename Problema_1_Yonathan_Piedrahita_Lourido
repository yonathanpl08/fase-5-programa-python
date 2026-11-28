#==================================================
#Nombre del estudiante: Yonathan Piedrahita Lourido 
#Grupo: 213022_609
#Programa: Ingenieria de sistemas
#Codigo Fuente: autoria propia
#==================================================

#Problema 1 - Fase 5 - Evaluación Final POA

# Se crea una matriz con los datos de las sesiones de los clientes
# [ID del cliente, Duración en segundos, Número de clics]
sesiones = [
    [1, 250, 15],
    [2, 80, 5],
    [3, 40, 7],
    [4, 190, 10],
    [5, 150, 2]
]

# Se comprueba que los datos están almacenados correctamente, recorriendo la matriz utilizando un ciclo for.
print(" DATOS DE LAS SESIONES DE LOS CLIENTES ")
print("======================================")

for sesion in sesiones:
    print("ID Cliente:", sesion[0],
          "Duración:", sesion[1],
          "Clics:", sesion[2])

# Función para clasificar el compromiso de cada sesión
def clasificar_compromiso(duracion, clics):

    if duracion > 180 and clics > 8:
        return "Alto"

    elif duracion < 60 or clics < 3:
        return "Bajo"

    else:
        return "Medio"

# Informe final de compromiso de los clientes y su clasificacion
print("\n INFORME DE COMPROMISO DE CLIENTES ")
print("======================================")

for sesion in sesiones:
    identificacion = sesion[0]
    duracion = sesion[1]
    clics = sesion[2]

    nivel = clasificar_compromiso(duracion, clics)

    print("Cliente:", identificacion, "- Nivel de compromiso:", nivel)

print("======================================")
print("Fin del informe.")
