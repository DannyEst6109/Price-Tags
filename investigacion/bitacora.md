# Bitácora — Inteligencia comercial para pricing en Guatemala

Registro breve. Cada entrada nueva va arriba en su sección con fecha. Detalle en los módulos 01–06. El benchmarking vive en `06-sesion-4-benchmarking.md`.

## Tema y pregunta central
- **Tema (desde 2026-12-02):** vender **inteligencia comercial para pricing** en Guatemala. Las etiquetas electrónicas (ESL) pasan a ser una de las dos puertas de entrada, no el producto. Ver D7.
- **Objetivo:** innovar en la estrategia de pricing para generar más valor que los competidores actuales de la industria, empezando con clientes en Guatemala. Price Lab es el referente regional con el que comparar ese valor. El cómo (producto, cliente, puerta de entrada) se define en las próximas sesiones.
- **Industria:** abierta por ahora. Puede quedarse general o enfocarse en un nicho según lo que se investigue y pruebe.
- **Pregunta central:** ¿dónde duele más el problema de precios y en qué tipo de cliente de GT? ¿Es más ágil y conveniente empezar por **software de pricing** o por **hardware ESL**?
- **Pregunta original (2026-11-25, enfoque ESL):** ¿conviene entrar como integrador local de una marca existente, con qué cliente, qué marca y qué modelo de cobro, si la mano de obra barata alarga el repago? (PDF p.1, p.6, p.6–7). Los módulos 01–04 y el simulador responden a esta pregunta.

## Fuentes
| # | Fuente | Qué aporta | Confianza |
|---|--------|------------|-----------|
| F0 | PDF "Estudio ESL…" (24-nov-2026), 7 p., legible completo | Mercado, adopción en EEUU, cadena de valor, costos EEUU, riesgo regulatorio, retail GT, recomendación | Media: el propio PDF dice que abrió solo una página; cifras de costos de proveedores y blogs |
| F1 | README.md del repo | Tema y país | Alta, escueta |
| F2 | Vusion, Mexico Business News, Retail TouchPoints (mar-2026) | Walmart México: 1.7 M etiquetas, sin mención de GT | Alta |
| F3 | AGN, La Hora, USAC IIES | Salario mínimo 2026 no agrícola CE1 Q4,252.28 con bonificación | Alta |
| F4 | El Comercio, Banguat | Tipo de cambio ≈ Q7.62 (may-2026) | Media; confirmar del día |
| F5 | LatamList, Forbes Perú, Andina | Price Lab: US$360 mil pre-semilla; ESL en MX, PE, BO; 7 clientes en Perú (2024) | Media; datos de 2024 |
| F6 | sunmi.gt, rgis.gt, SYSCOM | Actores locales y marcas chinas de 2º nivel | Baja-media: vistas en resultados, no abiertas |
| F7 | Dialnet/Podium 2023 (datos MSPAS 2022); Living in Guatemala 2026 | Sucursales de cadenas de farmacia | Media; discrepan |
| F8 | Living in Guatemala, WIPO Lex, FAOLEX | Decreto 06-2003 Art. 18 (precio en moneda nacional); AG 777-2003 | Media; falta leer texto oficial |
| F9 | trade.gov, Stackry | DAI general 0–15%, IVA 12% sobre CIF+DAI | Baja para ESL específicamente |
| F10 | GMInsights, Fortune BI, Towards Packaging (sesión previa) | Mercado global y LatAm | Media |
| F11 | Webs de Vusion, Hanshow, Pricer, Hasar Perú, Price Lab, RGIS GT, SUNMI GT (leídas 2026-12-02) | Oferta, verticales, casos y escala de cada empresa | Alta en oferta; cifras autodeclaradas |
| F12 | Folleto SONDA "Góndola Conectada" (Vusion) | Modelo de integrador: diagnóstico → piloto 1–3 tiendas → despliegue → operación; caso "Walmart de México y Centroamérica" | Alta (documento de la empresa) |
| F13 | Tabulado, Mediabanco (sep-2026) | Huawei + XWeb, sin clientes ni cifras | Baja-media |
| F14 | Webs de Wiser, Omnia Retail y Competera (leídas 2026-12-05) | Productos, datos que piden, cobro, casos | Alta en oferta; cifras autodeclaradas |

