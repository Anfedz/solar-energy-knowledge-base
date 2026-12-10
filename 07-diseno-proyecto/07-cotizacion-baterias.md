# Cotización de baterías para el SRNE ASP4865U140-H

> Consulta: 2026-11-10. Precios publicados en tiendas colombianas; confirmar IVA, stock y envío antes de comprar.
> Las baterías llevan 19 % de IVA, salvo que se tramite el certificado UPME (ver `02-marco-legal-y-regulatorio/incentivos-tributarios-upme.md`).

## 1. Qué exige el inversor (manual oficial SRNE, ASP 4–6,5 kW serie U, V1.1)
- **Batería:** 48 V nominal (rango 40–60 V). Admite litio LFP de 15 o 16 celdas (L15/L16), plomo-ácido o tipo definido por el usuario.
- **Sin batería:** puede funcionar sin ella (parámetro 08, opción "NOb – No battery") ✅.
- **Comunicación con el BMS:** por RS485 o CAN (parámetro 32). El protocolo se elige en el parámetro 33 entre:
  **PACE, Ruida, Aoguan, Oliter, Sunwoda, Daqin, SRNE (WOW), Pylontech (PYL) y Vilion**.
- **Carga:** máximo 140 A combinando solar y red (80 A desde la red), es decir ~6,7 kW a 48 V. Una batería de 5 kWh se llena en pocas horas de sol.
- **Por qué importa la comunicación:** con BMS conectado, el inversor lee el % de carga real y limita la corriente según lo que pida la batería. Sin comunicación se puede usar por voltaje (modo L16), pero es menos preciso.
- **Regla práctica:** comprar una batería cuyo BMS hable el **protocolo Pylontech** (el más común) o el de SRNE, y **pedir al vendedor que confirme por escrito la compatibilidad con el SRNE ASP**.

