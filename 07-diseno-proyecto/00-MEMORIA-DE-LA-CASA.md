# Memoria de la casa

> Registro vivo de **todo** lo que el propietario comparte sobre la casa y el proyecto solar.
> Se actualiza con cada dato nuevo: la ficha (secciones 1–7) guarda el **estado actual** y la bitácora (sección 9), el **historial fechado**.
> 🔒 **El repositorio es público:** no se anotan nombre, dirección, NIU/cuenta, número de medidor, teléfonos ni coordenadas exactas.
> Las fotos no se suben; se describe aquí lo que muestran.
> Leyenda: ✅ confirmado · ⚠️ supuesto o por confirmar · ⏳ pendiente.

---

## 1. Datos generales
| Dato | Valor | Estado |
|---|---|---|
| Municipio | Sabanalarga, Atlántico (casco urbano, ~100 m s. n. m.) | ✅ |
| Tenencia | Vivienda propia | ✅ |
| Estrato | 3 (residencial) | ✅ factura |
| Operador de red | Air-e (intervenida por la Superservicios) | ✅ |
| Propiedad del activo (factura) | "PE" | ⚠️ confirmar si el transformador es de Air-e |
| Entorno (imagen satelital) | Calle este-oeste, casas alargadas norte-sur, árbol grande junto al punto marcado | ⚠️ imagen de baja resolución |

## 2. Objetivos y restricciones del propietario
| Tema | Respuesta | Estado |
|---|---|---|
| Prioridades | 1) bajar la factura · 2) respaldo en cortes · 3) independencia de la red | ✅ |
| Presupuesto | Máximo **15 M COP** | ✅ |
| Modalidad | Comprar equipos y contratar técnico | ✅ |
| Monitoreo | Sí, desde el celular | ✅ |
| Robo | No le preocupa | ✅ |
| Declara renta | Sí (evaluar certificado UPME con el contador) | ✅ |
| Ampliaciones | Ninguna por ahora; quizá carro eléctrico; una piscina tendría su propio sistema | ✅ |

## 3. Servicio de energía y cortes
| Dato | Valor | Estado |
|---|---|---|
| Consumo 12 meses (nov-25 a oct-26) | **5 887 kWh** ≈ 485 kWh/mes (rango 291–804) | ✅ 12 facturas |
| Tendencia | +28 % en may–oct 2026 frente a 2025 | ✅ (causa ⏳) |
| Pago anual | $5 289 350 (promedio $440 779/mes) | ✅ |
| Tarifa (CU) | $795,93 → $873,69 (oct-26); la tabla de Air-e ya marca $936,40 | ✅ |
| Subsidio | 15 % sobre la subsistencia (~173 kWh/mes, prorrateada por días) | ✅ |
| Alumbrado público | 10 % del valor del consumo | ✅ factura |
| Tasa de seguridad | $16 000–17 000/mes (fija) | ✅ |
| Programa de meta de consumo | Res. CREG 101 120 de 2026 (El Niño): cobro adicional si se supera la meta | ✅ mencionado en la factura |
| Cortes | Según la temporada: a veces > 3 por mes, de 1 h a más de 3–4 h | ✅ |
| Detalle | [`consumo-historico.csv`](consumo-historico.csv), [`03-analisis-consumo.md`](03-analisis-consumo.md) | |

## 4. Instalación eléctrica
| Dato | Valor | Estado |
|---|---|---|
| Fases | Dos fases: **confirmado por el Aire 2 (220 V)**. El Aire 1 parece de 115 V | ✅ |
| Tensión entre fases | 240 V o 208 V | ⏳ **medir con multímetro** (define el inversor) |
| Medidor | Energía activa, lectura real | ✅ factura · ⏳ foto de la placa |
| Acometida | — | ⏳ foto |
| Tablero | **Bifásico de 12 circuitos, con los 12 espacios ocupados** (breakers de 1 polo, rótulos escritos a mano, entre ellos nevera/cocina, lavadora, aire, terraza ⚠️ lectura parcial). En la foto no se ve breaker principal ni barra de tierra. Probable ubicación del inversor y las baterías: cerca del tablero | ✅ foto 2026-11-05 · ⏳ etiqueta de corriente de barras, breaker principal, rótulos legibles |
| Puesta a tierra | No sabe | ⏳ |

## 5. Cargas (aparatos)
Inventario detallado: [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv).

**Aires: 3 en total.** Dos LG DUAL Inverter de 220 V (12 000 y 9 000 BTU) y un Olimpo de 12 000 BTU clase C, probablemente de velocidad fija y 115 V. Análisis en [`03-analisis-consumo.md`](03-analisis-consumo.md) §6.

**Frío (nevera + congelador): 69,9 kWh/mes según etiqueta ≈ 14 % del consumo promedio.** Las dos cargas críticas suman ≈ 100 W de promedio y son muy eficientes.

