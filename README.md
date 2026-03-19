# Algoritmo-de-ardenamiento
def busqueda_binaria(n, lista):
    izq = 0
    der = len(lista) - 1
    encontrado = False

    while izq <= der and not encontrado:
        cen = (izq + der) // 2

        if lista[cen] == n:
            encontrado = True
            print(f"Número encontrado en la posición {cen}")
        elif n > lista[cen]:
            izq = cen + 1
        else:
            der = cen - 1

    if not encontrado:
        print("Número no encontrado")


numeros = [5, 10, 21, 32, 56, 77, 90, 115, 125, 130]

opcion = "si"

while opcion == "si":
    n = int(input("Pon el número a buscar: "))
    busqueda_binaria(n, numeros)

    opcion = input("¿Quieres seguir? (si/no): ")