## Hallazgos
- **H1** (2026-11-25): Ninguna cadena guatemalteca anuncia ESL; Walmart México sí (Vusion). **Respaldo** F0, F2.
- **H2**: El mercado global crece 13–21% anual; LatAm es chico. **Respaldo parcial** (F0, F10; no reverificado).
- **H3**: Cinco fabricantes dominan, pero hay marcas chinas de 2º nivel accesibles (ZKONG, SUNMI). **Matiza al PDF** (F6).
- **H4**: Con salarios de Guatemala (≈US$4.1/h con prestaciones) el ahorro de mano de obra solo da repago de 13.7 años en el caso base. **Modelo** (F3 + supuestos).
- **H5**: Ya hay actores locales: SUNMI vende ESL; RGIS anuncia instalación de ESL. **Por verificar** (F6).
- **H6**: Price Lab sí levantó capital (US$360 mil), opera pequeña. **Corrige al PDF** (F5).
- **H7**: Tres cadenas de farmacia con cientos de sucursales (Galeno, Cruz Verde–Meykos–Del Ahorro, Batres). **Respaldo**, cifras discrepan (F7).
- **H8**: El integrador cubre sus fijos con ~3 tiendas/año; el cuello de botella es que el cliente vea repago. **Modelo.**
- **H9** (2026-12-02): En GT nadie vende ESL con software de pricing. SUNMI vende hardware (e-paper, AP para 10 mil etiquetas, nube); RGIS **no vende etiquetas** ni software de pricing (sesión 4); su web solo anuncia mano de obra de instalación, sin marca ni proyectos. Son canal/socio, no competidores directos. **Respaldo** F11; corrige H5 (verificado).
- **H10**: La industria tiene 8 tipos de empresa (fabricante, fabricante "tienda conectada", fabricante POS, integrador TI, distribuidor POS, servicios en tienda, SaaS de pricing, POS/ERP y retail media). Ver `06-sesion-4-benchmarking.md`. **Análisis** F11–F13.
- **H11** (corregida 2026-12-02): Price Lab **empezó por software**, desde el problema de los cambios de precio (lo dice su CEO). No vende etiquetas, pero sus casos de éxito las incluyen. **Hipótesis sin evidencia:** un aliado instala etiquetas conectadas a su plataforma en cada implementación. Dice operar en 11 países. Casos: +28% margen (farmacia Bolivia), +40% ventas (electrodomésticos). Lista de clientes con nombres que operan en GT (Distelsa, Max, Unicomer, Novex). **Respaldo** F5, F11; presencia en GT **por verificar**.
- **H12**: Los mediadores venden ESL colgados de una relación previa (TI: SONDA; fiscal/POS: Hasar con Pricer; RGIS tiene la relación de inventarios pero hoy no vende etiquetas) y empiezan con un diagnóstico (no confirmado que se cobre; corregido 2026-12-05). **Respaldo** F11, F12.
- **H13**: El argumento que cierra la venta afuera es margen, ventas, exactitud y retail media, no horas de etiquetado. Coincide con H4. **Respaldo** F11, F12.
- **H14** (2026-12-05): El software de pricing tiene tres niveles (inteligencia de mercado, reglas, elasticidad) y cada uno pide más datos. **Respaldo** F14.
- **H15** (2026-12-05): Optimizar con elasticidad exige historial: Competera pide 3 meses (motor estadístico) o 24 (red neuronal), y su cliente ideal supera US$500 M de ingresos. **Respaldo** F14.
- **H16** (2026-12-05): Omnia publica un plan desde €399/mes; el SaaS de monitoreo y reglas no es solo para grandes. **Respaldo** F14. Guía de desarrollo propuesta en `06`, sección 9 (sin validar).

## Supuestos (sin verificar)
- S1: Supermercado mediano GT ≈ 10,000 etiquetas y US$3 M de ventas por tienda.
- S2: 1,500 cambios de precio por semana por tienda (base).
- S3: Precio FOB US$6/etiqueta, internación 15%, licencia US$0.60/etiqueta/año.
- S4: Mejora de margen por exactitud y promociones = 0.2% de ventas (base).
- S5: Las horas liberadas se convierten en ahorro real de planilla.
- S6: La Diaco acepta un precio digital como exhibición válida.
- S7: Fabricantes aceptarían a un distribuidor nuevo con volumen de pocas tiendas al año.