Fuente: [SRNE, manual ASP 4–6,5 kW serie U V1.1](https://www.srnesolar.com/userfiles/files/2025/09/01/ASP%204-6.5KW%20%20U%20series_solar%20storage%20inverter_V1.1.pdf), parámetros 08, 32 y 33, y hoja de datos.

## 2. Opciones (LiFePO4 de 48–51,2 V)

| Batería | kWh | Precio COP | COP/kWh | Garantía | Comunicación con SRNE | Tienda |
|---|---|---|---|---|---|---|
| **Pylontech US2000C** | 2,4 | 2 403 800 | 1,00 M | — | ✅ Pylontech, nativo | [Autosolar](https://autosolar.co/baterias-de-litio-48v) |
| **Pylontech US3000C** | 3,55 | 3 991 600 (en stock) | 1,12 M | vida de diseño 15 años | ✅ Pylontech, nativo (CAN/RS485) | [Solartex](https://solartex.co/tienda/producto/bateria-de-litio-us3000c-51-2v-74ah-pylontech) |
| **Pytes E-BOX 48100R** | 5,12 | 4 297 000 (en stock) | 0,84 M | **10 años** | ⚠️ CAN/RS485, "16 inversores compatibles" sin lista; confirmar protocolo Pylontech | [Solartex](https://solartex.co/tienda/producto/bateria-de-litio-e-box-48100r-51-2v-100ah-pytes) |
| Must LP16-48100 | 5,12 | 4 350 000 (con IVA) | 0,85 M | 5 años | ⚠️ protocolo seleccionable en pantalla; confirmar | [Ineldec](https://ineldec.com/producto/bateria-de-litio-lifepo4-100ah-48v-must/) |
| Must LP16-48100 | 5,12 | 5 624 250 | 1,10 M | 5 años | ⚠️ ídem | [Energía Solar](https://energiasolar.com.co/producto/bateria-de-litio-51-2v-100ah-must-lp16-48100-5-12kwh/) |
| Deye SE-F5 | 5,12 | 4 800 000 (con IVA) | 0,94 M | 5 años | ⚠️ confirmar (Deye suele usar protocolo Pylontech) | [Ineldec](https://ineldec.com/producto/bateria-de-litio-lifepo4-100ah-48v-deye/) |
| Felicity FLA-EU (100 Ah) | 5,12 | 4 930 000 | 0,96 M | hasta 10 años | ⚠️ confirmar | [ISAT Colombia](https://www.isatcolombia.co/producto/bateria-litio-48v-100ah/) |
| Tensite TS-L5000/LV | 4,8 | 5 052 690 | 1,05 M | — | ⚠️ sin dato | [Autosolar](https://autosolar.co/baterias-de-litio-48v) |
| **Felicity FLA48171-EU** | **8,75** | **6 743 314** | **0,77 M** | — | ⚠️ confirmar | [Autosolar](https://autosolar.co/baterias-de-litio-48v) |
| SRNE 51,2 V 100 Ah | 5,12 | 11 244 000 (con IVA) | 2,20 M | 3 años | ✅ SRNE, nativo | [Sunbits](https://sunbits.com.co/producto/bateria-100ah-51-2v-marca-srne/) |
| Pylontech US5000 | 4,8 | 12 749 999 | 2,66 M | — | ✅ | [Autosolar](https://autosolar.co/baterias-de-litio-48v) |

Las dos últimas aparecen solo como referencia: están muy por encima del mercado.

## 3. Combinaciones recomendadas

| Opción | Capacidad | Equipos | Costo de equipo | + instalación ⚠️ | Ahorro extra/año* | Se paga en |
|---|---|---|---|---|---|---|
| **A. Compatibilidad asegurada** | 7,1 kWh | 2 × Pylontech US3000C | 7,98 M | ~0,4 M | ~+1,9 M | ~4,4 años |
| A'. Arranque más barato, misma marca | 4,8 kWh | 2 × Pylontech US2000C | 4,81 M | ~0,4 M | ~+1,4 M | ~3,7 años |
| **B. Mejor precio con 10 años de garantía** | 5,12 kWh | 1 × Pytes E-BOX 48100R | 4,30 M | ~0,4 M | ~+1,5 M | **~3,2 años** |
| B+. Crecer después | 10,24 kWh | 2 × Pytes E-BOX | 8,59 M | ~0,4 M | ~+2,1 M | ~4,3 años |
| **C. Más kWh por peso** | 8,75 kWh | 1 × Felicity FLA48171-EU | 6,74 M | ~0,4 M | ~+2,1 M | ~3,4 años |

\* Con el plan de 9 am–3 pm y la sombra de árboles estimada (sección 10 del plan de implementación): +$0,79 M con 2,5 kWh, +1,48 M con 5 kWh, +2,0 M con 7,5 kWh y +2,13 M con 10 kWh. Los valores intermedios están interpolados.
La instalación cubre el cable de batería (~35–50 mm²), el breaker DC de ~160–200 A, el cable de comunicación y la configuración. Es un estimado ⚠️ que debe cotizar el instalador.

## 4. Recomendación
1. **Si quieres cero riesgo de compatibilidad:** Pylontech US3000C. Usa el protocolo Pylontech de forma nativa y el SRNE lo trae en su lista. Empieza con 1–2 módulos y agrega más del mismo modelo.
2. **Si quieres el mejor precio por kWh con buena garantía:** Pytes E-BOX 48100R (5,12 kWh, 10 años, en stock), **solo si Solartex confirma por escrito** que comunica con el SRNE ASP (protocolo Pylontech).
3. **Para llegar al óptimo de 7,5–10 kWh en una sola compra:** Felicity FLA48171-EU (8,75 kWh), confirmando el protocolo.
4. **No mezclar** marcas ni modelos en el mismo banco. Si vas a crecer, compra desde el inicio una marca que puedas repetir.
5. **Ubicación:** bajo techo, a la sombra y ventilada, junto al inversor. El calor es lo que más acorta la vida de la batería.

## 5. Preguntas para el vendedor
- ¿El BMS comunica con inversores **SRNE ASP** (protocolo Pylontech o SRNE, por CAN o RS485)? ¿Incluye el cable de comunicación?
- ¿El precio incluye IVA? ¿Hay stock en Barranquilla, o cuánto cuesta el envío a Sabanalarga?
- ¿Garantía en Colombia? ¿Con quién se tramita?
- ¿Cuántos módulos se pueden poner en paralelo y hasta cuándo seguirá disponible el modelo?

## 6. Elección según el consumo nocturno (consulta del 2026-11-10)
**Criterio del propietario:** buena garantía, buena relación precio/kWh, y que cubra **como mínimo la noche con las costumbres actuales**: cada aire 2–3 h, más iluminación y computadores.

Consumo de **5 pm a 7 am** (simulación `escenario_bateria_noche.js`, ajustada a las facturas e incluyendo nevera, congelador, módem y el inversor en vacío):

| Costumbre | Noche promedio | Mes más caluroso | Mes más fresco |
|---|---|---|---|
| Aires 3 h c/u | 9,0 kWh | 14,4 kWh | 5,3 kWh |
| Aires 2 h c/u | 7,7 kWh | 11,4 kWh | 5,1 kWh |

Energía útil ≈ capacidad × 90 % (profundidad de descarga) × 93 % (inversor). Así, 10,24 kWh nominales entregan ~8,6 kWh a la casa.

| Batería | Costo | Noches del año cubiertas (3 h / 2 h) | Pagas/año (3 h / 2 h) | Ahorro extra frente a sin batería | Se paga en |
|---|---|---|---|---|---|
| 1× Pytes 5,12 kWh | 4,30 M | 50 % / 58 % | 1,68 / 1,24 M | +1,6 M | 2,9 años |
| Felicity FLA48171 8,75 kWh | 6,74 M | 81 % / 91 % | 0,75 / 0,41 M | +2,5 M | 2,9 años |
| **2× Pytes E-BOX 48100R (10,24 kWh)** | **8,59 M** | **88 % / 97 %** | **0,52 / 0,25 M** | **+2,6–2,8 M** | **~3,3 años** |
| 3× Pylontech US3000C (10,65 kWh) | 11,97 M | 90 % / 98 % | 0,47 / 0,22 M | +2,6–2,8 M | ~4,5 años |
| 3× Pytes (15,36 kWh) | 12,89 M | 100 % | 0,13 / 0,06 M | +2,7–3,1 M | ~4,5 años |

Los tiempos de pago incluyen ~$0,4 M de instalación ⚠️.

**Recomendación: 2 × Pytes E-BOX 48100R (10,24 kWh, ~$8,6 M + instalación).**
- **Garantía:** 10 años del fabricante, la mejor del grupo.
- **Precio:** 0,84 M/kWh, de los mejores con garantía documentada.
- **Cobertura:** el 88–97 % de las noches del año. Solo en las noches más calurosas (11–14 kWh) entra algo de red al final.
- **Un tercer módulo** cubre el 100 %, pero suma solo ~$0,3–0,4 M/año por $4,3 M más: no se justifica al inicio. Se puede agregar después si hace falta.
- Con 2 módulos, la corriente disponible de la batería (~200 A) alcanza para los picos del inversor de 6,5 kW.
- ⚠️ **Condición:** Solartex debe confirmar por escrito que el BMS de Pytes comunica con el SRNE ASP (protocolo Pylontech por CAN o RS485).
- **Si no lo confirma:** 2 × Felicity FLA-EU 5,12 kWh (~9,9 M, hasta 10 años de garantía; confirmar el protocolo igual) o 3 × Pylontech US3000C (compatibilidad nativa, ~12 M).

**Medición recomendada para afinar:** leer el medidor de Air-e a las **5–6 pm** y a las **6–7 am** durante al menos 5–7 noches, anotando las horas de aire de cada noche. La diferencia es el consumo nocturno real.

## 7. Pytes E-BOX 48100R: ficha y verificación (consulta del 2026-11-10)

### 7.1 Ficha técnica oficial (Pytes, 2025)
| Dato | Valor |
|---|---|
| Química / voltaje | LiFePO4, 51,2 V nominal (rango 47,5–57,6 V) |
| Capacidad | 100 Ah = 5,12 kWh nominal; **4,608 kWh útiles** (90 % DoD) |
| **Corriente de carga/descarga recomendada y máxima continua** | **50 A (2,56 kW) por módulo** |
| Pico de descarga | 102 A (5,22 kW) durante 15 s |
| Comunicación | CAN / RS485 (el protocolo según el inversor se elige con interruptores DIP) |
| Eficiencia de ida y vuelta | 95 % |
| Ciclos | 6 000 |
| Temperatura de carga / descarga | 0–45 °C / −10–50 °C |
| Tamaño y peso | 440 × 620 × 117 mm (2,6U de rack), **51 kg** por módulo |
| Expansión | 16 módulos por grupo (81,9 kWh) |
| Certificaciones | UL9540, UL9540A, UL1973, IEC 62619, CE, UN38.3, CEC |
| Garantía | 10 años |

⚠️ Algunos revendedores publican 75–100 A continuos (otras revisiones del producto). Para el diseño se toma el dato oficial: **50 A por módulo**.

### 7.2 Implicaciones para la casa
- **Hay que poner mínimo 2 módulos.** Un solo módulo entrega como máximo ~2,56 kW continuos. De noche, con dos aires a la vez, más luces, TV o PC, nevera y congelador, el consumo puede pasar de 2,5–3,5 kW. Con **2 módulos** (≈ 5,1 kW continuos y ~10 kW de pico por 15 s) hay margen, incluido el arranque del Olimpo de velocidad fija.
- **Calor:** la garantía exige ambiente de **0–45 °C** en operación y **nunca más de 50 °C**. Bajo el techo de eternit, en la tarde, se puede pasar de 40 °C. La batería debe ir en el sitio **más fresco y ventilado** de la casa, lejos del techo y del sol, idealmente a 25–30 °C, que es donde más dura.
- **Rayos:** la garantía **excluye daños por rayo**, otra razón para que el sistema tenga DPS y puesta a tierra.
- **Montaje:** 51 kg por módulo. Requiere soporte o rack: Pytes ofrece el R-BOX para 2 módulos ⚠️ (preguntar precio).
- **Versión:** la generación nueva es la **48100R-C16**. Para combinarla con módulos anteriores se necesita un LV-Hub, así que conviene **comprar los 2 módulos de la misma versión y al mismo tiempo**.
- **No mezclar** con otras baterías: la garantía se pierde si se conecta con módulos de otro tipo.

### 7.3 Compatibilidad con el SRNE ASP ⚠️ (no confirmada)
- La lista oficial de Pytes (V1.1, 2025-05) incluye los **SRNE HF4850S80-H y HES4855S100-H** por **RS485** (DIP 101000, cable con pines 8B/7A). La lista europea incluye la serie **SRNE HF/HFP 48 V por CAN**.
- **La serie ASP no aparece.** El ASP admite los protocolos SRNE, PACE y Pylontech (parámetro 33), así que es probable que funcione con la misma configuración que los HF/HES. Aun así, **hay que confirmarlo**: pedir a Solartex o a Pytes (ess_support@pytesgroup.com) la configuración DIP y el cable para el ASP4865U140-H.
- Sin comunicación, la batería puede funcionar en modo por voltaje (L16), pero el inversor no conocería sus límites de 50 A.

### 7.4 Garantía en Colombia ⚠️
- El documento oficial de garantía (versión Europa) da **10 años o 6 000 ciclos al 90 % DoD (26,1 MWh), con 70 % de capacidad retenida**. Exige instalación por un profesional certificado y temperatura de operación de 0–45 °C, y excluye rayos, apertura del equipo y mezcla con otros módulos.
- Esa garantía dice "instalado en Europa". Solartex anuncia "10 años otorgados directamente por el fabricante". **Pedir por escrito** quién responde en Colombia y cómo se tramita.

### 7.5 Opinión de mercado
- **No se encontraron reseñas independientes con fallas reportadas.**
- **Lo que sí hay:** se vende ampliamente en EE. UU. y Europa con certificación UL9540 junto a inversores como Sol-Ark y Victron. Fuentes secundarias la describen como una opción de buen precio, con eficiencia real de 94,5–95 %.

### 7.6 Fuentes
- [Ficha técnica oficial Pytes E-BOX 48100R](https://pytesess.com/public/upload/20250319/3878cac27dd51f5e944cbf307c6116d5.pdf)
- [Lista de compatibilidad Pytes V1.1 2025-05](https://ressupply.com/documents/pytes/Pytes_Inverter_Compatibility_List.pdf)
- [Lista de compatibilidad Pytes, Europa](https://cdn.shopify.com/s/files/1/0549/8073/9127/files/Compatibility_List_of_Pytes_ESS_and_Inverters.pdf)
- [Garantía Pytes, Europa](https://cdn.shopify.com/s/files/1/0549/8073/9127/files/Terms_of_Warranty_for_Europe.pdf)
- [Solartex: precio y stock en Colombia](https://solartex.co/tienda/producto/bateria-de-litio-e-box-48100r-51-2v-100ah-pytes)
- Revendedores con otras cifras de corriente: [Current Connected](https://www.currentconnected.com/product/pytes-e-box-48100r), [Victron (ficha Pytes)](https://victronenergy.com/live/_media/battery_compatibility:pytes_battery_datasheet.pdf), [Solar Traders](https://www.solartraders.com/en/products/batteries/pytes-e-box-48100r)

## 8. Más opciones y comparación final (consulta del 2026-11-10)
**Requisitos:** compatible con el SRNE (idealmente protocolo Pylontech), ≥ 5 kW continuos para la noche, ~9–14 kWh, buena garantía y buen precio por kWh.

| Opción | kWh | Precio COP | COP/kWh | Garantía | Corriente continua | Protocolo / compatibilidad SRNE | Noches cubiertas* |
|---|---|---|---|---|---|---|---|
| **Felicity FLA48314-EU** (Autosolar, en stock) | **16** (95 % DoD) | **10 818 231** con IVA | **0,68 M** | **10 años**, 8 000 ciclos | ~160 A ≈ 8 kW ⚠️ (dato de revendedor) | Pylontech (según Felicity) ⚠️ confirmar con SRNE | ~100 % |
| **2 × Pytes E-BOX 48100R** (Solartex, en stock) | 10,24 | 8 594 000 | 0,84 M | 10 años, 6 000 ciclos | 2 × 50 A ≈ 5,1 kW | SRNE HF/HES en la lista; ASP no ⚠️ | 88–97 % |
| Felicity FLA48171-EU (Autosolar) | 8,75 | 6 743 314 | 0,77 M | ⚠️ sin dato | ⚠️ sin dato | Pylontech ⚠️ | 81–91 % |
| 2 × Must LP16-48100 (Ineldec, con IVA) | 10,24 | 8 700 000 | 0,85 M | 5 años | ⚠️ sin dato | Protocolo seleccionable ⚠️ | 88–97 % |
| 2 × Deye SE-F5 (Ineldec, con IVA) | 10,24 | 9 600 000 | 0,94 M | 5 años | ⚠️ | Deye suele usar protocolo Pylontech ⚠️ | 88–97 % |
| 3 × Pylontech US3000C (Solartex) | 10,65 | 11 974 800 | 1,12 M | ⚠️ sin dato en la tienda | ⚠️ | ✅ Pylontech, nativo | 90–98 % |
| Felicity LPBF48200-H (Autosolar) | 10 | 9 321 666 | 0,93 M | ⚠️ | ⚠️ | ⚠️ ficha con errores (dice "12 V") | — |
| Deye SE-G5.1 Pro / Dyness BX51100 / Dyness PowerBrick 14,3 kWh | — | sin precio en Colombia | — | 10 años | 100 A | Pylontech; Dyness incluye SRNE en su lista | — |

\* Con aires 2–3 h c/u de noche (sección 6).

**Lectura:**
1. **Felicity FLA48314-EU (16 kWh):** el **menor precio por kWh** (0,68 M), 10 años de garantía y 8 000 ciclos.
   - Cubre todas las noches, incluso las más calurosas, y deja margen para crecer (por ejemplo, un carro eléctrico).
   - Con ~160 A continuos ⚠️, maneja toda la carga nocturna con holgura.
   - **En contra:** pesa **122 kg** (va en el piso, se instala entre 2–3 personas), es una sola unidad y cuesta ~2,2 M más que 2 Pytes.
   - Ahorro estimado ~5,6 M/año (+~3,1 M frente a sin batería): se paga en ~3,6 años.
2. **2 × Pytes E-BOX 48100R (10,24 kWh):** la de **mejor retorno** (~3,3 años) y menor inversión con garantía de 10 años. Cubre el 88–97 % de las noches. Modular: se puede agregar un tercer módulo.
3. **Felicity FLA48171-EU (8,75 kWh, 6,7 M):** opción económica si la garantía resulta ser de 10 años. Cubre algo menos (81–91 %).
4. **Pylontech US3000C:** la única con compatibilidad nativa garantizada, pero la más cara por kWh.

**Recomendación según el criterio del propietario** (buena garantía, buen precio por kWh, cubrir la noche):
- **Primera opción: Felicity FLA48314-EU de 16 kWh,** si Autosolar confirma (a) la comunicación con el SRNE ASP por protocolo Pylontech, (b) la garantía de 10 años en Colombia y (c) la corriente continua de 160 A.
- **Si se prefiere menor inversión o modularidad:** 2 × Pytes E-BOX, con las mismas confirmaciones.
- **En ambos casos:** ubicación fresca y ventilada (≤ 45 °C; ideal 25–30 °C), DPS y puesta a tierra.

**Fuentes:**
- [Autosolar: Felicity FLA48314-EU](https://autosolar.co/baterias-de-litio/bateria-litio-felicity-solar-16kwh-512v-314a-fla48314-eu)
- [Solartech: 160 A continuos](https://solartech.eu/products/lifepo4-battery-fla48314-eu-16kwh-felicity-solar)
- [ENF: ficha FLA48314-EU](https://www.enfsolar.com/pv/storage-system-datasheet/18427)
- [Autosolar: Felicity LPBF48200-H](https://autosolar.co/baterias-de-litio/bateria-litio-felicity-solar-10kwh-512v-200a-lpbf48200-h)
- Felicity usa protocolo Pylontech: [lista de compatibilidad FLA (Solarbex)](https://solarbex.com/wp-content/uploads/2026/05/FLA48171-EU-Lista-Compatibilidad.pdf)
- [Deye SE-G5.1 Pro-B](https://www.solartraders.com/es/products/acumulador/sistema-de-acumulacion/deye-se-g5-1-pro-b)
- [Dyness BX51100, ficha](https://enertik.com/wp-content/uploads/sites/3/documentos/folletos/bx51100-datasheet.pdf)
- [Dyness PowerBrick](https://www.solartraders.com/es/products/acumulador/dyness-powerbrick)
- [Lista de compatibilidad Dyness (incluye SRNE)](https://enertik.com/wp-content/uploads/sites/3/documentos/folletos/dyness-compatible-list-lv-.pdf)

## 9. GreenPoint tipo rack, cotizada por el propietario (2026-11-10)
**Precios recibidos (COP):** 5 kWh por $4 200 000 y 10 kWh por $6 900 000. ⚠️ Falta confirmar si incluyen IVA, instalación y soporte. Ficha técnica en PDF (GreenPoint / GenixGreen, mayo de 2025):

| Dato | ESS-KS7-16100 | **ESS-KS6-16200** | ESS-KS3-16280 |
|---|---|---|---|
| Energía nominal | 5,12 kWh | **10,24 kWh** | 14,34 kWh |
| Capacidad | 100 Ah | 200 Ah | 280 Ah |
| Descarga máxima | 100 A | **150 A (~7,7 kW)** | 200 A |
| Ciclos | ≥ 6 000 (25 °C, 0,2C, 80 % DoD) | ídem | ídem |
| Temperatura de carga / descarga | 0–55 °C / −20–55 °C | ídem | ídem |
| Comunicación | RS485, USB, CAN; Wi-Fi opcional | ídem | ídem |
| Certificaciones | Pack: IEC 62619, UN38.3. Celdas: UL1642, IEC 62619, CE | ídem | ídem |
| Tamaño / peso | 440 × 440 × 132 mm / 44 kg | 468 × 475 × 235 mm / **81 kg** | 620 × 520 × 230 mm / 114 kg |
| Paralelo | hasta 16 | ídem | ídem |
| Garantía | **5 años** | 5 años | 5 años |
| Precio cotizado | 4,2 M (0,82 M/kWh) | **6,9 M (0,67 M/kWh)** | — |

**Lo destacable:** es la única opción, aparte de Pylontech, cuya ficha **lista SRNE entre las marcas compatibles**. Además tiene el mejor precio por kWh junto con la Felicity de 16 kWh, y tolera más calor (carga hasta 55 °C, frente a 45 °C de la Pytes).

**Comparación con las finalistas** (aires 2–3 h c/u de noche; ~0,4 M de instalación ⚠️):

| Opción | kWh | Precio | COP/kWh | Garantía | Corriente | SRNE en su lista | Noches cubiertas | Se paga en |
|---|---|---|---|---|---|---|---|---|
| **GreenPoint ESS-KS6-16200** | 10,24 | **6,9 M** | **0,67 M** | 5 años | 150 A | ✅ (la marca; el ASP no se nombra) | ~85–97 %* | **~2,7 años** |
| 2 × Pytes E-BOX 48100R | 10,24 | 8,6 M | 0,84 M | 10 años | 100 A | Otros SRNE sí, el ASP no | 88–97 % | ~3,3 años |
| Felicity FLA48314-EU | 16 | 10,8 M | 0,68 M | 10 años | ~160 A ⚠️ | Protocolo Pylontech ⚠️ | ~100 % | ~3,6 años |

\* Al 90 % de descarga entrega lo mismo que 2 Pytes (~8,6 kWh útiles). Si se limita al 80 % para cuidar los ciclos, unos 7,6 kWh (81–91 % de las noches).

**Lectura:**
- Para el criterio "buena relación precio/kWh + cubrir la noche", la **GreenPoint de 10 kWh es la opción más rentable**: cuesta 1,7 M menos que 2 Pytes con la misma capacidad, una sola unidad de 150 A, y declara compatibilidad con SRNE.
- **La diferencia es la garantía: 5 años frente a 10.**
  - Con ~2,7 años de retorno, la garantía cubre casi dos veces la recuperación de la inversión.
  - La vida esperada (6 000 ciclos, ~1 por día) es de más de 15 años si se cuida del calor.
  - Si la marca tiene **soporte local en Colombia**, los 5 años pueden valer tanto como 10 años de una marca sin representación local.
- **Si se prioriza la garantía larga:** Pytes 2× (10 años, +1,7 M) o Felicity 16 kWh (10 años, +3,9 M, más capacidad).

**Preguntas para el vendedor de GreenPoint:**
1. ¿El precio de $6,9 M incluye IVA, soporte o rack, cables y envío a Sabanalarga?
2. ¿Confirma por escrito la comunicación con el **SRNE ASP4865U140-H**? ¿Qué protocolo (SRNE, PACE o Pylontech) y qué cable?
3. ¿La garantía de 5 años es por años o por ciclos? ¿Quién la atiende en Colombia y dónde? ¿Hay capacidad mínima garantizada (por ejemplo, 70–80 %)?
4. ¿La corriente continua es de 150 A (la ficha dice "Max. Discharge Current" y en otra parte "1C/1C continual")?
5. ¿Desde cuándo vende la marca en Colombia? ¿Tiene referencias de instalaciones?

### 9.1 Comparación de los 3 modelos GreenPoint (consulta del 2026-11-10)
Simulación hora a hora del sistema elegido con el horizonte de árboles (`escenario_greenpoint_3_modelos.js`). Se usa **80 % de descarga**, que es la condición de los 6 000 ciclos de la ficha.

| Costumbre nocturna | Noche promedio | 5,12 kWh | 10,24 kWh | 14,34 kWh |
|---|---|---|---|---|
| Aires 3 h c/u | 8,9 kWh | cubre 44 % · paga 1,85 M · +1,42 M | cubre 83 % · paga 0,69 M · +2,58 M | cubre 97 % · paga 0,27 M · +3,00 M |
| Aires 2 h c/u | 7,7 kWh | 52 % · 1,41 M · +1,40 M | 92 % · 0,37 M · +2,44 M | 103 % · 0,10 M · +2,70 M |
| Hoy (Aire 3 toda la noche) | 9,2 kWh | 43 % · 1,92 M · +1,43 M | 81 % · 0,75 M · +2,59 M | 96 % · 0,31 M · +3,04 M |
| Plan 9–15 + Aire 3 5 h | 6,5 kWh | 61 % · 0,84 M · +1,35 M | 97 % · 0,09 M · +2,10 M | 99 % · 0,06 M · +2,14 M |

"Paga" = lo que se pagaría a Air-e al año por energía y alumbrado; "+X" = ahorro extra frente a no tener batería. Al 90 % de descarga, cada modelo cubre ~5 puntos más.

**Se paga en** (con ~0,4 M de instalación ⚠️), con aires 2–3 h:
- **5 kWh:** (4,2 + 0,4) / 1,4 ≈ **3,2 años**;
- **10 kWh:** (6,9 + 0,4) / 2,5 ≈ **2,9 años**.

**¿Cuánto debería costar la de 15 kWh para que valga la pena?**
- Frente a la de 10 kWh, la de 15 kWh agrega **+0,26–0,45 M/año** con las costumbres actuales y casi nada (+0,04 M) con el plan de 9 am–3 pm.
- **Para que esa diferencia se pague dentro de los 5 años de garantía,** la de 15 kWh debería costar **como máximo ~$8,2–9,1 M**: 6,9 M + 5 años × 0,26–0,45 M.
- **Al mismo precio por kWh que la de 10** (0,67 M/kWh), costaría ~$9,6 M, y la diferencia tardaría **6–10 años** en pagarse.
- **Argumentos a favor de la de 15 kWh:**
  - **Degradación:** después de 5–8 años una batería puede quedar en ~80–85 % de su capacidad. La de 10 kWh se acercaría a la cobertura de una de 8,5 kWh; la de 15 kWh mantiene margen.
  - **Noches muy calurosas,** cargas futuras (por ejemplo, un carro eléctrico) y cortes largos.
  - **Más potencia:** 200 A frente a 150 A.
- **En contra:** pesa 114 kg y es más cara.

**Conclusión:**
- La **10 kWh** es el punto óptimo de costo/beneficio.
- La **15 kWh** solo conviene si la cotizan por **≤ ~$8,5–9 M**, o si se valora el margen para el futuro.
- La **5 kWh** no alcanza para la noche con las costumbres actuales.

### 9.2 ¿En qué escenarios no alcanza la batería de 10 kWh? (consulta del 2026-11-10)
Simulación día por día con 5 años de clima (`escenario_bateria10_dia_a_dia.js`). Batería de 10,24 kWh al 80 % de descarga: **~7,8 kWh útiles por noche**. Noche = 5 pm a 7 am.

| Mes de consumo | Noche típica (aires 2 h / 3 h / hoy) | Noches en que **no alcanza** (2 h / 3 h / hoy) | Lo que falta esas noches |
|---|---|---|---|
| Oct | 6,8 / 7,5 / 7,7 kWh | 9 % / 28 % / 31 % | ~1 kWh |
| Nov | 6,0 / 6,4 / 6,4 | 1 % / 2 % / 2 % | ~1,3 kWh |
| Dic | 6,7 / 7,4 / 7,5 | 4 % / 12 % / 17 % | ~1 kWh |
| Ene | 6,3 / 6,9 / 7,0 | 0 % / 1 % / 1 % | ~0,5 kWh |
| **Feb** | 9,4 / 11,4 / 11,7 | **96 % / 100 % / 100 %** | 2,2–4,4 kWh |
| Mar | 5,1 / 5,3 / 5,4 | 0 % | — |
| **Abr** | 8,2 / 9,7 / 10,0 | 35 % / 97 % / 100 % | 1,3–2,3 kWh |
| **May** | 8,7 / 10,4 / 10,7 | 97 % / 98 % / 100 % | 1,3–3,2 kWh |
| **Jun** | 7,6 / 8,8 / 9,0 | 25 % / 97 % / 100 % | ~1,1–1,3 kWh |
| **Jul** | 11,4 / 14,4 / 14,9 | **100 %** | **4,8–8,3 kWh** |
| **Ago** | 9,7 / 11,9 / 12,2 | 98 % / 100 % / 100 % | 2,6–5,1 kWh |
| Sep | 6,7 / 7,5 / 7,6 | 13 % / 29 % / 30 % | ~2,7–4,4 kWh |
| **Año** | — | **40 % / 55 % / 56 %** | — |

Los meses de consumo se deducen de las facturas: el mes de cada factura corresponde al consumo del mes anterior. Los meses más calurosos coinciden con las facturas más altas: mar, may–sep de 2026.

**Cuándo no alcanza:**
1. **Meses de calor con uso intenso de aire** (en estas facturas: feb, abr–ago). Las noches piden 9–15 kWh y la batería entrega ~7,8. Falta casi todas las noches, en promedio 1–5 kWh, y hasta ~8 kWh en el mes más caluroso.
2. **El Aire 3 encendido toda la noche** (8 h) se comporta igual que 3 h por aire: es el caso más exigente.
3. **Días nublados:** la batería no termina de llenarse y esa noche cubre menos. En temporada de lluvias (oct–nov) pesa más.
4. **Cortes de luz largos con aires prendidos:** la batería solo tiene ~7,8 kWh. Solo con las cargas críticas (nevera, congelador, módem, PC, ~0,3–0,5 kW) dura 15 h o más.
5. **Con los años:** al bajar al ~80–85 % de capacidad (5–8 años) entrega ~6,5 kWh por noche.

**Cuándo sí alcanza:** en los meses frescos o lluviosos (oct–ene, mar, sep), cuando la noche pide 5–7,5 kWh, cubre casi todas las noches.

**Qué pasa cuando no alcanza:** no hay apagón. El SRNE pasa la casa a la red de Air-e cuando la batería llega a su mínimo, y solo se paga lo que faltó: ~1–8 kWh, unos $1 000–8 500 por noche.

**Cómo reducir las noches cortas:**
- Usar la batería hasta el 90 % (entrega ~8,8 kWh).
- Preenfriar las alcobas de 1 a 3 pm para usar menos aire de noche.
- Pasar a la de 15 kWh (~11 kWh útiles), que aun así se quedaría corta en las noches más calurosas (más de 11 kWh).

## 10. Felicity FLA48314-EU: ficha y manual oficiales revisados (2026-11-23)
Documentos compartidos por el propietario: ficha técnica FLA-EU y manual del usuario FLA48314-EU (rev. 1.0, abril de 2026).

### 10.1 Datos verificados
| Dato | Valor oficial |
|---|---|
| Energía / voltaje | 16 kWh, 51,2 V (44,8–57,6 V) |
| **Corriente continua de carga/descarga** | **160 A** (varía con la temperatura y el % de carga); pico de 300 A por 15 s; 8 000 W |
| Descarga | **≥ 95 %** (≈ 15,2 kWh útiles) |
| **Ciclos** | **≥ 8 000** (25 °C, 0,5C, **90 % de descarga**, 70 % de capacidad al final) |
| Temperatura de carga / descarga | 0–55 °C / −20–55 °C; **ideal 20–30 °C** |
| Comunicación | RS485 / CAN; Wi-Fi y Bluetooth incorporados |
| Protección | BMS, breaker, **fusible externo reemplazable**, **extinción de incendios por aerosol**; IP21 |
| Instalación | **En el piso, con ruedas**; 121,5 kg; 435 × 880 × 247 mm |
| Garantía | **10 años (7+3)** según la política de Felicity v5.0: reparación o reemplazo en los años 1–7 y solo inspección gratuita en los años 8–10 (ver §13.4) |
| Certificación | **Solo UN38.3** ⚠️ (no figuran IEC 62619 ni UL) |
| Expansión | hasta 15 en paralelo (240 kWh) |

### 10.2 Compatibilidad con el SRNE ASP4865U140-H
- El manual **no trae lista de inversores compatibles** ni selección de protocolo en pantalla. ✅ **Actualización (2026-12-02):** la lista oficial de compatibilidad de Felicity ("Inverter Compatibility List", pág. 9/10 de un documento de Felicity compartido por el propietario) **incluye SRNE** entre los inversores compatibles con sus baterías LiFePO4 de bajo voltaje. Felicity indica en otros documentos que usa **protocolo Pylontech**. El SRNE admite **PYL** (parámetro 33, página 48 del PDF de su manual).
- **Los pines del conector no coinciden** (manual Felicity, pág. 16; manual SRNE, sección 6.4, pág. 56 del PDF), así que hace falta un **cable personalizado**:

| Señal | Batería Felicity (RJ45) | SRNE ASP (RJ45) |
|---|---|---|
| CAN-H | pin 4 (CANH-PCS) | pin 4 |
| CAN-L | pin 3 (CANL-PCS) | **pin 5** |
| RS485-B | pin 5 | **pin 1** (u 8) |
| RS485-A | pin 6 | **pin 2** (o 7) |

- **Configuración sugerida en el SRNE:**
  - 08 = L16 (LFP de 16 celdas) en lugar de NOb;
  - 32 = CAN (o 485 con el cable correspondiente);
  - 33 = PYL.
  - El cable azul "para otras marcas" que trae la caja puede servir, pero **hay que verificar su orden de pines** ⚠️.
- **Si no hay comunicación** (Apéndice I del manual): carga máxima y flotación a 57,6 V, corriente máxima 160 A × N, corte a 48 V. Cargar a 80 A constantes hasta 57,6 V y luego a 57,6 V hasta que la corriente baje a 14 A.

### 10.3 Instalación según el manual
- **Lugar:** interior, sin sol, viento ni polvo; lejos del mar y de humedad alta; piso **plano y nivelado**; sin materiales inflamables.
- **Puesta a tierra:** el manual pide **menos de 1 Ω**. Es más exigente que lo usual; revisar la malla de tierra.
- **DIP para una sola batería:** **1 y 5 en ON**.
- **Encendido:** inversor → breaker de la batería en ON → botón de la batería.
- **Apagado:** inversor → mantener el botón 3 s → breaker en OFF.
- **Incluye:** 2 cables de potencia de 50 mm² (160 A), cable RS485 gris (para inversores Felicity), cable azul (otras marcas), cable negro (paralelo), terminales para cables personalizados y fusible de repuesto.
- **Precauciones:**
  - no mezclar con otras baterías;
  - recargar en menos de 18 h si se descarga por completo;
  - en almacenamiento, recargar cada 6 meses por encima del 80 %;
  - no usar con controladores PWM.

### 10.4 Comparación actualizada
| Opción | Precio | Útil aprox. | Ciclos | Garantía | Certificación | Compatibilidad con SRNE |
|---|---|---|---|---|---|---|
| **Felicity FLA48314-EU 16 kWh** | 10,8 M (con IVA, Autosolar) | ~15,2 kWh | **8 000 al 90 %** | **10 años** | UN38.3 | Protocolo Pylontech + cable personalizado ⚠️ |
| GreenPoint ESS-KS6-16200 10 kWh | 6,9 M (cotizada) | ~8–9 kWh | 6 000 al 80 % | 5 años | IEC 62619, UN38.3 | SRNE en su lista de marcas |
| 2 × Pytes E-BOX 48100R | 8,6 M | ~9,2 kWh | 6 000 al 90 % | 10 años | UL9540, UL1973, IEC 62619 | SRNE HF/HES en su lista; ASP no |

**Lectura:**
- La Felicity ofrece **la mayor capacidad, la mejor vida en ciclos y 10 años de garantía**, al menor precio por kWh útil (~0,71 M por kWh útil). Cubre todas las noches, incluso las más calurosas.
- **En contra:** solo tiene certificación de transporte, la comunicación con el SRNE requiere un cable hecho a medida (riesgo de configuración) y pesa 121,5 kg.

### 10.5 Configuración del SRNE al instalar la batería (con y sin cable de comunicación) — 2026-11-23
- ⚠️ **Cambiar el modo de salida 01 de SUB a SBU.** En SUB y UTI el manual dice *"the battery is discharged only when off the grid"*: la batería solo serviría de respaldo. En **SBU** la casa usa primero la solar, luego la batería y al final la red.
- **Con cable de comunicación** (recomendado):
  - 08 = L16; 32 = CAN (o 485); 33 = PYL.
  - El paso entre batería y red se controla por % de carga: **61** = pasar a la red (por ejemplo 10–20 %) y **62** = volver a la batería (por ejemplo 90–100 %). Solo funciona con BMS comunicado.
  - Además se ve el % de carga en la pantalla y el inversor respeta los límites del BMS.
- **Sin cable** (permitido por Felicity, Apéndice I):
  - 08 = USER (o L16); 07 = 80 A; 09 = 57,6 V; 11 = 57,6 V (o algo menos para cuidar la batería ⚠️); 12 y 15 ≈ 48 V; 14 ≈ 49 V ⚠️.
  - El paso entre batería y red se controla por **voltaje**: **04** ≈ 48,5–49 V ⚠️ y **05** ≈ 55–57,6 V ⚠️. Es impreciso por la curva plana del LFP.
  - No se ve el % de carga en el SRNE, y la batería se protege cortando por su cuenta.
- Manual SRNE: parámetros 01 y 04–07 en la pág. 44 del PDF; 08–15 en la pág. 45; 32–33 en la pág. 48; 60–62 en la sección de ajustes de SOC.

## 11. Oferta Powertek Solar, Black Week del 23 al 27 de noviembre de 2026 (captura del propietario, 2026-11-24)
| Felicity (Powertek) | Antes | **Oferta** | COP/kWh |
|---|---|---|---|
| **16 kWh 48 V** (de piso con ruedas: FLA48314-EU o FLB48314TG1 ⚠️ confirmar) | 7 125 000 | **6 600 000** | **0,41 M** |
| 5,12 kWh 48 V | 3 125 000 | 2 760 000 | 0,54 M |
| 2,56 kWh 12 V / 1,28 kWh 12 V | — | 1 680 000 / 840 000 | (12 V: no sirven para el SRNE de 48 V) |

- **Lectura:** la Felicity de 16 kWh a **$6,6 M** es la **mejor opción de todo el análisis**.
  - Cuesta menos que la GreenPoint de 10 kWh (6,9 M), con 60 % más capacidad (~15 kWh útiles), 10 años de garantía frente a 5, y 8 000 ciclos.
  - Cubre ~100 % de las noches. Se paga en **~2,4 años** (~2,7 si el IVA va aparte: 6,6 M × 1,19 ≈ 7,85 M).
- **Vendedor:** Powertek Solar, aparentemente de Cali. Figura en publicaciones como distribuidor autorizado de Canadian Solar y vendedor de Deye. No se encontró sitio web oficial ⚠️.
- **Confirmar antes de comprar:** referencia exacta, IVA, flete Cali → Sabanalarga (~122 kg), garantía de 10 años en Colombia y quién la atiende, y cables incluidos (2 de 50 mm² y los de comunicación).
- **Tiempos:** se puede comprar para asegurar el precio, pero **conectarla después de resolver el ruido del inversor**. Guardada: lugar fresco y seco, recargar cada 6 meses por encima del 80 %.
- **Fuentes de referencia del modelo:**
  - [Felicity FLA48314-EU (NKON)](https://www.nkon.nl/en/felicity-fla48314-eu-16kwh.html)
  - [Felicity FLB48314TG1 (Solar Traders)](https://www.solartraders.com/es/products/acumulador/felicity-solar-flb48314tg1)
  - [Manual FLB48314TG1 (Solarbex)](https://solarbex.com/wp-content/uploads/2026/03/Manual-Felicity-16-kW-51.2-V-FLB48314TG1-7.pdf)

### 11.1 Confirmación del producto y química (2026-11-24)
- **Página de Powertek:** https://www.powerteksolar.com/producto/bateria-de-litio-16kwh-48v-felicity-solar/ (la única batería de 16 kWh de su listado).
  - Referencia **FLA48314-EU**. La ficha técnica y el manual revisados en la §10 se descargaron de ahí.
  - Garantía de 10 años (no dice quién la da).
  - **La página no muestra precio ni si incluye IVA.**
  - Tienda en **Yumbo (Valle)**: Cra 32 No 9-71 Bod 5, Arroyohondo; tel. +57 (602) 6941094, WhatsApp +57 315 492 1329, info@powerteksolar.com.
- **Precio:** oferta $6,6 M; sin descuento $7 125 000.
  - Aun sin descuento: **~0,47 M por kWh útil**, frente a ~0,80 de la GreenPoint de 10 kWh y ~0,93 de 2 Pytes.
  - Sigue siendo **la mejor opción**. Se paga en ~2,5 años, con instalación y flete.
- **Química:** el **LiFePO4 (LFP)** es la mejor opción residencial hoy.
  - Frente al plomo-ácido: hay que comprar el doble de capacidad, dura 3–5 años con calor y sale más caro por kWh entregado.
  - Frente al NMC: menor seguridad térmica, menos ciclos y más sensible al calor.
  - Sodio-ion: tecnología emergente, poca oferta en Colombia ⚠️.
  - De flujo: solo para instalaciones comerciales.
  - Detalle técnico en `04-tecnico-cientifico/baterias-tecnologia-y-vida-util.md`.
- **Vida útil estimada:** con ~0,45–0,6 ciclos por día, los 8 000 ciclos equivalen a 36–48 años. En la práctica la limita el **envejecimiento por tiempo y calor**: **12–15 años o más** si se ubica en un lugar fresco (20–30 °C). Fin de vida = 70 % de capacidad (~11 kWh).

## 12. GreenPoint serie ES-BOX12: ficha compartida por el propietario (2026-12-01)
| Modelo | Energía | Capacidad | Corriente máx. carga/descarga | Peso | Energía procesada (límite) |
|---|---|---|---|---|---|
| ES-BOX12 | 5,12 kWh | 100 Ah | 100 A | 51 kg | 11 MWh |
| ES-BOX12 PLUS | 10,24 kWh | 200 Ah | 150 A | 90 kg | 22 MWh |
| ES-BOX12 MAX | 14,34 kWh | 280 Ah | 200 A | 122 kg | 31 MWh |
| **ES-BOX12 MAX+(G)-B04** | **16,08 kWh** | **314 Ah** | **200 A** | 122 kg | 35 MWh |

- **Comunes a todos:**
  - LFP de 51,2 V; carga a 56,8 V; corte a 44,8 V.
  - **> 8 000 ciclos** (25 °C, 0,5C, 90 % de descarga, 65 % de capacidad al final).
  - Carga de 0–55 °C; RS485/CAN; hasta 16 en paralelo; pantalla táctil; Wi-Fi y breaker opcionales.
  - **Garantía de 5 años.**
- **Certificaciones:**
  - Batería completa: **CEI 0-21, CE, IEC 62619, UL1973 (Intertek)**, MSDS, UN38.3.
  - Celdas: UL1642, IEC 62619.
  - Es **mejor que la Felicity** (solo UN38.3) y que la GreenPoint de rack ESS-KS (IEC 62619).
- **Frente a la Felicity FLA48314-EU (16 kWh):**
  - **La ES-BOX12 gana en** certificaciones de seguridad y en corriente (200 A frente a 160).
  - **La Felicity gana en** garantía (10 años frente a 5) y en el fin de vida de los ciclos (70 % frente a 65 %).
  - **El límite de 35 MWh no restringe:** el uso estimado es de ~2,4–3,3 MWh/año.
- **Precio:** ⏳ no informado. Referencia: Emergente publicaba la ES-BOX12 de 5,12 kWh a ~$9,6 M (muy cara).
  - **Criterio:** la ES-BOX12 de 16 kWh vale la pena si cuesta **≤ ~$7,5–8 M**. Si no, la Felicity a $6,6–7,1 M sigue siendo la mejor relación precio/beneficio.
- **Compatibilidad con el SRNE:** la ficha dice "compatible con múltiples marcas de inversores", sin lista ⚠️. Pedir confirmación escrita, protocolo y cable.

### 12.1 Precios recibidos y decisión (2026-12-01)
> ⚠️ **Precios superados.** Cotizaciones vigentes del 2026-12-02 en §13.6: Felicity FLA48314-EU **$6 840 000 + IVA + ~$430 000 de envío ≈ $8 569 600**; GreenPoint **$9 000 000 con IVA + $350 000 = $9 350 000**.

| | Felicity FLA48314-EU (Powertek) | GreenPoint ES-BOX12 MAX+(G)-B04 |
|---|---|---|
| Precio | **$7,1 M + IVA ≈ $8,45 M** (el Black Week fue de $6,6 M + IVA ≈ $7,85 M) | **$9 450 000** (⚠️ confirmar si incluye IVA; si no, ≈ $11,25 M) |
| COP/kWh | ~0,53 M | ~0,59 M (con IVA incluido) |
| Garantía | **10 años** | 5 años |
| Certificaciones | UN38.3 | **IEC 62619, UL1973 (Intertek)**, CE, CEI 0-21, UN38.3 |
| Corriente | 160 A | 200 A |
| Seguridad incorporada | Extinción por aerosol, breaker, fusible | Breaker opcional |

- **Si la GreenPoint incluye IVA** (diferencia ~$1 M): **recomendación, Felicity** por precio y garantía de 10 años. Los años 6–10 de garantía valen más o menos lo mismo que la diferencia. La GreenPoint, solo si se prioriza la certificación de seguridad independiente.
- **Si la GreenPoint es más IVA** (~$11,25 M): Felicity, sin duda.
- **Pendiente:** confirmar el IVA de la GreenPoint; pedir a Powertek el precio del Black Week; compatibilidad escrita con el SRNE, garantía en Colombia y flete.
- **Envío (2026-12-01):** ~$300 000 para la Felicity (**confirmado por el propietario**), despachada desde Yumbo. Totales: Felicity ≈ $8,75 M frente a GreenPoint ≈ $9,45 M (si incluye IVA y el envío). La diferencia es de ~$0,7 M y **se mantiene la recomendación de la Felicity** por la garantía de 10 años.

## 13. GoodWe GW16.1-BAT-LV-G10 y clasificación de marcas (2026-12-01)
**GoodWe GW16.1-BAT-LV-G10** (serie Lynx A G4):
- 16,1 kWh (314 Ah), ≥ 14,9 kWh útiles, 51,2 V.
- Carga/descarga máxima 157/200 A.
- **IP65** (exterior), ≤ 122 kg, comunicación CAN, carga 0–55 °C.
- **Ampliación:** debe hacerse dentro del año siguiente a la fabricación; después requiere la unidad de paralelo GW12/2-MPU-LV-G10.
- ⚠️ **Compatibilidad con el SRNE ASP no encontrada.** La tabla de GoodWe lista inversores GoodWe; probablemente habría que usarla sin comunicación.
- Precio: ⏳.
- **Fuentes:**
  - [GoodWe Lynx A G4 16 kWh](https://en.goodwe.com/lynx-a-g4-series-16kwh)
  - [Ficha Lynx A G4 (ENF)](https://www.enfsolar.com/pv/storage-system-datasheet/18208)

**Clasificación por gamas** (criterio propio; no hay lista oficial para baterías):
- **Alta:** BYD, Huawei, LG, Pylontech, GoodWe, Victron, Sungrow.
- **Media-alta:** Deye, Dyness, Pytes, Growatt.
- **Media:** Felicity, Must, SRNE.
- **Entrada / marca de distribuidor:** GreenPoint ⚠️ (fabricante no identificado; su ficha de rack menciona *"OEM & ODM support"* y un BMS *"GenixGreen"*), Tensite.

**Felicity frente a GreenPoint:**
- **Felicity es mejor como marca:** fabricante desde 2007 en Guangzhou, ~1 800–2 000 empleados y presencia en 150+ países (datos de la empresa); filial en Miami.
  - [Perfil ENF](https://www.enfsolar.com/felicitysolar)
  - [Felicity en Energy Storage News](https://www.energy-storage.news/industry-updates/felicitysolar-showcases-solar-and-energy-storage-solutions-at-140th-canton-fair/)
- **La GreenPoint ES-BOX12 es mejor en certificación** del producto (IEC 62619 + UL1973 de Intertek, frente a UN38.3).
- **Conclusión:** la Felicity sigue siendo la recomendada por marca, garantía de 10 años y precio (~$8,75 M con envío, frente a ~$9,45 M).

### 13.1 Ficha oficial GoodWe Lynx A G4 16 kWh (LATAM-ES V2.1, junio de 2026), compartida por el propietario
| Dato | Valor |
|---|---|
| Modelo | GW16.1-BAT-LV-G10 |
| Energía / útil | 16,1 kWh (314 Ah) / ≥ 14,9 kWh |
| Voltaje | 51,2 V (45,92–57,76 V) |
| Corriente continua | carga 157 A / descarga 200 A; potencia 8 kW de entrada / 10 kW de salida / 16 kW pico (15 s) |
| Ciclos | **≥ 10 000** |
| Temperatura | carga 0–55 °C, descarga −20–55 °C; humedad 5–95 % |
| Protección | **IP65**; separación termoeléctrica y aislamiento térmico entre celdas; **extinción por aerosol opcional** |
| Montaje | pared o piso; ruedas opcionales; ≤ 122 kg; ≤ 470 × 895 × 245 mm |
| Comunicación | **solo CAN** |
| Certificaciones | **IEC 62619, IEC 60730, IEC 63056, CE (EMC)**, UN38.3, MSDS |
| Expansión | hasta 30 en paralelo; no mezclar modelos o generaciones |
| Garantía | **no figura en la ficha** ⚠️ |

- **Compatibilidad:** la ficha dice *"Totalmente compatible con los inversores de baja tensión de GoodWe"*. No declara compatibilidad con SRNE, y es probable que no se comunique (funcionaría por voltaje).
  - ⚠️ Confirmar si la garantía aplica con un inversor de otra marca.
- **Lectura:** es la mejor batería del análisis en ciclos, certificaciones y protección. **Con el SRNE solo se justifica** si GoodWe o el vendedor confirman por escrito la compatibilidad y la garantía, y si el precio es ≤ ~Felicity + 1,5 M. Si no, se mantiene la **Felicity**.
- ⏳ **Pendiente:** precio con IVA y envío; garantía; compatibilidad con el SRNE ASP4865U140-H.
- **Garantía (2026-12-01):** el propietario informa que la GoodWe Lynx A G4 tiene **10 años de garantía**, igual que la Felicity. Con eso la GoodWe supera técnicamente a la Felicity. La decisión depende de (1) que la garantía aplique con un inversor SRNE, (2) la comunicación con el ASP4865U140-H y (3) el precio. Criterio: vale la pena si (1) se confirma por escrito y cuesta ≤ ~Felicity + 1,5–2 M.
- **Integración GoodWe ↔ SRNE (2026-12-01):** no hay protocolo declarado. Opciones:
  1. **Modo voltaje** (08 = USER, 01 = SBU). Voltajes y corriente según el manual de GoodWe (la ficha solo da 45,92–57,76 V; carga ≤ 157 A y el SRNE da máximo 140 A).
  2. **Probar CAN con protocolo Pylontech** (32 = CAN, 33 = PYL). Los pines 4 (CAN-H) y 5 (CAN-L) son los del **SRNE**; los de la GoodWe salen de su manual ⚠️. Si falla, el SRNE marca error 03 y se vuelve al modo voltaje.
  3. **Intermediario tipo Solar Assistant:** puede cambiar la prioridad del SRNE según el % de carga y la hora, si soporta la batería ⚠️.
  4. **Confirmar con GoodWe:** garantía con inversor SRNE, manual (pines y voltajes) y monitoreo propio (app SEMS).
  - **Criterio:** sin garantía confirmada con el SRNE, no comprar. Con garantía y precio cercano al de la Felicity, es una opción válida en modo voltaje. Si se prefiere lo simple, la Felicity (protocolo Pylontech ya soportado por el SRNE).

### 13.2 Precios iguales: GoodWe frente a GreenPoint (2026-12-02)
- El propietario informó que tiene **ambas a $9 300 000**. Se asumió que eran la GoodWe Lynx A G4 y la GreenPoint ES-BOX12. ❌ **Corregido:** eran la **GreenPoint y la Felicity** (ver §13.3). La comparación con la GoodWe sigue vigente si se cotiza.
- **A igual precio gana la GoodWe:** 10 años frente a 5 de garantía, ≥ 10 000 ciclos frente a > 8 000 (65 % al final), IEC 62619/60730/63056, IP65 y marca de gama alta.
- **Decisión:**
  - Si GoodWe confirma por escrito la garantía con un inversor SRNE → **GoodWe** (modo voltaje; probar CAN-PYL).
  - Si no → **Felicity** (~$8,75 M con envío en ese momento; **precio vigente del 2026-12-02: $6 840 000 + IVA + ~$430 000 ≈ $8 569 600**, ver §13.6; 10 años (7+3), protocolo Pylontech soportado).
  - La GreenPoint queda en tercer lugar por la garantía de 5 años.

### 13.3 Cotizaciones finales: Felicity frente a GreenPoint (2026-12-02)
> ⚠️ El precio de la Felicity de esta tabla ($7,5 M + IVA + $400 000) fue **superado** el mismo día por la cotización de §13.6 ($6 840 000 + IVA + ~$430 000).

| | **Felicity FLA48314-EU** (Powertek) | **GreenPoint ES-BOX12 MAX+(G)-B04** |
|---|---|---|
| Precio | $7 500 000 + IVA (19 %) = $8 925 000 | $9 000 000 con IVA |
| Envío | $400 000 | $350 000 |
| **Total con IVA** | **$9 325 000** | **$9 350 000** |
| Total sin IVA (con certificado UPME) | $7 900 000 | ≈ $7 913 000 (9 M ÷ 1,19 + envío) |
| Energía / útil | 16 kWh / ≈ 15,2 kWh (95 %) | 16,08 kWh / ≈ 14,5–15,3 kWh (90–95 %) ⚠️ |
| COP por kWh útil (con IVA) | ≈ $0,61 M | ≈ $0,62 M |
| **Garantía** | **10 años (7+3)**: 7 años efectivos (§13.4) | 5 años |
| Ciclos | ≥ 8 000 al 90 % (70 % al final) | > 8 000 al 90 % (65 % al final) |
| **Certificaciones** | Solo UN38.3 | **IEC 62619, UL1973 (Intertek)**, CE, CEI 0-21 |
| Corriente continua | 160 A | 200 A |
| Seguridad | Extinción por aerosol, breaker, fusible | Breaker opcional |
| Comunicación con el SRNE | Protocolo Pylontech (33 = PYL) con cable personalizado | "Múltiples marcas", sin lista ⚠️ |

- **Precio:** prácticamente igual (diferencia de $25 000, con o sin IVA). La Felicity subió frente al 2026-12-01 ($7,1 M → $7,5 M + IVA; envío $300 000 → $400 000).
- **Uso de la casa:** 160 A × ~51 V ≈ 8 kW; el SRNE carga a máximo 140 A y entrega 6,5 kW. Los 200 A de la GreenPoint no aportan nada con este inversor.
- **Detalle de la corriente (consulta del 2026-12-02):** potencia = V × A. 160 A × 51 V ≈ 8,2 kW; 200 A ≈ 10,2 kW.
  - Carga: el SRNE limita a 140 A (parámetro 07).
  - Descarga a 6,5 kW AC (η 93 % → ~7 kW DC): ~136 A a 51 V y ~150 A a 47 V; noche típica (2,5–3,5 kW): ~55–75 A.
  - Arranques: la Felicity admite 300 A durante 15 s.
  - El BMS puede reducir el límite con calor o carga baja. Sin cable de comunicación, poner **07 = 80 A** (Apéndice I del manual Felicity).
- **Recomendación: Felicity**, por la garantía más larga al mismo precio. ⚠️ Según la política oficial (§13.4), son **7 años efectivos** (los años 8–10 solo cubren inspección), no 10. La batería debería durar 12–15 años; con la Felicity, los años 6–10 quedan cubiertos.
- **La GreenPoint solo si** se le da más peso a la certificación independiente de seguridad (IEC 62619 / UL1973) que a 5 años más de garantía, o si su garantía la atiende alguien más cercano y confiable.
- **Mitigación para la Felicity:** instalar en un lugar fresco, ventilado y sin sol directo, con piso nivelado, breaker DC de 160 A y tierra (el manual pide < 1 Ω).
- **Antes de pagar (cualquiera de las dos):**
  1. Quién atiende la garantía en Colombia y cómo (¿se envía la batería de 122 kg a Cali?).
  2. Confirmación escrita de compatibilidad con el SRNE ASP4865U140-H y, si es posible, el cable de comunicación incluido.
  3. Factura con IVA discriminado. El IVA se podría recuperar con el certificado UPME (devolución hasta 5 años después, ver `02-marco-legal-y-regulatorio/incentivos-tributarios-upme.md`) ⚠️ consultar con contador.

### 13.4 Política de garantía oficial de Felicity y lista de compatibilidad (2026-12-02)
**Compatibilidad:** la lista oficial de Felicity (imagen compartida por el propietario, pág. 9/10) incluye **SRNE** entre los inversores compatibles con sus baterías LiFePO4 de **bajo voltaje** (48 V), junto con Deye, Growatt, Victron, GoodWe, Voltronic, MPP Solar y Sungrow, entre otros ✅. No especifica el modelo ASP ni el cable; el protocolo sigue siendo Pylontech (33 = PYL).

**Garantía:** *FelicitySolar Warranty Policy* v5.0 (10/06/2025), Guangzhou Felicity Solar Technology Co., Ltd. [P]
- **Plazo:** la serie **FLA-EU 48V** (incluye la FLA48314-EU) tiene **"10 years (7+3)"**: 10 años desde la instalación, pero **no más de 10 años y 3 meses desde la entrega** desde la fábrica o el almacén de ultramar.
- **Qué cubre cada tramo (§2.2):**
  - **Año 1:** si fallan las celdas, se **reemplazan por nuevas**.
  - **Años 2–7:** **reparación**; si no se logra, **reemplazo**.
  - **Años 8–10:** **solo inspección gratuita**, sin mano de obra ni repuestos (en Nigeria sí son gratis; en Colombia no).
  - **Lectura:** la garantía efectiva es de **7 años**, frente a 5 de la GreenPoint. La ventaja real es de 2 años, no de 5.
- **No promete capacidad retenida:** la política cubre "defectos". No dice "70 % a los 10 años" ni un límite de MWh. La pérdida normal de capacidad probablemente no se considera defecto ⚠️.
- **Forma de reemplazo:** Felicity elige si repara en fábrica, repara en un centro local o cambia por un equipo "de valor equivalente según modelo y **edad**". El resto de la garantía pasa al equipo de reemplazo.
- **Cómo reclamar:** a través del **proveedor** (Powertek), con la **tarjeta de garantía**, la **factura de compra e instalación** y la **puesta en marcha completada**. El proveedor envía el formulario a Felicity o a su socio autorizado. Felicity se reserva "la interpretación final".
- **Exclusiones relevantes para la casa:**
  - abrir la carcasa sin autorización, daño en el transporte;
  - instalación o puesta en marcha incorrecta, no seguir el manual;
  - **ventilación insuficiente**;
  - **fuerza mayor: rayos, sobretensión, tormenta, incendio** → instalar **DPS** en DC y AC y una buena puesta a tierra (el manual pide < 1 Ω). En la costa, con tormentas eléctricas, esta exclusión pesa.
- **Implicaciones:**
  1. Pedir a Powertek la **fecha de fabricación o despacho**: si la batería lleva meses en bodega, el plazo se acorta (límite de 10 años y 3 meses desde la entrega).
  2. Guardar la tarjeta de garantía, la factura y la constancia de instalación por un técnico (fecha de puesta en marcha).
  3. Preguntar si Powertek o Felicity tienen centro de servicio en Colombia, o si hay que enviar 122 kg a Cali o a China.
- **Comparación actualizada con la GreenPoint (mismo precio, ≈ $9,33–9,35 M):** Felicity 7 años efectivos y compatibilidad SRNE oficial, frente a GreenPoint 5 años y certificación IEC 62619/UL1973. **Se mantiene la Felicity**, con menor margen. ⏳ Pedir el documento de garantía de la GreenPoint para comparar condiciones (cobertura de celdas, capacidad retenida, quién atiende).
- **Fuentes:**
  - [FelicitySolar Warranty Policy v5.0 (Skansol)](https://usercontent.one/wp/www.skansol.dk/wp-content/uploads/2025/10/FelicitySolar-Warranty-Policy-%E3%80%9020251028%E3%80%91.pdf?media=1757965295)
  - [Misma política (Axilogi)](https://download.axilogi.com/felicity/other/FelicitySolar_Warranty_Policy.pdf)
  - [Misma política (Adeo)](https://media.adeo.com/media/5609716/media.pdf)
  - Versión anterior FelicityESS v3.0 (04/2024), que no listaba la FLA-EU: [dura-solar.de](https://dura-solar.de/media/09/c4/1e/1731574553/FelicitySolar-Garantiebedingungen.pdf)

### 13.5 Política de garantía de GreenPoint: búsqueda (2026-12-02)
- **No hay política de garantía publicada por GreenPoint** ni sitio oficial de la marca. GreenPoint funciona como **marca de importador o distribuidor en Colombia**. Cosostenible dice tener "importación directa" y "garantía de fábrica", sin documento [S].
- **El fabricante no está identificado.** La línea ES-BOX12 (MAX, MAX+, PLUS) también se vende como GenixGreen y Zwayn (Dongguan), y antes como CNBM/Dawnice. La ficha de rack de GreenPoint menciona un BMS "GenixGreen" ⚠️.
  - Las fichas del fabricante de la ES-BOX12 MAX dicen "10 años (según términos de garantía)" en una fuente y 5 años en otra [S]. Eso es lo que da la fábrica al importador, no necesariamente lo que el importador da al comprador.
- **Lo que ofrecen los vendedores colombianos de GreenPoint:**

| Fuente | Producto | Garantía publicada |
|---|---|---|
| Ficha ES-BOX12 compartida por el propietario | ES-BOX12 (todas) | **5 años** |
| [Emergente](https://www.emergente.com.co/producto/bateria-de-litio-para-paneles-solares-16kwh-green-point-51-2v-314ah) | **La misma de 16 kWh / 314 Ah** ($9 530 400 con IVA, antes $10 032 000; envío desde Bogotá) | **36 meses por defectos de fábrica**; "los gastos de envío por garantía corren por cuenta del cliente" |
| Emergente, Sunny Future, Volxum | Otras GreenPoint de litio (24 V, 48 V rack) | 3 años |
| Emergente | GreenPoint 12 V 200 Ah | 5 años (7 si se llena el formulario de instalación) |

- **No se encontró:** qué cubre (reparación o reemplazo, celdas), si garantiza capacidad retenida, ni las exclusiones.
- **Lectura:** la garantía real de la GreenPoint depende del vendedor: entre **3 y 5 años**, sin documento de fabricante y con el envío a cargo del cliente en al menos un caso. La Felicity tiene una política de fabricante publicada (§13.4): 7 años de reparación o reemplazo más 3 de inspección, y SRNE en su lista oficial de compatibilidad.
- **Aclaración del propietario (2026-12-02):** la batería que está considerando es la de la ficha oficial de GreenPoint ("Ficha técnica Batería litio Modular 51.2V 280Ah y 314Ah Serie BOX12 – GREENPOINT", jul-2026), la misma revisada en §12. Esa ficha es de la propia marca y dice:
  - **"Garantía: 5 años (bajo los términos de garantía)"** y **"Garantía estándar de 5 años"**;
  - **energía procesada de 35 MWh** para la ES-BOX12 MAX+(G)-B04. Probablemente es el límite de garantía: 5 años o 35 MWh, lo que ocurra primero ⚠️. Con el uso estimado de ~2,4–3,3 MWh/año, en 5 años se procesan ~12–17 MWh, así que **el límite no se alcanza**;
  - la portada dice "carga y descarga continua 1C/1C" (314 A), pero la tabla dice **200 A**. Vale la tabla.
  - Se toma **5 años** como la garantía de la marca. Los 36 meses de Emergente son la condición de esa tienda. Los "términos de garantía" a los que remite la ficha **no están publicados** ⚠️.
- **Comparación final de garantía:** Felicity **7 años** de reparación o reemplazo + 3 de inspección (política publicada) frente a GreenPoint **5 años** (según su ficha; términos sin publicar).
- **Decisión:** se mantiene la **Felicity** (2 años más de cobertura real, política conocida, SRNE en su lista oficial). La GreenPoint queda cerca si el vendedor entrega **por escrito** los términos: 5 años con reemplazo, qué cubre, quién la atiende y quién paga el transporte (122 kg). Su ventaja sigue siendo la certificación IEC 62619/UL1973.
- **Fuentes:**
  - [Emergente: GreenPoint 16 kWh](https://www.emergente.com.co/producto/bateria-de-litio-para-paneles-solares-16kwh-green-point-51-2v-314ah)
  - [Emergente: GreenPoint 12 V 200 Ah](https://www.emergente.com.co/producto/bateria-de-litio-12v-200ah-lifepo4-greenpoint-2-56kwh)
  - [Sunny Future: GreenPoint 24 V](https://www.sunnyfuture.co/product/bateria-de-litio-24v-150ah-greenpoint/)
  - [Volxum: GreenPoint 48 V](https://www.volxumcolombia.com/producto/bateria-de-litio-48v-100ah-greenpoint-5kw/)
  - [Cosostenible: marca GreenPoint](https://cosostenible.com/marca/greenpoint/)
  - [Ficha BOX12 (fabricante)](https://cdn.shopify.com/s/files/1/0643/7925/7016/files/BOX12_Series_Datasheet_c9faddac-06a6-41fd-9b8f-15de5775211c.pdf)
  - [ENF: ES-BOX12 MAX GEN2](https://www.enfsolar.com/pv/storage-system-datasheet/19164)

### 13.6 Precio actualizado de la Felicity (2026-12-02)
- **Cotización recibida por el propietario:** "FLA48314-EU 16KWH 48V 8000 CICLOS 90% DOD FELICITY SOLAR **$6.840.000 + IVA**". Envío a Sabanalarga **~$430 000** (aproximado).
- Reemplaza la cifra de $7,5 M + IVA + $400 000 de §13.3.

| | **Felicity FLA48314-EU** | GreenPoint ES-BOX12 MAX+(G)-B04 |
|---|---|---|
| Precio | $6 840 000 + IVA (19 %) = $8 139 600 | $9 000 000 con IVA |
| Envío | ~$430 000 | $350 000 |
| **Total con IVA** | **≈ $8 569 600** | **$9 350 000** |
| Total sin IVA (certificado UPME) | ≈ $7 270 000 | ≈ $7 913 000 |
| COP por kWh útil (con IVA) | **≈ $0,56 M** (15,2 kWh) | ≈ $0,62 M (~15 kWh) |
| Garantía | **7 años** de reparación o reemplazo + 3 de inspección (política publicada) | 5 años (ficha; términos sin publicar) |
| Compatibilidad con el SRNE | **En la lista oficial de Felicity** | "Múltiples marcas" |
| Certificaciones | UN38.3 | **IEC 62619, UL1973** |

- **La Felicity sale ~$780 000 más barata** (≈ 8 %), con más garantía y compatibilidad oficial con el SRNE.
- **Recomendación: Felicity FLA48314-EU.** La única ventaja de la GreenPoint es la certificación de seguridad.
- **Antes de pagar:**
  1. Confirmar que el precio es de la **FLA48314-EU** (de piso, con ruedas, 160 A).
  2. Confirmar el **valor final del envío** (~$430 000 aproximado) y si incluye entrega en la casa (122 kg).
  3. Pedir la **fecha de fabricación o despacho** (la garantía vence a los 10 años y 3 meses de la entrega desde fábrica).
  4. Preguntar **quién atiende la garantía en Colombia** y si incluyen los cables de potencia y de comunicación.
  5. Factura con el IVA discriminado ($1 299 600; recuperable con el certificado UPME ⚠️ contador).

### 13.7 Política de garantía de GreenPoint encontrada: Cosostenible CM-PO-01 (2026-12-02)
**Quién está detrás:** GreenPoint es la **marca propia de Comercializadora Sostenible S.A.S. (Cosostenible)**, mayorista de Bogotá fundado en 2016. Lanzó GreenPoint en 2019 (baterías de gel) y agregó litio en 2022. Cosostenible **también distribuye SRNE** (inversores HF, HYP y **ASP**) [P: cosostenible.com/nosotros].
- Publica la **misma ficha ES-BOX12** que compartió el propietario, en la página del producto.
- Esto corrige §13.5: sí hay una política publicada, en la página de servicio técnico de Cosostenible.

**Documento:** "Política de garantía de productos comercial", código CM-PO-01, versión 01, 18-08-2026 [P: [cosostenible.com/servicio-tecnico](https://cosostenible.com/servicio-tecnico/), botón "Política general de garantías"]. Se rige por la **Ley 1480 de 2011 (Estatuto del Consumidor)**.

**Plazos (matriz §4):**

| Marca | Producto | Vigencia | Tipo |
|---|---|---|---|
| GreenPoint | Litio monoblock (12,8 V y 25,6 V) | 3 años | Reparación o cambio |
| GreenPoint | **Litio rack 51,2 V 100 Ah y 200 Ah** | **5 años** | Reparación o cambio |
| SRNE | **Litio rack 100 Ah / modular 100 a 314 Ah** | 5 años | Reparación o cambio |
| SRNE | Inversor cargador HF, HYP, **ASP** | 2 años | Reparación o cambio |

- ⚠️ **La ES-BOX12 modular de GreenPoint no aparece con su nombre en la matriz.** Solo están el rack de GreenPoint y el "modular 100–314 Ah" de SRNE. La política dice que **toda referencia no listada tiene la garantía legal mínima de 1 año, salvo que la factura diga otra cosa**. → **Exigir que la factura diga "garantía 5 años"** para la ES-BOX12 MAX+(G)-B04. Su ficha dice 5 años.

**Qué cubre (§5.1):** diagnóstico, mano de obra y reemplazo de componentes internos (**BMS y celdas** incluidos) hasta devolver las especificaciones de fábrica.
- **Primero repara.** Cambia la unidad si no es reparable, si la reparación cuesta más del 70 % de su valor, o si la misma falla se repite después de una reparación (en ese caso, cambio o devolución del dinero según el art. 11 de la Ley 1480).
- §2.6: es falla de calidad cualquier diferencia comprobable con la ficha (por ejemplo, la "capacidad de descarga"). No hay una curva de capacidad garantizada en el tiempo.

**Condiciones que importan para la casa:**
1. **Cable de comunicación obligatorio (§3.3.3):** "Es requisito indispensable garantizar la comunicación efectiva (cable de datos) entre la batería (BMS) y el inversor". Sin comunicación, los desbalances no se cubren. → Con la GreenPoint **no se puede usar el modo voltaje** sin arriesgar la garantía. Como Cosostenible vende el SRNE ASP, pedir el cable y el protocolo validados.
2. **Registros del BMS (§3.3.3):** la garantía se anula si el registro interno muestra picos de corriente, temperaturas extremas o voltajes fuera de rango.
3. **Garantías de más de 12 meses (§2.9):** dependen de demostrar el mantenimiento preventivo y las condiciones ambientales (temperatura, ventilación) del manual. Si no se demuestran, se reducen a **1 año**. → Guardar fotos del sitio de instalación, registros de temperatura y del mantenimiento.
4. **RETIE e instalador (§3.1, §5.2):** pueden exigir el **certificado de conformidad RETIE** o la memoria de cálculo, y verifican la **matrícula profesional o tarjeta CONTE** del instalador. ⚠️ El sistema de la casa (< 10 kVA) va con declaración de cumplimiento. Confirmar que la aceptan.
5. **Inicio de la garantía (§2.5):** cuenta desde la **factura de Cosostenible al distribuidor**, salvo que el distribuidor haga el **"Registro de puesta en marcha"** en la web. → Pedir al vendedor que lo registre con el número de serie.
6. **Bodega (§5.3, §7.1.2):** el distribuidor debe recargar la batería al menos cada 6 meses. Pedir la fecha de fabricación o de última carga, que Cosostenible anota en la factura o en una etiqueta.
7. **Transporte de garantía (§2.11–2.12):** el cliente envía el equipo a Bogotá **por su cuenta y riesgo**. Si se confirma el defecto, Cosostenible **reembolsa el flete**. Si se niega, el cliente paga ida y vuelta. No cubre desinstalación ni reinstalación (§6).
8. **Exclusiones (§5.2):** rayos, **sobretensiones de la red**, inundación, incendio externo; tierra ausente o con resistencia fuera de RETIE; protecciones insuficientes; abrir sellos; instalación por personal no calificado.
9. **Recepción (§7):** revisar la caja antes de firmar la guía. Daños ocultos: reportar en **24 horas** con fotos o video de la apertura.
10. **Respuesta:** máximo 15 días hábiles por radicado. El reclamo va por el distribuidor o por el formulario web.

**Comparación de garantía, Felicity frente a GreenPoint:**

| | Felicity (Powertek) | GreenPoint (Cosostenible) |
|---|---|---|
| Garantía total | 7 años de reparación o reemplazo + 3 de inspección | 5 años de reparación o cambio (⚠️ que la factura lo diga) |
| Responde | Fabricante chino, a través de Powertek | **Empresa colombiana**, Ley 1480, laboratorio en Bogotá |
| Cable de comunicación | No es condición de la garantía | **Obligatorio** |
| Flete del reclamo | Por definir con Powertek | Cliente adelanta; reembolso si procede |
| Rayos y sobretensiones | Excluidos | Excluidos |
| Precio total (§13.6) | **≈ $8,57 M** | $9,35 M |

- **Ventaja real de la GreenPoint:** una empresa colombiana responde bajo la Ley 1480, con laboratorio en Bogotá, política detallada y mismo distribuidor que el SRNE.
- **Desventajas:** 2 años menos; ~$780 000 más cara; la ES-BOX12 no está nombrada en la matriz; muchas condiciones (cable de datos, mantenimiento documentado, RETIE) que pueden reducirla a 1 año.
- **Recomendación:** se mantiene la **Felicity** por precio y plazo. La GreenPoint es la alternativa sólida si se valora el respaldo local. En ese caso:
  1. factura con "garantía 5 años";
  2. registro de puesta en marcha;
  3. cable de comunicación validado con el SRNE ASP.

### 13.8 Garantía de la Felicity: la atiende Powertek (2026-12-02)
- **El propietario informa:** Powertek dice que **ellos cubren la garantía** de la Felicity.
- **Implicaciones:**
  - **Hay un responsable en Colombia** (Powertek, Cali/Yumbo). Se iguala la ventaja de "respaldo local" de la GreenPoint (§13.7).
  - **Ley 1480 de 2011:**
    - art. 10: ante el consumidor responden **solidariamente el productor y el proveedor**, así que Powertek como vendedor responde;
    - art. 11, num. 1: la garantía legal incluye la "**reparación totalmente gratuita de los defectos del bien, así como su transporte, de ser necesario**, y el suministro oportuno de los repuestos"; si no admite reparación, reposición o devolución del dinero [P: SIC, conceptos 14-23249 y 16-45474; Ley 1480 art. 11].
  - El plazo que ofrezca Powertek por escrito es el que se puede exigir; sin plazo escrito rige el mínimo legal (1 año para bienes nuevos ⚠️ verificar art. 8).
- **Pedir por escrito (en la factura o en un certificado de garantía de Powertek):**
  1. **Plazo:** ¿10 años completos o "7+3" como la política de Felicity (años 8–10 solo inspección)?
  2. **Qué incluye:** reparación o reemplazo, celdas y BMS, y si reemplazan la batería completa si falla.
  3. **Transporte del reclamo** (122 kg Sabanalarga ↔ Cali): según el art. 11 de la Ley 1480 debería ser gratuito; que lo confirmen.
  4. **Tiempo de respuesta** y si prestan una batería mientras reparan.
  5. Condiciones de instalación que exigen (tierra, DPS, breaker, ventilación, cable de comunicación o no).
- **Comparación con esto:** Felicity (Powertek responde, 7–10 años, ≈ $8,57 M) frente a GreenPoint (Cosostenible responde, 5 años con letra pequeña, $9,35 M). **Se refuerza la Felicity.**
- **Fuentes:**
  - [SIC, concepto 14-23249](https://sedeelectronica.sic.gov.co/sites/default/files/normatividad/Concepto_14-23249.pdf)
  - [SIC, concepto 16-45474](https://sedeelectronica.sic.gov.co/sites/default/files/normatividad/Concepto%2016%2045474%2014%2004%2016%20%20Grantia%20Bienes%20Consum_1.pdf)
  - [Ley 1480 de 2011 (Cancillería)](https://www.cancilleria.gov.co/sites/default/files/Normograma/docs/pdf/ley_1480_2011.pdf)

### 13.9 Cuadro final: Felicity FLA48314-EU frente a GreenPoint ES-BOX12 MAX+(G)-B04 (2026-12-02)
**Precio**

| | Felicity (Powertek) | GreenPoint (Cosostenible) |
|---|---|---|
| Batería | $6 840 000 + IVA = $8 139 600 | $9 000 000 (IVA incluido) |
| Envío a Sabanalarga | ~$430 000 (aprox.) | $350 000 |
| **Total** | **≈ $8 569 600** | **$9 350 000** |
| Total sin IVA (certificado UPME) | ≈ $7 270 000 | ≈ $7 913 000 |
| COP por kWh útil | **≈ $0,56 M** | ≈ $0,62 M |

**Garantía**

| | Felicity | GreenPoint |
|---|---|---|
| Plazo | 10 años "7+3": años 1–7 reparación o reemplazo; 8–10 solo inspección (política Felicity v5.0) | 5 años (ficha). En la política CM-PO-01 la ES-BOX12 no está nombrada (no listado = 1 año salvo factura) |
| Quién responde en Colombia | **Powertek** (Cali/Yumbo) | **Cosostenible** (Bogotá), Ley 1480 |
| Cable de comunicación | No es condición en la política de Felicity | **Obligatorio** para la garantía |
| Otras condiciones | Tarjeta de garantía + factura de compra e instalación; ventilación | Mantenimiento documentado (si no, 1 año); RETIE o tarjeta CONTE; registro de puesta en marcha; registros del BMS |
| Transporte del reclamo | Por confirmar (Ley 1480 art. 11: debería ser gratis) | Cliente adelanta; se reembolsa si procede |
| Exclusiones comunes | Rayos, sobretensiones, mala instalación, abrir la carcasa | Ídem + tierra fuera de RETIE |

**Técnico**

| | Felicity | GreenPoint |
|---|---|---|
| Energía / útil | 16 kWh / **15,2 kWh** (DoD ≥ 95 %) | 16,08 kWh / ~14,5–15,3 kWh ⚠️ DoD no declarado |
| Corriente continua | 160 A (≈ 8,2 kW); pico 300 A durante 15 s | **200 A** (≈ 10,2 kW); pico no declarado |
| Ciclos | ≥ 8 000 al 90 % → **70 %** al final (≈ 11,2 kWh) | > 8 000 al 90 % → 65 % al final (≈ 10,5 kWh); límite de 35 MWh |
| Voltajes | Carga 57,6 V; corte 48 V (sin comunicación) | Carga 56,8 V; corte 44,8 V |
| Temperatura | Carga 0–55 °C; descarga −20–55 °C | Ídem |
| Comunicación | RS485/CAN; protocolo Pylontech (33 = PYL); **cable a la medida** (pines distintos) | RS485/CAN; protocolo con el SRNE ⚠️ por confirmar (Cosostenible vende SRNE) |
| Compatibilidad SRNE | **En la lista oficial de Felicity** | "Múltiples marcas" |
| Monitoreo | Wi-Fi y Bluetooth **incluidos** | Pantalla táctil de 4,3"; Wi-Fi opcional |
| Protecciones | BMS, breaker, fusible reemplazable, **extinción por aerosol** | BMS; breaker **opcional** |
| Certificaciones | Solo UN38.3 | **IEC 62619, UL1973 (Intertek)**, CE, CEI 0-21, UN38.3; celdas UL1642 |
| Instalación / peso | Piso con ruedas, IP21, 121,5 kg, 435 × 880 × 247 mm | Piso con ruedas, 122 kg, 490 × 840 × 247 mm; IP no declarado |
| Paralelo | Hasta 15 | Hasta 16 |

**Corriente (160 A frente a 200 A) con el SRNE ASP4865U140-H**
- Potencia = V × A: 160 A × 51,2 V ≈ 8,2 kW; 200 A ≈ 10,2 kW.
- **El SRNE es el límite:**
  - carga máxima de 140 A (parámetro 07);
  - salida de 6,5 kW AC ≈ 7 kW DC → ~136 A a 51 V y **~150 A a 47 V** (batería casi vacía);
  - el manual del SRNE pide un **breaker DC de 160 A**, así que por ese cable nunca van a pasar 200 A.
- **Uso real:** noche típica de 2,5–3,5 kW → **55–75 A**. Arranques de compresor: la Felicity aguanta 300 A durante 15 s.
- **Único caso en que los 200 A dan margen:** el SRNE entregando sus 6,5 kW completos, con la batería casi vacía **y caliente**. El BMS de la Felicity puede reducir el límite con temperatura alta o poca carga. Es improbable con las cargas de la casa.
- **Sin cable de comunicación**, la Felicity recomienda cargar a 80 A (07 = 80). La GreenPoint debe ir con cable por garantía.
- **Conclusión:** con este inversor, los 200 A no aportan beneficio práctico.

**Veredicto:** **Felicity**: ~$780 000 menos, más años de garantía (7–10 frente a 5), Powertek responde y SRNE está en la lista oficial. La GreenPoint gana en certificación de seguridad y en el respaldo detallado de Cosostenible. ⏳ Pendiente: certificado de garantía escrito de Powertek y valor final del envío.

## 14. Operación con batería prestada y comunicación BMS (2026-12-07)
**Lo que informó el propietario:**
- Hoy activó la **comunicación inversor ↔ batería**. Antes trabajaba solo por voltaje.
- A las **7 am la batería estaba en 14 %** y saltó la alerta de **bajo voltaje** (undervolt).
- Ajustes que hizo: **bajó el voltaje mínimo** y puso el **nivel mínimo de carga en 20 %** (⚠️ no dijo en qué parámetro).
- La batería es **prestada**.

**Batería prestada (foto):** **GreenPoint "Lithium Battery for Energy Storage" 51,2 V 200 Ah 10 240 Wh**, de rack (equivale a la ESS-KS6-16200 de §9: 150 A, ≥ 6 000 ciclos al 80 %).
- Cable de comunicación amarillo (RJ45) en el puerto **RS485**. Otro cable amarillo cerca del puerto DRY.
- Borne de **tierra de la batería sin cable** visible ⚠️.

**Lectura de la pantalla del SRNE** (mapa de páginas del manual, sección 5.1):

| Pág. | Lo que muestra | Lectura |
|---|---|---|
| 1 | FV 252 V; red 121 V; batería 51,9 V; salida 120 V; hora **18:42:02** | Si las fotos son de la mañana, **el reloj sigue mal** (parámetros 54 y 55) |
| 2 | FV2 2,7 A; red 0,0 A; batería 0 A; carga L2 2,1 A; fecha ilegible ("64.13.28") | Revisar la fecha |
| 3 | FV 0,7 kW; red 0,0 kW; batería 51,9 V; carga 1,2 kW; **FV acumulada 96,8 kWh** | ≈ 5,7 kWh/día desde el 20-nov ⚠️, coherente con un sistema sin inyección ni batería (~70 % de la FV se pierde) |
| 4 | FV hoy 2,1 kWh; **red cargando la batería hoy 0,6 kWh**; batería **20 %**; carga 1,2 kVA; consumo acumulado 97,0 kWh | **La red está cargando la batería** (06 ≠ OSO) |
| 5 | Disipador FV 43 °C; **disipador del inversor 52 °C**; 60 Hz; RS485 Id 1 | Los 52 °C son del **inversor**, no de la batería (límite 90 °C). Normal |
| 6 | 550 V; 257 V (bus); 48 V; firmware 8.20.14 | Datos nominales |
| 7 | **Carga máx. FV 140 A; red 80 A; batería 140 A**; 1,5 kW; SIG | 07 = 140 A; 28 = 80 A |
| (otra) | Batería **42 Ah** con iconos LFP y FULL | El inversor **lee el BMS**: 42 Ah de 200 ≈ 21 %. Comunicación funcionando ✅ |

- En todas las pantallas aparece **"BATT FIRST"**: el modo de salida ya está en **SBU** ✅ (la casa usa FV → batería → red).

**Qué pasó en la noche:**
- Sin comunicación, el paso a la red dependía del parámetro **04** (por defecto **43,6 V**), un voltaje casi de batería vacía para LFP 16S.
- La casa siguió usando la batería hasta ~14 %, y la caída de voltaje con carga disparó la alarma (14 = 44 V por defecto).
- Si la batería estaba llena al anochecer, la casa usó **~8,8 kWh** (86 % × 10,24) entre la tarde y las 7 am ⚠️ (falta el % del anochecer). Coincide con el consumo nocturno estimado en §6 y §9.2.
- **Bajar el voltaje mínimo no es la solución**: la alarma protegía la batería. La solución es que el paso a la red lo decida el **% de carga** (61/62), que ahora sí funciona con el BMS comunicado.

**Ajustes recomendados (SRNE ASP4865U140-H, manual V1.1, sección 5.2):**

| Parám. | Qué hace | Recomendado | Por qué |
|---|---|---|---|
| 01 | Modo de salida | **SBU** (ya está) | FV → batería → red |
| 06 | Fuente de carga | **OSO** (solo FV) | Hoy la red cargó 0,6 kWh; no tiene sentido comprar energía de la red para guardarla (sin inyección). Excepción: si se anuncia un corte largo |
| 07 | Corriente máx. de carga | **100 A** (0,5C de 200 Ah). Con la Felicity de 314 Ah: 120–140 A | Carga más suave; con el sol de 9 am–3 pm se llena igual. El BMS puede pedir menos |
| 08 / 32 / 33 | Tipo / comunicación / protocolo | L16 / 485 (el cable está en RS485) / el que ya funciona | No cambiar si el % se ve bien |
| **61** | % para pasar a la red | **25 %** | Reserva para cortes (frecuentes, de 1 a 4 h): ~2,5 kWh alcanzan para nevera, congelador, módem y luces durante 5–8 h |
| **62** | % para volver a la batería | **50 %** | Con 100 % (por defecto), en la mañana la casa sigue en la red hasta que la batería se llene. Con 50 %, la FV alimenta la casa antes. La brecha de 25 % evita ir y venir |
| 58 | % de alarma | **15 %** | Solo se alcanza en un corte |
| 59 | % de corte de descarga | **10 %** | Protege la batería durante un corte largo |
| 60 | % de fin de carga | **100 %** | El LFP necesita llenarse para que el BMS equilibre y recalibre el % |
| 04 / 05 | Paso por voltaje (respaldo si falla la comunicación) | **48,0 V / 53,6 V** | El 43,6 V por defecto deja vaciar la batería |
| 14 | Alarma de bajo voltaje | **47,2 V** | |
| 12 / 13 | Corte con retardo | **46,0 V / 10 s** | |
| 15 | Corte inmediato | **45,2 V** | Por encima del corte del BMS (~44,8 V), para que el inversor apague antes que la batería |
| 35 | Recuperación tras bajo voltaje | **51,2 V** | |
| 54 / 55 | Fecha / hora | Ajustar | El reloj parece desajustado |

- ⚠️ Orden: 61 (25 %) > 58 (15 %) > 59 (10 %), y 14 > 12 > 15. Los valores de voltaje son referencias para LFP 16S. Con la batería propia, usar los de su manual.
- Si el "20 %" que puso el propietario quedó en el **59** (corte), la batería se apaga a 20 % sin pasar a la red. Debe ir en el **61**.

**Otros hallazgos:**
- **Poner a tierra la batería** (borne con símbolo de tierra, cable ≥ 4 mm² hacia la barra de tierra). Lo exigen el manual y las garantías.
- **Para la compra:** si una noche consume ~9 kWh, una batería de 10 kWh no termina la noche con reserva. Con la **Felicity de 16 kWh** (15,2 kWh útiles) esa noche terminaría en ~40 %. Esto confirma la elección de 16 kWh.
- Con la Felicity se aplica la misma lógica de % (61/62/58/59/60), con 32 = CAN o 485 y 33 = PYL y el cable a la medida (§10.2).

### 14.1 Ajuste por objetivo del propietario: sin reserva para cortes (2026-12-07)
- **Lo que observó:** con 61 = 25 % y 62 = 50 %, el inversor pasó a la red (pantalla "BYPASS", batería 21 % cargando desde la FV, casa 0,5 kVA desde la red). En modo red, la casa queda en la red y la FV solo carga la batería **hasta que llega al 62**.
- **Objetivo del propietario:**
  - Ahora casi no hay cortes.
  - La batería es para **apoyar la FV de día y cubrir la noche**, y debe **llegar llena a la noche**.
  - No quiere que la casa use la red mientras la batería se carga.
- **Corrección de la recomendación:** con poca reserva, el 62 debe quedar **apenas por encima del 61**. Así la casa vuelve a FV + batería en cuanto hay sol.
- **Nuevos valores:** **61 = 15 %, 62 = 20 %, 58 = 12 %, 59 = 10 %, 60 = 100 %** (orden 62 > 61 > 58 > 59).
  - Con la batería en 21 % y 62 = 20 %, el inversor vuelve de inmediato a FV + batería.
  - En SBU, si la FV no alcanza (mañana temprano o nublado), el faltante sale de la batería hasta llegar al 61. Ahí pasa a la red, y vuelve cuando la FV la sube al 62.
  - En días nublados puede alternar varias veces entre red y batería (brecha de 5 %). Es inofensivo.
  - Ningún modo del SRNE mezcla red + FV para la casa y además descarga la batería de noche: SUB y UTI no usan la batería salvo en cortes. **SBU es el modo correcto.**
- **Cuando vuelvan los cortes frecuentes:** subir el 61 a 20–25 % y el 62 a 30–35 %.
- **Otras observaciones de las fotos:**
  - El contador de "red cargando la batería hoy" siguió en 0,6 kWh, así que 06 = OSO está funcionando ✅.
  - FV del día 3,9 kWh; consumo acumulado 99,0 kWh.
  - El reloj marcaba 21:44 de día ⚠️: sigue desajustado.

### 14.2 Configuración final según el objetivo "no consumir de la red" (2026-12-07)
- **Objetivo:**
  - La batería es **para la noche**, no para cortes.
  - Si hay apagón de día, están los paneles.
  - **La red solo entra cuando la batería no dé abasto.**
- **Configuración:**
  - 01 = SBU;
  - 06 = OSO;
  - 60 = 100 %;
  - **61 = 10 %, 62 = 15 %, 58 = 8 %, 59 = 5 %** (orden 62 > 61 > 58 > 59).
  - La anterior (15/20) también sirve; 10/15 aprovecha ~0,5 kWh más por noche con la batería de 10,24 kWh.
- El LFP tolera bien bajar al 10 %. El 60 = 100 % recalibra el % del BMS cada día.
- **Manual SRNE, sección 5.2:** "When the battery communicate with inverter, the voltage setting is useless". Con el BMS comunicado mandan los parámetros de %, y los de voltaje (04/05/12/14/15/35) no actúan.
- **Hora y fecha:** parámetro **54** (fecha, formato año/mes/día, AA:MM:DD, rango 00:01:01–99:12:31) y **55** (hora HH:MM:SS, 24 h).
  - Botones: SET entra o sale del menú; DOWN y UP pasan de opción; ENTER confirma o entra a la opción. El parámetro 00 = ESC sale.

### 14.3 Pantallas informativas del SRNE ASP4865U140-H (manual V1.1, §5.1) [P]
Se pasa de una página a otra con UP/DOWN. Posiciones en la pantalla: arriba izquierda **FV** · arriba derecha **red** · abajo izquierda **batería** · abajo derecha **casa (carga)** · recuadro inferior **general**.

| Pág. | FV | Batería | Red | Casa | General |
|---|---|---|---|---|---|
| 1 | Voltaje FV | Voltaje batería | Voltaje red | Voltaje salida | Hora |
| 2 | Corriente FV | Corriente batería | Corriente red | Corriente salida | Fecha |
| 3 | Potencia FV | Voltaje batería (según manual) | Potencia de entrada de red | Potencia activa (W) | Generación FV total acumulada |
| 4 | Energía FV del día | Según manual "corriente"; en la pantalla real sale el **% (SOC)** | Energía de red que cargó la batería en el día | Potencia aparente (kVA) | Consumo total acumulado de la casa |
| 5 | Temperatura disipador FV | Temperatura disipador inversor | Frecuencia red | Frecuencia salida | Dirección RS485 |
| 6 | Voltaje nominal circuito abierto | Voltaje nominal batería | Voltaje del bus DC | Frecuencia nominal | Versión de software |
| 7 | Corriente máx. de carga FV | Corriente máx. de carga batería | Corriente máx. de carga desde red | Potencia activa total | — |
| 8 | — | — | — | Potencia aparente total | — |

- **LEDs:**
  - AC/INV (verde): fijo = salida por bypass de red; titilando = salida del inversor.
  - CHARGE (amarillo): fijo = carga completa; titilando = cargando.
  - FAULT (rojo): fijo = falla nivel 1; titilando = falla nivel 2.
- **Textos de estado:**
  - PV LOAD: los paneles alimentan la casa.
  - PV CHG: los paneles cargan la batería.
  - AC CHG: la red carga la batería.
  - BATT FIRST = SBU; SOLAR FIRST = SUB; MAINS FIRST = UTI.
  - BYPASS: la casa va directo de la red.
  - ECO: ahorro de energía.
- ⚠️ En la tabla del manual, la columna de batería de las páginas 3 y 4 no coincide con lo que se vio en pantalla el 2026-12-07 (la página 4 mostró 26 %). Confirmar en la práctica.
- **Página 4, dato de la red:** según el manual es *"Mains charging capacity for the day"*, es decir, solo la energía de red que **cargó la batería** en el día. **No incluye** lo que la casa consume directo de la red en BYPASS. Para medir el consumo total de red se usa el medidor de la empresa: lectura al anochecer y a la mañana siguiente. Otra opción es la app por Wi-Fi, si guarda historial ⚠️. Se puede verificar viendo si el dato sube cuando el inversor está en BYPASS.
- **Sentido de las flechas:** la corriente de la batería (pág. 2) se muestra **sin signo**. Si las flechas van del inversor hacia la batería, está **cargando**; si van de la batería hacia el inversor, está **descargando**. Verificado con fotos del 2026-12-07.
- **Energía tomada de la red:** el inversor **no tiene contador acumulado** de lo que la casa toma de la red en BYPASS. El manual solo lista la potencia instantánea de la red (pág. 3) y la red usada para cargar la batería (pág. 4).
  - **Opción 1, la más confiable:** el medidor de la empresa. Leerlo siempre a la misma hora y restar lecturas.
  - **Opción 2, estimación con los contadores del inversor:** red ≈ Δconsumo total (pág. 4) − Δgeneración FV total (pág. 3) + Δ% batería × ≈ 11 kWh + pérdidas (≈ 5–10 % de lo que pasa por la batería). Ejemplo, del 2026-12-07 15:39 al 2026-12-08 10:59: 9,8 − 10,2 + 2,9 + ≈ 0,5 ≈ 3 kWh ⚠️.
  - **Opción 3:** la app por Wi-Fi, si guarda historial de red ⚠️ (por confirmar).