| Aparato | Datos | Crítico en corte | Estado |
|---|---|---|---|
| **Nevera LG LS65SXTX** | Side-by-side, 592 L, etiqueta RETIQ **A**, **45,9 kWh/mes** (≈ 1,5 kWh/día, ≈ 64 W promedio), ahorro del 56 %, deshielo automático, T ambiente 16–38 °C | **Sí (primordial)** | ✅ foto de la etiqueta 2026-11-05 |
| **Congelador Electrolux EFUP17P3HRG** | Vertical, 163 L, etiqueta RETIQ **A**, **24 kWh/mes** (≈ 0,8 kWh/día, ≈ 33 W promedio), ahorro del 56 %, **deshielo manual**, T ambiente 16–43 °C | Sí | ✅ foto de la etiqueta 2026-11-05 |
| **Aire 1 (habitación) — Olimpo OLACI12-110MA21** | Mini split **12 000 BTU** (3 517 W de frío), etiqueta RETIQ **C**, EER **3,25 W/W** → **≈ 1,08 kW** de entrada; 142,83 kWh/mes a 132 h/mes (etiqueta); T ambiente 18–43 °C. ⚠️ El "110" del modelo sugiere **115 V**, no 220 V. ⚠️ Falta confirmar si es inverter (la placa de la unidad exterior lo dice) | No | ✅ foto de la etiqueta 2026-11-05 · ✅ uso: **2–3 h de día + 2 h de noche** |
| **Aire 2 (habitación) — LG VM122C7, DUAL Inverter** | Split **12 000 BTU**: nominal 3 517 W de frío / **1 060 W** de entrada / 4,8 A; rango de frío 703–4 044 W; entrada máx. **1 460 W** / 6,6 A; **220 V** monofásico, 50/60 Hz; R410A 0,85 kg; fusible máx. 15 A. Compresor inverter (arranque suave, consumo bajo en carga parcial) | No | ✅ fotos de la placa y el frente 2026-11-05 · ✅ uso: **2–3 h de día + 2 h de noche** |
| **Aire 3 (habitación) — LG VM092C6, DUAL Inverter** | Split **9 000 BTU**: nominal 2 638 W de frío / **790 W** de entrada / 4,30 A; rango de frío 879–3 311 W; entrada máx. **1 270 W** / 7,20 A; **220 V** monofásico; R410A 0,60 kg; fusible máx. 15 A | No | ✅ fotos de la placa y el frente 2026-11-05 · ✅ uso: **toda la noche, ~23 h a 7 h (a veces más) + 2–3 h de día** → es el aire que más horas trabaja |
| Módem / router | ¿El internet sigue durante un corte? | Deseable | ⏳ prueba en el próximo corte |
| **Abanicos** | **Van todo el día** (reportado 2026-11-13). Estimado: 3 × ~60 W × ~16 h ≈ 2,9 kWh/día (~90 kWh/mes) | Deseable | ✅ uso · ⏳ cantidad exacta, tipo (techo o pie) y si van de noche |
| Herramientas eléctricas | Hay herramientas; uso ocasional | No | ⏳ si alguna es de alto consumo |
| Computador(es) | — | Deseable (PC) | ⏳ ¿escritorio o portátil? |
| Impresora 3D | — | No | ⏳ horas/semana |
| **Lavadora Mabe LMC70203WDAB0** | Automática, 20 kg, etiqueta RETIQ **A**, **9,4 kWh/mes** (14 ciclos/mes ≈ 0,67 kWh/ciclo), factor 121 l/kWh/ciclo. Conviene lavar en horas de sol | No | ✅ foto de la etiqueta 2026-11-05 · ⏳ ¿hay una segunda lavadora? |
| **Impresora Epson L4260** (EcoTank) | En espera: **0,733 kWh/mes** (clase B, norma chilena NCh 3107). Despreciable | No | ✅ foto de la etiqueta 2026-11-05 |
| Microondas, plancha, televisores | — | No | ⏳ |

## 6. Techo y sitio
| Dato | Valor | Estado |
|---|---|---|
| Material | Eternit (fibrocemento), en buen estado | ✅ |
| Forma | Dos aguas, ≈ 10 × 15 m | ⚠️ medidas aproximadas |
| Orientación de las aguas | **Este y oeste** | ✅ confirmado por el propietario (2026-11-08) |
| Pendiente | ~10° asumida | ⚠️ |
| Edad del techo / asbesto | — | ⏳ (si es anterior a 2021, podría tener asbesto) |
| Correas (vigas) | ¿Madera o metal? | ⏳ |
| Sombras | **Árboles altos alrededor de la casa** (frondosos y palmas); uno muy cerca del alero, con ramas sobre la canal. **A las 4:10 pm (noviembre) la sombra cubre todo el techo** (sol a 18° de altura desde el oeste-suroeste) | ✅ fotos 2026-11-09 · **Lado oeste** ("izquierdo" en las fotos, donde se pone el sol): copas a ~**26–30°** sobre el horizonte entre el suroeste y el noroeste, ~15–20° hacia el sur-suroeste; un níspero con el tronco junto al alero oeste. ⏳ Lado este sin medir (se asumió 10°) |
| Estado del eternit (fotos) | Láminas onduladas **antiguas**, con líquenes/musgo; **varias láminas remendadas o reemplazadas** (piezas traslúcidas, parches blancos, un tramo de teja de otro color cerca de la cumbrera). Hay un panel solar pequeño existente sobre la cumbrera ⚠️ (¿lámpara o cámara?) | ✅ fotos 2026-11-09 · ⚠️ por su edad podría contener asbesto: no lijar, cepillar ni lavar a presión |

