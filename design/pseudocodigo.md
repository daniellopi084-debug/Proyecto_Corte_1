# Pseudocódigo - LogiChef Solutions

INICIO

Definir listas:
    pesos
    destinos
    clasificaciones vacía
    costos vacía
    ingredientes
    precio_base
    precio_actual

Definir TARIFA_BASE

MIENTRAS el programa esté activo:
    Mostrar menú principal
    Leer opcion_principal

    SI opcion_principal == 1 (Logística):
        Mostrar submenú
        SI clasificar paquetes:
            Recorrer pesos con FOR
            Clasificar con IF
            Calcular costo
        SI ver manifiesto:
            Ordenar datos
            Mostrar resultados

    SI opcion_principal == 2 (Gastronomía):
        Mostrar submenú
        SI validar incremento:
            Recorrer ingredientes
            Calcular porcentaje
            Mostrar alerta si > 20%
        SI reporte:
            Sumar precios
            Calcular precio venta
            Ordenar ingredientes
            Mostrar resultados

    SI opcion_principal == 3:
        Terminar programa

FIN 