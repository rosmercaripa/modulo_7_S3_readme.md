# Diseño de un Plan de Pruebas Automatizado en JMeter para Evaluar un sitio de pruebas WEB

## Contexto
Modelar y ejecutar con Apache JMeter el flujo completo de compra en BlazeDemo, aplicando parametrización
(CSV), correlación de valores dinámicos, assertions y reporte HTML, siguiendo buenas prácticas.


## Requerimientos
Sistema bajo prueba:
Sitio: https://blazedemo.com
Flujo de negocio:
1. Home: GET /
2. Buscar vuelo: POST /reserve.php (envía fromPort, toPort)
3. Seleccionar vuelo: POST /purchase.php (envía datos correlacionados del vuelo)
4. Completar compra: POST /confirmation.php (envía datos del pasajero)
Nota: No se permite “grabar” el flujo con proxy. Deben modelarlo manualmente.


##Material entregado
CSV: blaze_users_fixed.csv
Encabezados obligatorios (en este orden):
inputName,address,city,state,zipCode,cardType,creditCardNumber,creditCardMonth,creditCardYear,nameOnCard,fro
mPort,toPort

## Comando CLI
```
jmeter -n -t "C:\apache-jmeter-5.6.3\apache-jmeter-5.6.3\bin\my_scripts\BLAZEDEMO_MODULO_7_ACTIVIDAD_3.jmx" -l "E:\Documentos\Curso testing\modulo 7\clase 4\Modulo 7 - Actividad 3 - Rosmer - Caripá\results.jtl" -e -o "E:\Documentos\Curso testing\modulo 7\clase 4\Modulo 7 - Actividad 3 - Rosmer - Caripá\html-report"
```

##  Request Body de purchase.php TG Smoke

<img width="1917" height="1028" alt="image" src="https://github.com/user-attachments/assets/507ae085-e964-4df6-b4c5-2d2f0316677d" />

## Summary report TG Smoke

<img width="1903" height="1032" alt="image" src="https://github.com/user-attachments/assets/358c7c4d-9308-4372-bab3-42d0e8ff0143" />

## Criterios de aceptación
- Funcional: flujo completo sin errores; assertions en verde.
- Correlación: en POST /purchase.php → Request Body se ven valores reales (no ${variable} ni %24%7B…%7D).
- Rendimiento (referencia): p95 de “4. Completar Compra” < 2.5 s; Error % ≤ 1%; Throughput estable.

## Interpretación de resultados
- Funcionalidad: Assertions y requests pasaron (0% errores).
- Performance: Todos los pasos están muy por debajo del SLA (p95 < 2.5s).
- Estabilidad: Desviación estándar baja excepto en Home, pero dentro de límites.




