## 7. Decisiones tomadas
| Fecha | Decisión |
|---|---|
| 2026-11-20 | ✅ **SISTEMA INSTALADO** (12 × Ronma 630 W + SRNE ASP4865U140-H, sin batería). Parámetros verificados por el propietario: **01 = SUB**, **08 = NOb**. Pantalla: estado NORMAL, PV1 y PV2 en ~250 V, red y salida en 120 V. ⏳ Hora del inversor desajustada; Wi-Fi sin conectar. ~~Ruido y vibración del ventilador~~ ✅ **resuelto: era un plástico** (informado 2026-11-29) |
| 2026-12-07 | ✅ **Batería prestada en operación** (GreenPoint rack 51,2 V 200 Ah, 10,24 kWh) con **comunicación BMS por RS485** activada hoy. Modo **SBU** ("BATT FIRST") confirmado en pantalla. ✅ **SOC configurado el 2026-12-07** (primero 58/59/60/61/62 = 15/10/100/25/50; luego 12/10/100/15/20; **final recomendado 8/5/100/10/15**: batería para la noche, red solo cuando la batería no alcance, §14.2) (antes 15/5/**20**/10/20: el 60 = 20 % no dejaba cargar más allá del 20 %). Ajustes aplicados según §14 (06, 07, voltajes de respaldo). ⏳ Por confirmar: reloj y tierra de la batería. Ver [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §14 |
| 2026-11-08 | ⏳ **Montaje en discusión:** propuesta familiar de una estructura metálica sobre el techo con los 12 paneles al **sur a 10°**, en lugar de 6 este + 6 oeste. Análisis: con el sistema sin inyección el ahorro es igual en las tres opciones y la estructura no se paga con energía. Recomendación: 6 E + 6 O sobre el techo, salvo que el eternit no aguante. Ver [`../09-orientacion/README.md`](../09-orientacion/README.md) |
| 2026-11-05 | ✅ **DECISIÓN: contratar la cotización recibida** (12 × Ronma 630 W + SRNE ASP4865U140-H 6,5 kW, sin batería ni inyección, $14 395 000). Plan: medir el consumo por equipo, mover el uso a **9 am–3 pm** y ahorrar para una **batería** (5 kWh apilable, luego 10 kWh). Ver [`06-plan-implementacion.md`](06-plan-implementacion.md) |
| 2026-11-05 | El repositorio se actualiza directamente en `main` |
| 2026-11-05 | Cotización recibida (12 × Ronma 630 W + SRNE 6,5 kW off-grid, sin batería, $14,4 M): análisis en [`05-analisis-cotizacion.md`](05-analisis-cotizacion.md). **Recomendación:** pedir versión on-grid de 8 × Ronma 630 (≈ 12,1–13,8 M, ahorro ≈ 5,4 M/año) — *no elegida: el propietario decidió la cotización tal cual* |
| 2026-11-05 | Anteproyecto v1: **on-grid de 7 × ~620 W (4,3 kWp) en la cara este (~13 M COP)** + respaldo en fase 2 (inversor-cargador 48 V + batería de 2,4 kWh, ≈ 5,3 M). Ver [`04-anteproyecto.md`](04-anteproyecto.md) — *propuesta superada por la decisión del 2026-11-05* |

## 8. Pendientes del propietario
00. ✅ Ruido resuelto (era un plástico). ~~Revisión del ruido y vibración del inversor~~ con el instalador: montaje y tornillos, pared, ventilador, espacio de ventilación. Si persiste, reclamo de garantía con el video. Antes de desconectar: bypass para los circuitos conectados a la salida del inversor. Después: ajustar la hora y conectar el Wi-Fi.
0d. ✅ No hay bomba de agua; hay herramientas; los abanicos van todo el día. ⏳ ¿Hay ducha, calentador o estufa eléctrica? ¿Cuántos abanicos y de qué tipo, y van de noche? ¿Los computadores son de escritorio o portátiles, y cuántas horas se usan?
0e. ⏳ **Batería:** cotizaciones vigentes del 2026-12-02: **Felicity FLA48314-EU 16 kWh $6 840 000 + IVA + ~$430 000 de envío (≈ $8,57 M)** y GreenPoint ES-BOX12 16 kWh $9 M con IVA + $350 000 ($9,35 M). Recomendada la **Felicity** (garantía "10 años (7+3)" = 7 años efectivos, frente a 5; SRNE está en su lista oficial de compatibilidad). ✅ Powertek dice que **ellos cubren la garantía** de la Felicity. ⏳ Pedir por escrito: plazo (10 años o 7+3), qué cubre, transporte del reclamo y fecha de fabricación. GreenPoint es marca propia de Cosostenible (Bogotá), con política CM-PO-01: 5 años para litio rack. La ES-BOX12 modular no está nombrada en la matriz (→ factura con "5 años"), exige cable de comunicación BMS–inversor y mantenimiento documentado. Si se elige, pedir registro de puesta en marcha. Antes de pagar: quién atiende la garantía, compatibilidad escrita con el SRNE y factura con IVA discriminado. Ver [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.3.
0c. ⏳ **Lecturas del medidor de Air-e** a las 5–6 pm y a las 6–7 am durante 5–7 noches (con horas de aire de cada noche), para dimensionar la batería con el consumo nocturno real.
0b. ⏳ **Sombra:** fotos del techo a las 8–9 am, 1 pm, 2 pm y 3 pm (un día despejado), para saber a qué hora empieza la sombra y de qué lado vienen los árboles. ⏳ Foto del techo por debajo (láminas y correas) y edad aproximada del techo.
0. ⏳ **Antes de firmar:** revisar con el instalador los 12 puntos de [`06-plan-implementacion.md`](06-plan-implementacion.md) §2 (tensión 120/240 vs 208 V, funcionamiento sin batería, Wi-Fi, DPS y tierra, RETIE, trámite Air-e, cableado listo para batería, garantías).
1. ⏳ Voltaje entre fases y entre cada fase y el neutro.
2. ⏳ Fotos del medidor y la acometida. Del tablero: la etiqueta interior de cerca (corriente nominal de barras), dónde está el breaker principal y su amperaje, y una foto legible de los rótulos de cada breaker.
3. ⏳ Techo: orientación de las aguas, edad, tipo de correas; foto desde arriba.
4. ⏳ Árboles: posición respecto al techo, altura, si son propios; fotos hacia los 4 lados.
5. ⏳ Placa de la unidad exterior del Aire 1 (voltaje, inverter). ⏳ ¿A qué hora del día se usan los aires (mañana o tarde)?
6. ⏳ Causa del aumento de consumo en 2026.
7. ⏳ Tipo de internet (fibra, cable o antena).

---

## 9. Bitácora
| Fecha | Qué compartió el propietario | Dónde quedó |
|---|---|---|
| 2026-10-28 | Pidió la base de conocimiento solar para Sabanalarga y la lista de datos de entrada | Carpetas 01–06, [`01-DATOS-QUE-NECESITO.md`](01-DATOS-QUE-NECESITO.md) |
| 2026-11-05 | Repo de GitHub; actualizar en `main` | §7 |
| 2026-11-05 | Respuestas al cuestionario (objetivos, cortes, presupuesto de 15 M, aires de 220 V, 3 aires, aparatos, techo de eternit a dos aguas ≈ 10 × 15 m, árboles, vivienda propia, declara renta, compra de equipos con técnico, monitoreo) | §2–6, [`02-respuestas-propietario.md`](02-respuestas-propietario.md) |
| 2026-11-05 | 12 facturas Air-e (nov-25 a oct-26) en ZIP | §3, [`consumo-historico.csv`](consumo-historico.csv) |
| 2026-11-05 | Enlace de Google Maps de la casa (coordenadas no se publican) | §1, §6 |
| 2026-11-05 | Foto de la etiqueta de energía de la nevera: LG LS65SXTX, 592 L, clase A, 45,9 kWh/mes | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Pidió anotar todo lo que comparta en esta memoria de la casa | Este archivo + `CLAUDE.md` |
| 2026-11-05 | Foto de la etiqueta de energía del congelador: Electrolux EFUP17P3HRG, vertical 163 L, clase A, 24 kWh/mes, deshielo manual | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Foto de la etiqueta del Aire 1 (habitación): Olimpo OLACI12-110MA21, 12 000 BTU, clase C, EER 3,25, ≈ 1,08 kW | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Fotos del Aire 2 (habitación): LG VM122C7 DUAL Inverter, 12 000 BTU, 1 060 W nominal (máx. 1 460 W), 220 V | §4, §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Fotos del Aire 3 (habitación): LG VM092C6 DUAL Inverter, 9 000 BTU, 790 W nominal (máx. 1 270 W), 220 V | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Foto del tablero: bifásico, 12 circuitos, lleno; rótulos poco legibles | §4; presupuesto del anteproyecto +0,3–0,8 M (tablero solar adicional) |
| 2026-11-05 | Fotos de etiquetas: lavadora Mabe LMC70203WDAB0 (9,4 kWh/mes, clase A) e impresora Epson L4260 (0,73 kWh/mes en espera) | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Horario de aires: Aires 1 y 2, 2–3 h de día + 2 h de noche cada uno; Aire 3, de ~23 h a 7 h (a veces más) + 2–3 h de día | §5, [`inventario-cargas-propietario.csv`](inventario-cargas-propietario.csv) |
| 2026-11-05 | Cotización de un instalador local (22-oct-2026): 12 × Ronma RM-630W TOPCon bifacial + inversor SRNE ASP4865U140-H 6,5 kW (off-grid, 48 V, fase partida 120/240 V) sin batería, $14 395 000; fichas técnicas de panel e inversor. Le recomendaron no vender a Air-e | §7, [`05-analisis-cotizacion.md`](05-analisis-cotizacion.md) |
| 2026-11-05 | Preguntó por el área de los 12 paneles (32,4 m² de paneles; ~35–40 m² de techo) y qué pasa si usa los aires de día | Respuesta en el chat; sensibilidad en [`05-analisis-cotizacion.md`](05-analisis-cotizacion.md) §9 |
| 2026-11-05 | Aclaró que "usar los aires de día" significa **mover** horas (prenderlos de día y usarlos menos de noche), no agregar horas. Pidió un simulador interactivo basado en las facturas y que tenga en cuenta los computadores y demás aparatos | Simulador en [`../08-simulador/`](../08-simulador/README.md); sensibilidad en [`05-analisis-cotizacion.md`](05-analisis-cotizacion.md) §9 (caso 1) |
| 2026-11-05 | **Decidió contratar la cotización** (12 × Ronma 630 W + SRNE 6,5 kW, sin batería). Quiere ver el comportamiento de la casa, identificar los equipos que más consumen, usarlos entre 9 am y 3 pm, e ir ahorrando para una batería | §7, §8, [`06-plan-implementacion.md`](06-plan-implementacion.md) |
| 2026-11-06 | Preguntó el consumo en horas sin sol de la nevera, el congelador y 2 h de aire; si conviene usar bombillos inteligentes para medir la iluminación; y pidió un escenario con el Aire 3 encendido 5 h de noche | [`06-plan-implementacion.md`](06-plan-implementacion.md) §8; simulador v2 (modo "partir de mis facturas", botón Aire 3 5 h) |
| 2026-11-08 | Confirmó que el techo cae al este y al oeste. En la familia se propone una estructura metálica sobre el techo con los paneles al sur a 10° (en vez de 6 + 6). Preguntó si yo había recomendado ponerlos todos al este y pidió un modelo visual | §6, §7; [`../09-orientacion/`](../09-orientacion/README.md) (maqueta 3D publicada) |
| 2026-11-09 | 3 fotos del techo a las 4:10 pm: la sombra de los árboles cubre todo el techo. Se ven láminas de eternit antiguas con líquenes y varios remiendos, árboles altos muy cerca (uno sobre la canal) y un panel solar pequeño existente | §6; [`06-plan-implementacion.md`](06-plan-implementacion.md) §9; simulador v3 (selector de sombra en la tarde) |
| 2026-11-09 | Pidió volver privado el repositorio de GitHub. Desde la sesión no se pudo (el entorno no permite cambiar la configuración del repo): lo hace el propietario en GitHub → Settings → Danger Zone → Change visibility → Private. Mientras tanto se mantienen las reglas de privacidad de `CLAUDE.md` | ⏳ propietario |
| 2026-11-09 | 4 fotos desde el centro del techo hacia el lado izquierdo (oeste), enviadas ~4:40 pm. Las anteriores eran del mismo lado, tomadas desde el borde. Se ve el sol detrás de los árboles: con el sol a ~12° y el campo de visión de la cámara se estimó un horizonte de árboles de ~26–30° al oeste | §6; perfil `06-datos/raw/horizonte_estimado_fotos_2026-11-09.txt`; [`06-plan-implementacion.md`](06-plan-implementacion.md) §9 |
| 2026-11-09 | Preguntó cuánto baja la sombra de los árboles en los escenarios analizados | [`06-plan-implementacion.md`](06-plan-implementacion.md) §9 (tabla resumen) |
| 2026-11-10 | Preguntó si conviene la batería para aprovechar la energía del mediodía | [`06-plan-implementacion.md`](06-plan-implementacion.md) §10: sí; óptimo 5–7,5 kWh con el plan (se paga en ~3,5–3,8 años) |
| 2026-11-10 | Preguntó si con venta de energía se ahorraría más. Informó costos de esa opción: ~7 M de instalación y certificación y ~10 M de inversor ⚠️ (fuente no indicada) | [`06-plan-implementacion.md`](06-plan-implementacion.md) §11 |
| 2026-11-10 | Pidió cotización de baterías | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md): según el manual, el SRNE acepta los protocolos PACE, Ruida, Aoguan, Oliter, Sunwoda, Daqin, SRNE, Pylontech y Vilion, y funciona sin batería (NOb); 11 opciones con precio; recomendadas Pylontech US3000C, Pytes E-BOX 5,12 kWh y Felicity 8,75 kWh |
| 2026-11-10 | Criterio para la batería: buena garantía y buena relación precio/kWh, que cubra como mínimo la noche con las costumbres actuales (aires 2–3 h c/u + iluminación + computadores). Propuso leer el medidor a las 6 pm y a las 6 am | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §6: recomendado 2 × Pytes E-BOX 48100R (10,24 kWh, ~8,6 M), sujeto a confirmar compatibilidad. ⏳ Lecturas del medidor de varias noches |
| 2026-11-10 | Pidió más información sobre la Pytes E-BOX 48100R | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §7: 50 A (2,56 kW) por módulo, así que hacen falta **mínimo 2**; garantía con operación a 0–45 °C, sin cobertura por rayos; el SRNE ASP no está en la lista oficial de Pytes (sí los SRNE HF/HES): ⏳ confirmar |
| 2026-11-10 | Pidió más opciones de batería buenas | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §8: Felicity FLA48314-EU 16 kWh (10,8 M, 0,68 M/kWh, 10 años) como primera opción si se confirma compatibilidad; 2 × Pytes como alternativa modular |
| 2026-11-10 | Compartió la ficha técnica de la batería GreenPoint tipo rack y precios cotizados: **5 kWh a $4 200 000 y 10 kWh a $6 900 000** (⚠️ confirmar IVA). La ficha lista SRNE entre las marcas compatibles; 150 A; garantía de 5 años | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §9 |
| 2026-11-10 | Pidió comparar los 3 modelos GreenPoint (5, 10 y 15 kWh); está preguntando el precio de la de 15 kWh | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §9.1: la de 10 kWh es la óptima; la de 15 kWh se justifica si cuesta ≤ ~8,5–9 M. ⏳ Precio de la ESS-KS3-16280 |
| 2026-11-10 | Preguntó en qué escenarios no alcanzaría la batería de 10 kWh | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §9.2: no alcanza en meses de calor (noches de 9–15 kWh), con el Aire 3 toda la noche, en días nublados, en cortes largos con aires y con los años |
| 2026-11-13 | Preguntó cuánto gasta cada aire por hora, la nevera y el congelador, y qué equipos explican el consumo | [`03-analisis-consumo.md`](03-analisis-consumo.md) §7: aires ~45–50 % del año (hasta ~66 % en meses de calor); consumo fijo ~9 kWh/día. ⏳ Preguntar por bomba de agua, ducha o calentador eléctrico y tipo de PC |
| 2026-11-13 | Los abanicos van todo el día. No hay bomba eléctrica; hay herramientas. Opina que el aire debe ser el principal consumidor | §5; [`03-analisis-consumo.md`](03-analisis-consumo.md) §7.5; inventario; simulador (abanicos activos) |
| 2026-11-20 | Confirmó en el manual el parámetro de batería NOb y pidió más evidencia de funcionamiento sin batería | [`06-plan-implementacion.md`](06-plan-implementacion.md) §12: el manual (modo UTI mezcla solar + red) y el folleto oficial SRNE 2026 (*without battery mode, anti-backflow*) incluyen el ASP4865U140-H |
| 2026-11-20 | **Instalación hoy.** Video del inversor funcionando (3:49 pm): pantalla NORMAL, sin fallas; PV1 251 V y PV2 250 V; red y salida 120 V; batería 10,8 V (lectura residual, no hay batería); indicadores BYPASS y MAIN FIRST. Verificó 01 = SUB y 08 = NOb. La hora está mal. Wi-Fi aún sin conectar. El ruido del ventilador se siente más que lo que se oye en el video; le recomendaron desconectarlo | §7; análisis del audio: ruido de banda ancha con tonos de 1–1,8 kHz (ventilador), sin zumbido de 60/120 Hz |
| 2026-11-23 | Compartió la ficha técnica y el manual de la Felicity FLA48314-EU (16 kWh) para revisión | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §10: 160 A, ≥8 000 ciclos al 90 %, 10 años, solo UN38.3; los pines no coinciden con el SRNE (cable personalizado; 32 = CAN, 33 = PYL); tierra < 1 Ω; DIP 1 + 5 |
| 2026-11-23 | Preguntó qué se conecta además de los bornes + y − de la batería, qué cable faltaba y si funciona sin cable de comunicación | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §10.5: potencia + datos + tierra; con batería, **cambiar 01 de SUB a SBU** (en SUB la batería solo se usa en cortes); sin cable funciona por voltaje (menos preciso) |
| 2026-11-24 | Compartió la oferta Black Week de Powertek Solar (23–27 nov): **Felicity 16 kWh 48 V a $6 600 000** (antes $7 125 000); 5,12 kWh a $2 760 000 | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §11: es la mejor opción del análisis. ⏳ Confirmar referencia, IVA, flete y garantía |
| 2026-11-24 | Confirmó el producto en la página de Powertek (Felicity 16 kWh, la única de 16 kWh; ficha y manual descargados de ahí). Sin descuento cuesta $7 125 000. Preguntó cuánto duran 8 000 ciclos y si el litio es lo mejor | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §11.1: FLA48314-EU confirmada; el LFP es la mejor química; vida estimada de 12–15+ años por envejecimiento, no por ciclos |
| 2026-11-29 | El ruido del inversor era un plástico: resuelto. El instalador dejó conectada una **batería de prueba**. Foto de la pantalla a las ~7 pm: PV 0 V, batería 55,2 V (LFP), red y salida 119 V, BYPASS activo y etiqueta "SOLAR FIRST": la casa se alimentaba de la red y no de la batería | Explicación: con 01 = SOL, sin sol pasa a la red; con SUB o UTI la batería solo se usa en cortes. **Usar 01 = SBU**, bajar 05 (por defecto 57,6 V) a ~53,6–54 V, subir 04 a ~48–49 V, poner 06 = OSO (solo solar) y 08 = tipo de batería. ⏳ Capacidad de la batería de prueba y si tiene cable de comunicación |
| 2026-12-01 | Compartió la ficha de la batería GreenPoint serie ES-BOX12 (5,12 / 10,24 / 14,34 / 16,08 kWh) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §12: mejores certificaciones que la Felicity (IEC 62619 + UL1973), 200 A, > 8 000 ciclos; garantía de 5 años. ⏳ Precio de la de 16,08 kWh; conviene si cuesta ≤ ~7,5–8 M |
| 2026-12-01 | Precios: **GreenPoint ES-BOX12 de 16,08 kWh (314 Ah) a $9 450 000**; **Felicity 16 kWh a $7,1 M + IVA** (≈ $8,45 M) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §12.1: recomendación Felicity (más barata y 10 años de garantía) salvo que se prioricen las certificaciones. ⏳ Confirmar si la GreenPoint incluye IVA |
| 2026-12-01 | Envío de ~$300 000 para "la otra" batería (se asume la Felicity, desde Yumbo ⚠️) | Total Felicity ≈ $8,75 M frente a GreenPoint ≈ $9,45 M; se mantiene la recomendación de la Felicity |
| 2026-12-01 | Confirmó que el envío de $300 000 es de la Felicity. Preguntó por la GoodWe GW16.1-BAT-LV-G10 y por la clasificación de marcas por gamas (Felicity frente a GreenPoint) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13: GoodWe es de gama alta, pero su compatibilidad con el SRNE no está confirmada; Felicity es mejor marca que GreenPoint y la GreenPoint ES-BOX12 está mejor certificada; se mantiene la Felicity |
| 2026-12-01 | Compartió la ficha oficial de la GoodWe Lynx A G4 16 kWh (GW16.1-BAT-LV-G10) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.1: mejor en papel (10 000 ciclos, IEC 62619/60730/63056, IP65), pero solo declara compatibilidad con inversores GoodWe y la garantía no figura. ⏳ Precio, garantía y compatibilidad con el SRNE |
| 2026-12-01 | La GoodWe Lynx A G4 16 kWh tiene **10 años de garantía** (informado por el propietario). Preguntó la referencia del inversor: SRNE ASP4865U140-H | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.1. ⏳ Precio de la GoodWe y si la garantía aplica con el SRNE |
| 2026-12-01 | Compartió una consulta con otra IA: la GoodWe no tiene protocolo directo con el SRNE. Preguntó qué hacer | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.1: modo voltaje, prueba CAN-PYL, intermediario o confirmación de garantía; sin garantía con el SRNE, no comprar |
| 2026-12-02 | Tiene **ambas baterías a $9 300 000** (se asume GoodWe Lynx A G4 y GreenPoint ES-BOX12 de 16 kWh ⚠️). Preguntó los ciclos de la GreenPoint (> 8 000 al 90 %, 65 % al final) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.2: GoodWe si garantiza con el SRNE; si no, Felicity |
| 2026-12-02 | Aclaró que las dos baterías al mismo precio son la **GreenPoint y la Felicity** (no la GoodWe). Cotizaciones: **Felicity $7 500 000 + IVA + $400 000 de envío** (≈ $9 325 000); **GreenPoint $9 000 000 con IVA + $350 000 de envío** ($9 350 000) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.3: precio igual; recomendada la Felicity por los 10 años de garantía; GreenPoint solo si se prioriza la certificación IEC 62619/UL1973 |
| 2026-12-02 | Pidió explicación de los 160 A de la Felicity | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.3: el SRNE pide como máximo ~150 A (6,5 kW con batería baja) y ~55–75 A en una noche típica; 160 A sobran y los 200 A de la GreenPoint no aportan. Sin cable de comunicación: 07 = 80 A |
| 2026-12-02 | Compartió la **lista oficial de compatibilidad de inversores de Felicity** (imagen, pág. 9/10): **SRNE** aparece entre los compatibles con sus baterías LiFePO4 de bajo voltaje. Pidió buscar la política de garantía de Felicity | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.4: política v5.0 (oct-2025), FLA-EU 48V = **"10 años (7+3)"**: año 1 cambio de celdas, años 2–7 reparación o reemplazo, años 8–10 solo inspección. Excluye rayos y sobretensión (→ DPS y tierra) y ventilación insuficiente; reclamo a través del proveedor |
| 2026-12-02 | Pidió buscar la política de garantía de GreenPoint | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.5: no hay política publicada (marca de importador; fabricante no identificado). La ficha dice 5 años; Emergente vende la misma de 16 kWh con **36 meses** por defectos de fábrica y envío por garantía a cargo del cliente. Se refuerza la Felicity |
| 2026-12-02 | Recordó que la GreenPoint que considera es la de la **ficha oficial de GreenPoint** (Serie ES-BOX12, ES-BOX12 MAX+(G)-B04 16,08 kWh; la misma de §12): **"5 años (bajo los términos de garantía)"**, energía procesada de 35 MWh | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.5: se toma 5 años como garantía de la marca (los 36 meses son de Emergente); el límite de 35 MWh no se alcanza en 5 años. Felicity 7 años efectivos frente a GreenPoint 5: se mantiene la Felicity. ⏳ Pedir al vendedor los términos de garantía por escrito |
| 2026-12-02 | Corrigió el precio de la Felicity: **FLA48314-EU 16 kWh 48 V, 8 000 ciclos al 90 %, $6 840 000 + IVA**; envío a Sabanalarga **~$430 000** (la cifra de $7,5 M + IVA + $400 000 queda superada) | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.6: total ≈ $8 569 600 frente a $9 350 000 de la GreenPoint (~$780 000 menos). Recomendada la Felicity |
| 2026-12-02 | Pidió indagar más la garantía de GreenPoint | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.7: GreenPoint es **marca propia de Comercializadora Sostenible S.A.S. (Cosostenible, Bogotá)**, que también distribuye SRNE ASP. Política CM-PO-01 (18-08-2026, Ley 1480): litio rack 5 años con reparación o cambio (incluye BMS y celdas); ES-BOX12 no nombrada (no listado = 1 año salvo factura); **cable de comunicación obligatorio**; mantenimiento documentado, o se reduce a 1 año; posible exigencia de RETIE y tarjeta CONTE; flete a Bogotá adelantado por el cliente. Se mantiene la Felicity; GreenPoint como alternativa con respaldo local |
| 2026-12-02 | Powertek le dijo que **la garantía de la Felicity la cubren ellos** | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.8: responsable local (Ley 1480: responsabilidad solidaria; la garantía legal incluye el transporte). Pedir el certificado escrito con plazo y condiciones. Se refuerza la Felicity |
| 2026-12-02 | Pidió el cuadro final de garantías, precios y datos técnicos (Felicity frente a GreenPoint) y el detalle de 160 A frente a 200 A | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §13.9: Felicity ≈ $8,57 M frente a $9,35 M; 7–10 años frente a 5; con el SRNE, los 200 A no aportan (límite de 140 A de carga, ~150 A de descarga a plena potencia, breaker DC de 160 A). Veredicto: Felicity |
| 2026-12-07 | Álbum de 11 fotos: pantallas del SRNE (páginas 1–7) y batería prestada **GreenPoint rack 51,2 V 200 Ah 10 240 Wh**, con cable de comunicación en RS485 y borne de tierra sin conectar. Informó: hoy activó la comunicación (antes trabajaba por voltaje); a las 7 am la batería estaba en **14 %** con alerta de bajo voltaje; bajó el voltaje mínimo y puso el mínimo de carga en 20 %. Pantalla: SBU ("BATT FIRST"); batería 20 % (42 Ah); FV hoy 2,1 kWh; **red cargó la batería 0,6 kWh**; FV acumulada 96,8 kWh; disipador del inversor 52 °C; carga máx. 140 A batería / 80 A red; hora 18:42 (posiblemente desajustada); firmware 8.20.14 | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §14: la noche consumió ~8,8 kWh (si empezó llena); no bajar voltajes; usar 61 = 25 %, 62 = 50 %, 58 = 15 %, 59 = 10 %, 60 = 100 %, 06 = OSO, 07 = 100 A; respaldo 04/05 = 48,0/53,6 V; 14/12/15 = 47,2/46,0/45,2 V; ajustar reloj; aterrizar la batería. Confirma que la de 16 kWh es el tamaño adecuado |
| 2026-12-07 | Va a aplicar los ajustes recomendados en §14. Cree que pudo haber puesto el 20 % en el parámetro de corte (59) en vez del de paso a la red (61); lo va a revisar | ⏳ Confirmar en qué parámetro quedó el 20 % y a qué % pasa a la red esta noche |
| 2026-12-07 | Valores SOC que tenía: **58 = 15, 59 = 5, 60 = 20, 61 = 10, 62 = 20**. El **60 = 20 %** (fin de carga) era el que limitaba la batería: con el BMS comunicado, el sol solo la cargaba hasta el 20 %. Ya configuró todo según la recomendación (58 = 15, 59 = 10, 60 = 100, 61 = 25, 62 = 50, y el resto de §14) | ⏳ Observar esta noche: % al anochecer y a qué % pasa a la red (debería ser 25 %) |
| 2026-12-07 | Con 61 = 25 % y 62 = 50 % el inversor pasó a la red (pantalla BYPASS; batería 21 % cargando con FV; casa 0,5 kVA; FV del día 3,9 kWh; red cargando hoy 0,6 kWh, sin cambio; reloj 21:44 de día). **Objetivo declarado:** ahora casi no hay cortes; la batería es para apoyar la FV de día y para la noche; que **llegue cargada a la noche**; no quiere usar la red mientras carga | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §14.1: nuevos valores **61 = 15, 62 = 20, 58 = 12, 59 = 10, 60 = 100**; con cortes frecuentes, subir 61/62 a 20–25/30–35 |
| 2026-12-07 | Aclaró el **objetivo del sistema: no consumir de la red**. La batería es para la noche, no para cortes (de día están los paneles); la red solo entra cuando la batería no dé abasto. Quiere una configuración que use paneles y batería. Pidió cómo ajustar la hora | [`07-cotizacion-baterias.md`](07-cotizacion-baterias.md) §14.2: **61 = 10, 62 = 15, 58 = 8, 59 = 5, 60 = 100**, SBU, OSO; hora en los parámetros 54 (AA:MM:DD) y 55 (HH:MM:SS) |
| 2026-12-07 | Foto de la pantalla del inversor tras ajustar la hora: reloj **12:10:21** (ya realista). Modo **BATT FIRST (SBU)**, estado INVERTER, NORMAL. FV 223 V; red 116 V conectada pero sin flujo hacia la casa; batería 52,9 V; salida 120 V. Flujo: los paneles cargan la batería y alimentan la casa | Hora ✅ corregida; la casa funciona con paneles y batería sin usar la red. Foto original no publicada |
| 2026-12-07 | Segunda foto, página de energías: FV del día **0,1 kWh** y red del día **0,0 kWh**; la vez anterior marcaban 3,9 y 0,6. Batería **26 %**, carga de la casa **0,5 kVA**, consumo acumulado de la casa **99,1 kWh**. Modo BATT FIRST (SBU), INVERTER, NORMAL; los paneles cargan la batería y alimentan la casa | Los contadores del día parecen haberse reiniciado al cambiar la fecha ⚠️ (por confirmar). La batería subió de 21 a 26 % sin usar la red. Pendiente: ver el % al anochecer y si llega a 100 % |
| 2026-12-07 | Fotos de las páginas 3 y 2 del inversor (hora no informada). **Pág. 3:** FV **PV2 1,0 kW**, red 0,0 kW, batería 53,1 V, casa 0,3 kW, **generación FV total 100,1 kWh** desde la instalación. **Pág. 2:** FV **PV1 5,0 A**, red 0,0 A, batería **26 A** cargando, casa 4,0 A, **fecha 26:12:07 ✅**. LED verde y amarillo encendidos | La pantalla alterna PV1 y PV2 (son 2 MPPT): FV total ≈ 2,2 kW. A la batería entran ≈ 26 A × 53 V ≈ 1,4 kW y a la casa 0,3 kW; **la red no aporta nada**. La batería no está limitada (el máximo es 140 A): toma todo lo que sobra del sol en ese momento. Los 100,1 kWh en 17 días (≈ 5,9 kWh/día) muestran que el cero-vertimiento sin batería recortaba la producción ⚠️ (estimado) |
| 2026-12-07 | Informó: batería en **31 %**, y aclaró que pasaron **solo 20 min** desde el 26 % | 5 % de 10,24 kWh ≈ 0,51 kWh en 20 min ≈ **1,5 kW**, coherente con los ≈ 1,4 kW medidos (26 A × 53 V): carga ≈ 15 %/h con el sol de ese momento. Si se mantiene, llegaría a ≈ 80–100 % al final de la tarde y alcanzaría para la noche. (Corrige una estimación anterior que suponía que el 26 % era de las 12:10) |
| 2026-12-07 | Video de 15 s (15:39:43–15:39:57) recorriendo todas las páginas, más una foto de la pág. 2. Preguntó por qué dice BATT FIRST y por qué subió de 46 a 47 % mientras grababa. **Pág. 1:** FV 208–211 V, red 115–118 V, batería 52,7 V, salida 120 V, hora OK. **Pág. 2:** FV ≈ 1,3–1,6 A por entrada, red 0,0 A, batería 5–6 A, casa 2,1–6,1 A, fecha 26:12:07. **Pág. 3:** FV ≈ 0,3 kW por entrada, red 0,0 kW, casa 0,3 kW, FV total 103,9 kWh. **Pág. 4:** FV del día 4,8 kWh, red→batería 0,0 kWh, **47 %**, 0,7 kVA, consumo total 101,4 kWh. **Pág. 5:** disipadores 44 °C (FV) y 52 °C (inversor), 60,0 Hz, Id 1. **Pág. 6:** 550 V, 48 V, bus 258 V, 6,5 kW, software 8.20.14. **Pág. 7:** máximos 140 A FV, 140 A batería, 80 A red; salida 1,0 kW; SIG. **Pág. 8:** batería 100 % (probable SOH ⚠️), 1,0 kVA, 1.06. **Pág. 9:** batería 101 Ah (probable capacidad restante ⚠️) | A las 15:40 el sol ya da poco (≈ 0,6 kW): cubre la casa (0,3 kW) y sobran ≈ 0,3 kW para la batería, por eso sube despacio. **Sin fallas**, temperaturas normales, **red en 0**. BATT FIRST = modo SBU configurado (prioridad sol → batería → red), no significa que la batería esté descargando. Proyección: ≈ 48–50 % al anochecer, ≈ 4 kWh útiles hasta el 10 %; podría pasar a la red de madrugada ⚠️ (estimado) |
