## Integrantes:
Sofía Cariñe, Omar Olmos.

## Problema asignado:
CVRPTW-HC: Capacitated Vehicle Routing Problem with Time Windows and Heterogeneous Cargo.

En español: Problema de Ruteo de Vehículos con Flota Heterogénea y Ventanas de Tiempo.

## Descripción General

El **HFVRPTW** es un problema avanzado de optimización combinatoria y logística. El objetivo fundamental consiste en diseñar un conjunto de rutas para despachar mercancía desde un depósito central hacia un conjunto de clientes geográficamente dispersos, buscando **minimizar el costo total** de la operación (costos fijos de los vehículos + costos de ruteo).

A diferencia del ruteo clásico, este modelo se apega a escenarios reales de la industria al incorporar tres niveles de restricciones críticas:

1. **Flota Heterogénea (HF):** La empresa dispone de un conjunto de vehículos con características distintas. Cada tipo de vehículo tiene una capacidad de carga diferente, un costo fijo por ser utilizado y un costo variable asociado a la distancia recorrida.
2. **Capacidad (C):** La demanda total de los clientes visitados en una misma ruta jamás debe superar la capacidad específica del vehículo asignado a esa ruta.
3. **Ventanas de Tiempo (TW):** Cada cliente exige que su entrega se realice dentro de un intervalo horario estricto (una hora de apertura y una hora de cierre). Si un vehículo llega antes, debe esperar; si llega después, la solución es infactible.

## Objetivo de Optimización
Determinar qué clientes visitar, en qué orden, y con qué vehículo específico de la flota, garantizando que se cumplan todas las restricciones de tiempo y capacidad al menor costo económico posible.