## Preguntas abiertas
- Q1: Texto exacto del Decreto 06-2003 y sanciones por precio distinto al cobrado.
- Q2: ¿RGIS Guatemala instala ESL hoy? ¿Con qué marca y para quién?
- Q3: Términos de distribuidor de Hanshow, SOLUM, Pricer y una marca china (mínimos, margen, exclusividad, API).
- Q4: Partida arancelaria y DAI de las ESL.
- Q5: Cambios de precio por semana y discrepancias góndola–caja en una cadena real.
- Q6: Inflación y frecuencia de promociones en Guatemala 2025–2026.
- Q7: Número actual de sucursales por cadena de farmacia.
- Q8 (2026-11-27): ¿El despliegue Vusion de Walmex incluye Walmart Centroamérica/Guatemala? (Packaging Insights lo titula así). **Avance 2026-12-02:** el folleto de SONDA (F12) titula el caso "Walmart de México y Centroamérica"; falta confirmar tiendas en GT y quién instala.
- Q9 (2026-12-02): ¿Price Lab atiende en Guatemala a Distelsa/Max, Unicomer y Novex? Si sí, es competidor directo en pricing para electrónica y ferretería.
- Q10: ¿Qué segmento de GT tiene más dolor medible y menos competencia: supermercado mediano, farmacia, mascotas, ferretería o conveniencia? (tema de la sesión 5)
- Q11 (2026-12-05): ¿Qué competidores publican precios en línea en Guatemala, por segmento? Define si el monitoreo por scraping es viable.

## Escenarios
Simulador: https://claude.ai/artifact/NpKbi34nLb2uou2ggHMRhy · modelo en `modelo.js`.
| Escenario (2026-11-25) | Repago cliente | VPN 5 años | Caja integrador año 5 |
|---|---|---|---|
| Base | 6.6 años | −US$37 mil | US$944 mil |
| Favorable | 1.1 años | +US$148 mil | US$3.3 M |
| Desfavorable | no paga | −US$169 mil | −US$79 mil |
| Farmacia | 10.7 años | −US$17 mil | US$1.17 M |

## Decisiones
- D1 (2026-11-25): Avanzar con hipótesis de trabajo mientras llegaba la propuesta completa.
- D2 (2026-11-25): Llegó el PDF; se adopta como fuente inicial F0. La pregunta central pasa a ser la viabilidad del modelo de integrador.
- D3 (2026-11-25): El simulador modela dos pisos (cliente y integrador) porque la venta depende del repago del cliente.
- D4 (2026-11-25): Prioridad de validación: auditoría de exactitud de precios, conector POS→papel, conversación con cadenas de farmacia (módulo 4).
- D5 (2026-11-27): Sesión 3 dedicada a benchmarking de 6 casos (Price Lab, Walmex+Vusion, Muffato+Hanshow, SONDA+Cisco, XWeb+Huawei, RGIS/SUNMI). Agenda en `05-sesion-3-benchmarking.md`.
- D6 (2026-12-02): Sesión 4 cerró el benchmarking (9 empresas). Hipótesis de trabajo para la sesión 5: entrar **por el problema, con servicio o software sin hardware**, en un segmento que Price Lab no cubra en GT, y sumar ESL vía socio local (SUNMI equipo; RGIS como posible mano de obra) cuando el dato lo justifique. Detalle en `06-sesion-4-benchmarking.md`.
- D7 (2026-12-02): **Cambio de enfoque: de "price tags" a pricing.** El producto es inteligencia comercial para pricing; software y ESL son dos posibles puertas de entrada. Sigue abierto el debate de cuál es más ágil y conveniente para empezar, y en qué cliente duele más. El objetivo es innovar en la estrategia de pricing para generar más valor que los competidores actuales de la industria, empezando con clientes en Guatemala; Price Lab es la referencia para medir ese valor. La industria queda abierta por ahora y puede pasar a un nicho según lo que se investigue y pruebe.
