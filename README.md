# MerkleGuard - Sistema de Auditoria de Logs Inmutable

**Asignatura:** Analisis y Diseno de Algoritmos Avanzados  
**Grado:** Ciberseguridad - ENTI-UB  
**Proyecto final:** arquitectura de ciberseguridad con estructuras de datos, POO, polimorfismo, recursividad y analisis de complejidad.

> Integrante: Samuel Munoz Gomez 

## 1. Introduccion

MerkleGuard es un prototipo de sistema de ciberseguridad para registrar eventos de auditoria, detectar comportamientos sospechosos y proteger la integridad de los logs mediante un arbol de Merkle.

El objetivo principal es resolver un problema habitual en seguridad: cuando un atacante compromete un sistema, puede intentar borrar o modificar los logs para ocultar sus acciones. MerkleGuard calcula una raiz criptografica de los eventos registrados, de forma que cualquier cambio posterior en un evento altera el hash raiz y permite detectar manipulacion.

## 2. Problematica

Los logs son una evidencia clave en investigaciones de ciberseguridad. Sin embargo, si se almacenan como texto plano o en sistemas sin mecanismos de integridad, un atacante con privilegios puede:

- Borrar eventos de acceso.
- Modificar usuarios, IPs o timestamps.
- Ocultar comandos sospechosos.
- Manipular trazas de borrado de archivos.

MerkleGuard propone una solucion educativa basada en:

- Registro estructurado de eventos.
- Reglas de deteccion polimorficas.
- Indices en diccionario para busquedas rapidas.
- Ventana de eventos recientes con cola.
- Arbol de Merkle recursivo para integridad.

## 3. Estado del arte

Sistemas reales relacionados:

- SIEM: Splunk, Elastic Security, QRadar, Wazuh.
- EDR/XDR: SentinelOne, CrowdStrike, Microsoft Defender for Endpoint.
- Sistemas de logs: syslog, journald, CloudWatch Logs.
- Tecnicas de integridad: hashing, firmas digitales, Merkle Trees, append-only logs.

MerkleGuard no pretende sustituir estas plataformas, sino demostrar de forma academica como aplicar estructuras de datos y algoritmos a una arquitectura de ciberseguridad.

## 4. Estructuras de datos utilizadas

| Estructura | Uso en el proyecto | Complejidad aproximada |
|---|---|---|
| Lista | Almacenar eventos en orden de llegada | Insercion O(1) amortizada |
| Diccionario | Indices por usuario e IP | Busqueda O(1) promedio |
| Deque | Ventana reciente de eventos | Insercion O(1) |
| Arbol binario | Arbol de Merkle | Construccion O(n) |
| Lista de reglas | Reglas polimorficas de analisis | O(r) |

## 5. Funcionalidades

1. Registrar eventos de auditoria.
2. Clasificar eventos mediante POO: login, archivo y comando.
3. Ejecutar reglas de deteccion polimorficas.
4. Detectar multiples logins fallidos desde una misma IP.
5. Detectar borrado de rutas criticas.
6. Detectar accesos fuera de horario.
7. Detectar comandos sospechosos.
8. Construir un arbol de Merkle con recursividad.
9. Verificar la integridad de los logs.
10. Buscar eventos rapidamente por usuario o IP.
11. Generar una prueba de inclusion de un evento.
12. Medir tiempos promedio con benchmark.

## 6. Ejecucion

Desde la carpeta raiz del proyecto:

```bash
export PYTHONPATH=src
python src/demo.py
```

En Windows PowerShell:

```powershell
$env:PYTHONPATH="src"
python src/demo.py
```

## 7. Benchmark

```bash
export PYTHONPATH=src
python src/benchmark.py
```

Genera un CSV en:

```text
benchmark_results/benchmark.csv
```

## 8. Pruebas

Las pruebas estan escritas con `assert`, pero se pueden ejecutar con pytest si esta disponible:

```bash
export PYTHONPATH=src
pytest tests
```

Tambien se pueden revisar manualmente ejecutando `demo.py`.

## 9. Analisis de complejidad resumido

| Funcion | Mejor caso | Promedio | Peor caso |
|---|---:|---:|---:|
| registrar_evento | O(1) | O(r*w) | O(r*w) |
| analizar_evento | O(r) | O(r*w) | O(r*w) |
| reconstruir_arbol_merkle | O(n) | O(n) | O(n) |
| verificar_integridad | O(n) | O(n) | O(n) |
| buscar_por_usuario | O(1) | O(k) | O(n) |
| buscar_por_ip | O(1) | O(k) | O(n) |
| generar_prueba_inclusion | O(1) | O(log n) | O(log n) |

Donde:

- `n` = numero total de eventos.
- `r` = numero de reglas.
- `w` = tamano de la ventana reciente.
- `k` = numero de eventos asociados a un usuario o IP.

## 10. Transparencia sobre uso de IA

De acuerdo con el requerimiento R6 del enunciado, este proyecto incluye una nota de transparencia: se ha utilizado ChatGPT como apoyo para proponer estructura, documentacion, diagramas y una base de codigo. 
