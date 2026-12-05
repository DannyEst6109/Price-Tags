# Sesión 4 · Benchmarking de empresas ESL y pricing (Guatemala e internacional)

**Fecha de la sesión:** 2026-12 (sesión 4) · **Documento armado:** 2026-12-02 · **Ampliado y revisado:** 2026-12-05 (Wiser, Omnia Retail, Competera; 12 empresas en total)
**Enfoque del proyecto tras esta sesión (D7):** vender inteligencia comercial para pricing con el objetivo de innovar en la estrategia de pricing para generar más valor que los competidores actuales de la industria, empezando con clientes en Guatemala; software o ESL como puerta de entrada, todavía en debate.
**Para qué sirve:** consulta rápida de quién hace qué en la industria, con qué cliente y cómo empezó. Es el insumo de la sesión 5: **qué problema duele más, a qué tipo de cliente en Guatemala, y si conviene entrar por hardware o por software (SaaS)**.

> **Cómo leer la confianza:** **A** = lo dice la página de la empresa o un documento suyo (leído el 2026-12-02; Wiser, Omnia y Competera el 2026-12-05) · **B** = prensa o búsqueda, no la fuente primaria · **C** = inferencia nuestra o conocimiento general sin reverificar. Las cifras de las empresas son autodeclaradas.
> **No leído:** la hoja de Google compartida en la sesión es privada y no se pudo abrir. Si tiene datos que no estén aquí, hay que pasarlos a mano.

---

## 1. Resumen en 8 puntos

1. **En Guatemala nadie vende ESL con estrategia de precios.** SUNMI (vía su distribuidor local) vende el hardware. RGIS **no vende etiquetas**: es una empresa de inventarios y auditorías; su web publica un servicio de instalación (mano de obra), sin marca ni proyectos visibles. Ninguno ofrece software de pricing ni análisis. No son competidores directos; son **canal o socio posible**.
2. **La industria tiene más de 3 roles.** Las 3 capas que vimos en la sesión (fabricante, mediador, pricing con IA) se abren en **8 tipos** (sección 2). La diferencia entre mediadores importa: no es lo mismo un integrador TI (SONDA) que un distribuidor de POS (Hasar) o una empresa de mano de obra en tienda (RGIS).
3. **Los fabricantes de etiquetas revisados (Vusion, Hanshow, Pricer) empezaron con hardware y hoy venden "tienda conectada".** Vusion, Hanshow y Pricer suben hacia software, IA, retail media y analítica. El hardware se volvió la puerta de entrada, no el margen.
4. **Price Lab empezó por el software: por el problema de los cambios de precio.** Así lo cuenta su CEO. Hoy vende solo SaaS de pricing; no vende etiquetas, pero sus casos de éxito sí incluyen etiquetas electrónicas. Nuestra sospecha (sin evidencia): las agregan en las implementaciones mediante un aliado que instala etiquetas conectadas a su plataforma. Dice operar en 11 países y su lista de clientes incluye nombres de Guatemala/Centroamérica (Grupo Distelsa, Max, Unicomer, Novex; **verificar**). Es la mejor evidencia que tenemos de que **se puede entrar por software y traer el hardware de un aliado**.
5. **El argumento que cierra la venta no es la mano de obra.** Los casos con cifras hablan de **ventas y margen** (Price Lab: +28% margen en farmacia, +40% ventas en electrodomésticos), **exactitud góndola–caja** y **retail media**. Coincide con nuestro modelo: con salarios de Guatemala, el ahorro de horas no paga el proyecto.
6. **Walmart ya trae Vusion a Centroamérica.** El folleto de SONDA titula el caso "Walmart de México y Centroamérica". Valida el mercado y deja a Vusion como proveedor del jugador más grande (responde en parte a Q8).
7. **El software de pricing no es un solo producto.** Hay tres niveles: **inteligencia de mercado** (Wiser), **monitoreo + reglas** (Omnia) y **optimización con elasticidad** (Competera, Price Lab). Cada nivel pide más datos del cliente que el anterior (secciones 3.3 y 9).
8. **Los datos del cliente limitan lo que se puede vender.** Competera pide 3 meses de transacciones para su motor de elasticidad y 24 meses para el de redes neuronales. Son requisitos de un proveedor, no una regla universal; aun así, conviene suponer que un cliente sin historial limpio empieza por monitoreo y reglas.

---

## 2. Tipos de empresa (versión ampliada)

| # | Tipo | Qué hace | Cómo gana dinero | Ejemplos vistos | Qué significa para nosotros |
|---|---|---|---|---|---|
| T1 | **Fabricante global + plataforma** | Diseña y produce etiquetas, rieles y gateways; vende su plataforma de gestión en la nube | Venta de hardware + licencia/SaaS por etiqueta o tienda | Hanshow, Pricer | Proveedor. Exigen volumen y suelen vender por socios |
| T2 | **Fabricante "tienda conectada"** | T1 + IA, visión por computadora, retail media, integración con POS/ERP | Hardware + suscripción a plataforma + reparto de retail media | Vusion | Proveedor del jugador grande (Walmart). Difícil competir de frente |
| T3 | **Fabricante de dispositivos de comercio (POS) que añade ESL** | Vende POS, terminales y, como línea adicional, ESL con nube propia | Venta de equipo; nube incluida | SUNMI, Huawei | Hardware accesible para medianos y PyME; ya presente en GT |
| T4 | **Integrador TI regional** | Revende un fabricante y pone consultoría, integración con POS/ERP, piloto, instalación, mesa de ayuda | Proyecto + servicios gestionados recurrentes | SONDA (con Vusion), XWeb (con Huawei) | El modelo "integrador" que planteaba el PDF. Gana por relación con TI del cliente |
| T5 | **Distribuidor de tecnología retail / POS** | Agrega ESL al catálogo de equipos que ya vende (impresoras fiscales, RFID, cartelería) | Margen de reventa + soporte | Grupo Hasar (Pricer), A. Melville GT (SUNMI, inferido) | Canal con base instalada de clientes. Socio natural para llegar al hardware |
| T6 | **Servicios en tienda (mano de obra especializada)** | Inventarios y auditorías; puede ofrecer la mano de obra para instalar etiquetas, pero **no las vende** | Tarifa por servicio o por proyecto | RGIS Guatemala | Socio de operación. Ya hace **auditoría de exactitud de precios** (nuestra idea 1) |
| T7 | **SaaS de pricing** (tres niveles: T7a inteligencia de mercado · T7b monitoreo + reglas · T7c optimización con elasticidad) | Recoge precios de competidores; según el nivel, reprecia con reglas o estima elasticidad con ventas del cliente | Suscripción o pago por dato | T7a Wiser · T7b Omnia · T7c Competera, Price Lab (los productos se traslapan) | Capa estratégica. Funciona **sin** etiquetas |
| T8 | *(por mapear)* **Proveedores de POS/ERP locales y redes de retail media** | Tienen el dato de precios del cliente o venden su espacio en tienda | Licencia ERP/POS; venta de publicidad | No revisados aún | Quien tiene la integración POS decide mucho. Mapear en GT |

**Lectura:** el valor se mueve hacia arriba (T7 y la parte de software de T2), y la relación con el cliente la tienen quienes ya están dentro (T4, T5, T6). El hardware puro (T1, T3) se está volviendo commodity, sobre todo con marcas chinas.

---

## 3. Fichas por empresa

Plantilla fija: tipo · origen · cómo empezó · qué vende · proveedor de hardware · clientes y categorías al alcance · modelo de cobro · escala · casos de éxito · presencia LatAm/GT · argumento principal de venta · qué es para nosotros · lección · confianza.

### 3.1 Internacionales

#### Vusion (antes SES-imagotag) · T2
| Campo | Detalle |
|---|---|
| Origen | Francia, 1992 (como SES); cotiza en Euronext París **(C)** |
| Cómo empezó | **Hardware:** etiquetas electrónicas. Hoy se presenta como plataforma de tienda conectada **(C para el origen; A para la oferta actual)** |
| Qué vende | 3 bloques: **Intelligence** (VusionLive con IA para operación, visión por computadora, retail media), **IoT** (etiquetas V-Series y E-Series, rieles EdgeSense con BLE), **Connect** (VusionOX, nube IoT). Integra con POS y ERP **(A)** |
| Hardware | Propio. Etiquetas de 1.5" a 9.7", color, LED 7 colores, versiones congelador (−25 °C) e IP68, NFC/QR, batería hasta 15 años, reacondicionables **(A)** |
| Categorías al alcance | Supermercados (Walmart, Carrefour, Auchan, Coop), conveniencia (Walmart Express), belleza (Sephora), deportes (Decathlon), moda, óptica, licorerías **(A)** |
| Tamaño de cliente | Grandes cadenas; también casos de tiendas independientes en EEUU (Lee's Discount Liquor, Westside Market) **(A)** |
| Modelo de cobro | No publicado. Cita a IDC: costo unitario de US$6–25 por etiqueta y repago de 12–24 meses **(A, cifra de terceros)** |
| Escala | 780 M+ etiquetas, 80,000+ tiendas, 350+ retailers (web). El folleto de SONDA dice 650 M+: **cifras no cuadran, usar rango** **(A)** |
| Casos con cifras | Lee's Discount Liquor: precios 8 veces más rápido. Kavanagh's: hasta 10 h/semana menos en etiquetado. Decathlon: 700 tiendas al 2T-2026, sin hardware de red adicional. Walmart México y Centroamérica: 1.7 M etiquetas y 180 mil rieles. Genéricos: hasta 2 h/día menos detectando huecos, +7% disponibilidad, +2% ventas **(A)** |
| LatAm / GT | Walmart de México **y Centroamérica** (folleto SONDA, 2026). Distribuye vía integradores como SONDA **(A)** |
| Argumento de venta | Tienda conectada: exactitud, disponibilidad en góndola, e-commerce local (picking) y **retail media como fuente de ingreso** |
| Para nosotros | Referencia y posible proveedor premium; difícil que acepte a un integrador pequeño |
| Lección | El ingreso por **retail media** ayuda a pagar el hardware: el repago deja de depender solo de ahorro |

#### Hanshow · T1
| Campo | Detalle |
|---|---|
| Origen | China (Beijing). La web dice 2011 en un lado y 2012 en otro **(A, contradice)** |
| Cómo empezó | **Hardware:** "fundada para perfeccionar la tecnología ESL", solo etiquetas al inicio **(A)** |
| Qué vende | Etiquetas (Nebular, Lumina, Polaris, Stellar), pantallas de marketing en lineal, solución de energía, robot de inventario, carrito inteligente, monitoreo de góndola con IA, autocobro, nube ALL STAR **(A)** |
| Hardware | Propio. Nebular: LED 7 colores, NFC, IP68, batería 15 años; Lumina Aqua para frescos; primera ESL solar (2022) **(A)** |
| Categorías al alcance | Supermercados, electrónica, ferretería/DIY (Leroy Merlin), farmacia, moda/calzado **(A)** |
| Tamaño de cliente | Grandes cadenas: dice atender a más de la mitad del top 100 mundial **(A)** |
| Modelo de cobro | Hardware + SaaS (10 M+ etiquetas en "un solo SaaS", 2021) **(A)** |
| Escala | 55,000+ tiendas en 70+ países; 10 M etiquetas enviadas en 2018 **(A)** |
| Casos | Wu Mart (China, 1 M+ etiquetas, 2017); Intermarché, SPAR, System U, Leroy Merlin; Muffato GO en Brasil (sesión 3) **(A/B)** |
| LatAm / GT | Brasil (Muffato). Sin presencia en GT conocida **(B)** |
| Argumento de venta | Hardware de calidad a escala, luego tienda inteligente |
| Para nosotros | Proveedor posible de gama media-alta; abrió filiales en Europa vía socios |
| Lección | Un fabricante chino llegó al top mundial **en 10 años** empezando por un cliente doméstico grande (Wu Mart) |

#### Pricer · T1
| Campo | Detalle |
|---|---|
| Origen | Suecia (Estocolmo), ~1991; cotiza en Nasdaq Estocolmo **(C; web confirma 30 años y sección de inversionistas)** |
| Cómo empezó | **Hardware** **(C)** |
| Qué vende | Etiquetas SmartTAG Color (hasta 6 colores), HangTAG para ganchos, pantallas Pricer Avenue para publicidad en lineal, plataforma **Pricer Plaza**. Casos de uso: exactitud, reposición, click & collect, mermas, buscador de productos **(A)** |
| Hardware | Propio. Comunicación **óptica infrarroja** (no radio), actualización en menos de 1 s, batería hasta 10 años, NFC **(A)** |
| Categorías al alcance | Supermercados (frescos, lácteos, comida preparada); resto no detallado **(A)** |
| Modelo de cobro | Indirecto: portal y academia de socios, "ecosystem partners" **(A)** |
| LatAm / GT | Vía distribuidores: Grupo Hasar (AR, MX, CL, PE, UY) y Toledo do Brasil **(A/B)** |
| Para nosotros | Proveedor con modelo de socios ya armado en LatAm. Pedir condiciones (Q3) |
| Lección | El fabricante **no** busca vender directo en mercados chicos: usa distribuidores de POS ya establecidos |

#### Huawei (Smart Retail) + XWeb · T3 + T4
| Campo | Detalle |
|---|---|
| Origen | Huawei: China. XWeb: "empresa de soluciones", aparentemente Chile; no hay datos de su historia **(B)** |
| Cómo empezó | Huawei: telecom y nube; las ESL son parte de su kit en la nube "Huawei Smart Retail". XWeb: sin datos **(B)** |
| Qué venden | Etiquetas con precio, descuentos, información y QR; integración con inventario; cámaras en repisas para alertas de quiebre; recomiendan 5G y nube **(B)** |
| Proveedor hardware | Huawei (inferido; el artículo no lo dice explícito) **(C)** |
| Categorías al alcance | Supermercados, conveniencia, multitiendas, **cadenas de farmacias** (mencionadas como objetivo, no como clientes) **(B)** |
| Clientes / cifras | Ninguno nombrado. Lanzamiento de sep-2026 **(B)** |
| Para nosotros | Ejemplo del modelo "integrador local + marca china", nuestra alternativa B |
| Lección | Sin clientes ni cifras, es un anuncio, no un caso de éxito. Seguirlo |

### 3.2 Mediadores en LatAm

#### SONDA · T4 (integrador de Vusion)
| Campo | Detalle |
|---|---|
| Origen | Chile, 1974; integrador TI con operaciones en LatAm; cotiza en Santiago **(C)** |
| Cómo empezó | **Servicios TI** (infraestructura, integración, servicios gestionados); ESL es una línea nueva **(C/A)** |
| Proveedor hardware | **Vusion** ("Vusion pone la tecnología, SONDA la hace funcionar") **(A)** |
| Qué vende | "Góndola Conectada" por etapas: 1) ESL sincronizadas con caja, 2) retail media, 3) tienda conectada (visibilidad, incidencias, tareas). Precios dinámicos para frescos próximos a vencer **(A)** |
| Cómo vende | 1) **Diagnóstico** (frecuencia de cambios, horas de etiquetado, errores, quiebres, potencial de retail media) → caso de negocio · 2) Diseño y **piloto de 1–3 tiendas** con integración a precios, inventario y caja · 3) Despliegue nocturno por fases · 4) Mesa de ayuda, mantenimiento y monitoreo **(A)** |
| Categorías al alcance | Supermercados, farmacia/belleza (imágenes del folleto), deportes (referencia Decathlon) **(A/C)** |
| Argumento de venta | Eficiencia, exactitud góndola–caja, disponibilidad y **nuevo ingreso de retail media** **(A)** |
| LatAm / GT | Folleto firmado #SONDAConoSur. Presencia en GT no confirmada **(A/C)** |
| Para nosotros | Es el modelo de integrador más parecido al que planteaba el PDF, pero con espalda de empresa grande |
| Lección | **Empiezan con un diagnóstico**, no con las etiquetas (no confirmado que lo cobren). Es exactamente nuestra idea 1 (auditoría de exactitud) |

#### Grupo Hasar · T5 (distribuidor de Pricer)
| Campo | Detalle |
|---|---|
| Origen | Argentina; conocido por **impresoras fiscales homologadas**; filiales en AR, MX, CL, PE, UY y EEUU (Florida) **(B)** |
| Cómo empezó | **Hardware de punto de venta** (impresoras fiscales), luego soluciones retail **(B)** |
| Proveedor hardware | **Pricer** (ficha de producto con modelos HD200, HD150); otros socios: Zebra, Toshiba, Datalogic, Digi **(A/B)** |
| Qué vende | Etiquetas Pricer, RFID, cartelería digital (DEX Manager de SIA), cajeros no bancarios. Servicios de instalación y plataforma propia: **no publicados** **(A/B)** |
| Categorías al alcance | Retail general; clientes no leídos **(C)** |
| Para nosotros | Modelo de "distribuidor que ya está en la caja del cliente". En GT el equivalente sería un proveedor de POS o impresoras |
| Lección | El ESL se vende mejor **colgado de una relación previa** (fiscal/POS), no como producto suelto |

#### Price Lab · T7c (empezó por software)
| Campo | Detalle |
|---|---|
| Origen | Perú, 2021; fundadora Vania Rivero; pre-semilla US$360 mil (iThink VC) **(B)** |
| Cómo empezó | **Software.** Su CEO cuenta que la empresa nació del **problema de los cambios de precio**, no de un producto de hardware **(B, revisado en la sesión 4)**. No hay evidencia de que haya empezado vendiendo etiquetas. Nota: una nota de Andina de sus inicios se titula "diseña etiqueta digital de precios"; la leemos como parte de la solución, no como su origen **(B)** |
| Qué vende | **SaaS de pricing**: 1) monitoreo de competencia (scraping de precios, promos, stock), 2) KPIs y recomendaciones por reglas, 3) IA de optimización por SKU (elasticidad, estacionalidad, canasta, canibalización). API REST. **No vende etiquetas** como producto, pero sus **casos de éxito incluyen etiquetas electrónicas** **(A/B)** |
| Proveedor hardware | No publicado. **Hipótesis nuestra (sin evidencia):** subcontrata a un aliado que instala etiquetas conectadas a su plataforma en cada implementación **(C)** |
| Categorías al alcance | Electrónica y electrodomésticos, **farmacias**, **veterinaria/mascotas**, supermercados, QSR (Burger King, Delosi), telecom (Claro), combustibles (Repsol), ferretería, e-commerce **(A, clasificación nuestra C)** |
| Tamaño de cliente | Medianas y grandes cadenas con equipo comercial y catálogo amplio **(C)** |
| Modelo de cobro | B2B, venta con demo, sin precios públicos **(A)** |
| Escala | "11 países de LatAm"; Early Stage 100 México 2026; 7 clientes en Perú en 2024 **(A/B)** |
| Casos con cifras | Electrodomésticos: **+40% ventas** vs Black Weekend anterior · Farmacia líder en Bolivia: **+28% margen de contribución** tocando solo el 22% del catálogo · Retail: **+19% ventas** en su primer diciembre · QSR: **+6.4% margen bruto** con 783 recomendaciones en un mes **(A, autodeclarado)** |
| LatAm / GT | MX, PE, BO, CL y otros. **En su lista de clientes aparecen Grupo Distelsa, Max, Unicomer y Novex, que operan en Guatemala** **(A el logo; C que sea su operación en GT, verificar)** |
| Argumento de venta | Margen y ventas, no ahorro operativo |
| Para nosotros | **Competidor directo si entramos por software de pricing**, sobre todo en electrónica. Es el modelo más parecido a lo que podríamos hacer: software propio + hardware de un aliado |
| Lección | **Empezar por el problema, con software** (un solo caso, no prueba que siempre escale): dice operar en 11 países sin fabricar ni vender etiquetas. El hardware entra como complemento de la implementación, probablemente vía un aliado (V9) |

### 3.3 SaaS de pricing fuera de LatAm (leídos el 2026-12-05)

#### Wiser · T7a (inteligencia de mercado)
| Campo | Detalle |
|---|---|
| Origen | EEUU, sede en San Francisco; oficinas en Monterrey, Francia e India. Año de fundación no publicado en las páginas leídas **(A)** |
| Cómo empezó | No publicado |
| Qué vende | 3 productos: **Price Intelligence** (monitoreo y recomendaciones por reglas), **Market Intelligence** (para marcas: precio, promos, disponibilidad, reseñas) y **MAP Intelligence** (vigila que los revendedores respeten el precio mínimo anunciado) **(A)** |
| Cliente | Minoristas **y marcas**: "300+" **(A)** |
| Categorías | Ropa, electrónica, mejoras del hogar, electrodomésticos, venta en línea, cuidado personal **(A)** |
| Datos de competidores | Extracción web propia, varias veces al día; emparejamiento de productos automático y manual **(A)** |
| Datos del cliente | Menciona cruzar sus datos con ventas o inventario del cliente. **No dice** que use el historial de ventas para fijar precios **(A)** |
| Optimización | Recomendaciones por reglas. **Elasticidad: no publicada** **(A)** |
| Integraciones | API de precios, webhooks, conexión con ERP (sin nombrarlos), CSV **(A)** |
| Modelo de cobro | No publicado. Venta con demo; ofrece una **comparación de precios gratuita** como gancho **(A)** |
| Escala y casos | 45+ países. The Very Group: 500+ cambios de precio al día. "25% de margen" y "25% de ventas" promedio, sin cliente ni método. El sitio da cifras de productos rastreados que se contradicen **(A, autodeclarado)** |
| LatAm / GT | Oficina en Monterrey; no nombra clientes latinoamericanos ni Guatemala **(A)** |
| Para nosotros | Referente de monitoreo y de venta a **marcas**, no solo a tiendas |
| Lección | Hay un segundo pagador: la **marca o distribuidor** que quiere saber a qué precio se vende su producto **(C)** |

#### Omnia Retail · T7b (monitoreo + reglas)
| Campo | Detalle |
|---|---|
| Origen | Países Bajos (Ámsterdam), 2012; oficina en Alemania. En 2021 compró Patagona **(A)** |
| Qué vende | Monitoreo de competidores y precio dinámico con un **árbol de reglas sin código**, explicación de cada precio, límites de seguridad (piso, techo, margen), asistente de IA que recomienda **(A)** |
| Cliente | Minoristas y marcas; plan **SMB** y plan **Enterprise**; "390+" clientes **(A)** |
| Categorías | Electrónica, automotriz, bebé, moda, belleza, hogar, mascotas, deportes, farmacia, exteriores **(A)** |
| Datos de competidores | Scraping propio, más conexiones con comparadores de precios (Google Shopping, idealo) y marketplaces; empareja por GTIN, ASIN o ID propio **(A)** |
| Datos del cliente | Seguimiento de margen e ingresos con datos de ventas y pedidos. Guarda 30 días de historial de precios recogidos (según su página de monitoreo) **(A)** |
| Optimización | Reglas como núcleo. Menciona elasticidad en una pregunta frecuente, **sin describir el modelo** **(A)** |
| Integraciones | Shopify, Shopware, Plentymarkets, JTL, API. ESL: no publicado **(A)** |
| Modelo de cobro | **Desde €399 al mes** (SMB: una tienda en línea, hasta 5 usuarios); Enterprise a la medida **(A)** |
| Casos | Philips: −75% quejas por precios. Harman: cumplimiento de precio de 70% a 100%. Electronic Partner: +50% ventas en línea en piloto de 7 semanas (el sitio aclara que no fue solo por precio dinámico) **(A, autodeclarado)** |
| LatAm / GT | Sin presencia publicada; sitio sin versión en español **(A)** |
| Para nosotros | **Modelo de producto de referencia para una primera versión:** reglas explicables sin necesitar historial largo. Única de las tres con precio público |
| Lección | La confianza se vende: **explicar por qué cambió un precio** y poner límites **(C)** |

#### Competera · T7c (optimización con elasticidad)
| Campo | Detalle |
|---|---|
| Origen | Oficinas en EEUU, Reino Unido y Singapur; sede no publicada; fundada en 2017 según su "about". Prensa y búsquedas le atribuyen raíces ucranianas **(A / B)** |
| Qué vende | 1) **Competitive Data** (scraping y emparejamiento) · 2) **Pricing Platform** con motor de elasticidad (Adaptive) y de red neuronal (Contextual) · consultoría **(A)** |
| Cliente | Medianos y grandes. Su perfil ideal: venta al consumidor, **ingresos de más de US$500 M y 10,000+ SKUs** **(A)** |
| Categorías | Supermercado, belleza y salud, electrónica, hogar/ferretería, moda, autopartes, deportes, mascotas **(A)** |
| Datos de competidores | Scraping propio; emparejamiento con IA y revisión humana; 95% de precisión garantizada por contrato **(A)** |
| Datos del cliente | Ventas y surtido: **3+ meses** (Adaptive) o **24 meses** (Contextual) **(A)** |
| Integraciones | Bases de datos (Oracle, SQL Server, PostgreSQL, MySQL, SAP HANA), API, SFTP, Snowflake; exporta a ERP/POS. ESL: no publicado **(A)** |
| Implementación | Datos de competidores en 14 días; plataforma en hasta 60 días; **todo empieza con un piloto con indicadores acordados** **(A)** |
| Modelo de cobro | Datos: pago por uso. Plataforma: propuesta según SKUs, mercados y canales. Sin tarifas públicas **(A)** |
| Casos | NOVUS (supermercado, Ucrania): +6.7% ganancia, +0.3% ventas. Piloto en supermercado de Europa del Este: +7% ganancia en 8 semanas. Flaconi: −50% tiempo dedicado a precios. Cifras de precisión y de clientes varían entre páginas **(A, autodeclarado)** |
| LatAm / GT | No publicado en las páginas leídas **(A)** |
| Para nosotros | Muestra a dónde llegar. Su cliente ideal es mucho mayor que la mayoría de cadenas guatemaltecas **(C)** |
| Lección | **Separar el dato del optimizador:** se puede vender primero el monitoreo y subir después **(C)** |

### 3.4 Guatemala

> Ninguna empresa local vende ESL **con** estrategia de precios. Lo que hay es hardware suelto (SUNMI) y servicios de inventario y auditoría (RGIS).

#### SUNMI Guatemala (distribuidor local, probablemente A. Melville) · T3 + T5
| Campo | Detalle |
|---|---|
| Origen | SUNMI: China (Shanghái), fabricante de POS Android **(C)**. Distribuidor en GT: las redes del sitio apuntan a **A. Melville** **(C, inferido)** |
| Cómo empezó | **Hardware POS** (terminales móviles, POS de mostrador, kioscos, pagos) **(A)** |
| Qué vende en ESL | Etiquetas e-paper de 2.13" a 7.5" (BWR, LED 7 colores, NFC, batería 5 años, versión congelador −20 °C e IP67) + access point SLAP1 (hasta 10,000 etiquetas, 2.4 GHz propietario) + gestor en la nube **(A)** |
| Cómo lo vende | No está en el catálogo principal; solo una página y opción en el formulario. Sin precios ni clientes **(A)** |
| Software de pricing | No. Solo gestor de etiquetas **(A)** |
| Categorías al alcance | "Tiendas minoristas"; por su base de POS, **PyME y cadenas medianas** (restaurantes, conveniencia, tiendas) **(C)** |
| Para nosotros | **Proveedor local de hardware barato** y canal hacia su base de clientes POS. No compite en estrategia |
| Lección | El hardware ya se puede comprar en GT; **la barrera no es el acceso al equipo** |

#### RGIS Guatemala · T6
| Campo | Detalle |
|---|---|
| Origen | RGIS: EEUU (1958), red global de inventarios **(C)**; opera en todo Guatemala **(A)** |
| Cómo empezó | **Servicios de inventario** (conteos, cíclicos, autoescaneo, industrial, activos) **(A)** |
| ¿Vende etiquetas? | **No.** No vende etiquetas de precios ni software para retail **(sesión 4)**. Su web publica una página de servicio de instalación de ESL (mano de obra: rieles, vínculo ESL–SKU, baterías) y dice tener alianzas con "los principales fabricantes" sin nombrarlos, pero no hay marca, producto ni proyectos visibles **(A)** |
| Otros servicios relevantes | Casos: "auditoría de precisión y cumplimiento de precios", "auditoría interna de una cadena nacional de supermercados", "disponibilidad en anaquel" **(A, solo títulos)** |
| Software de pricing | No **(A)** |
| Categorías al alcance | Supermercados y cadenas minoristas; industria; gobierno y salud **(A)** |
| Para nosotros | **Posible socio de operación** (mano de obra en tienda) y fuente de dato: ya mide exactitud de precios en cadenas de GT. No compite en etiquetas ni en pricing |
| Lección | RGIS publica casos de **auditoría de precios**; por los títulos no sabemos si fueron en GT ni cuánto se cobró. Preguntarles cuánto cobran y a quién |

---

## 4. Comparativo maestro

| Empresa | Tipo | País | Empezó por | Hardware (propio / de quién) | Software de gestión | Pricing con IA | Retail media | Instala y mantiene | Tamaño de cliente | Presencia GT |
|---|---|---|---|---|---|---|---|---|---|---|
| Vusion | T2 | Francia | Hardware | Propio | Sí | Parcial (IA operativa, precios para frescos) | **Sí** | Vía socios | Grande | Indirecta (Walmart CA) |
| Hanshow | T1 | China | Hardware | Propio | Sí (ALL STAR) | No visto | Pantallas en lineal | Vía socios | Grande | No conocida |
| Pricer | T1 | Suecia | Hardware | Propio (infrarrojo) | Sí (Plaza) | No visto | Pantallas Avenue | Vía socios | Grande | No conocida |
| Huawei + XWeb | T3+T4 | China / Chile | Telecom / ? | Huawei | Nube Huawei | No | No | XWeb (supuesto) | Mediano-grande | No |
| SUNMI GT | T3+T5 | China / GT | Hardware POS | Propio SUNMI | Gestor en nube | No | No | No publicado | PyME-mediano | **Sí** |
| SONDA | T4 | Chile | Servicios TI | **Vusion** | Vusion | Vía Vusion | **Sí** | **Sí** | Grande | No confirmada |
| Grupo Hasar | T5 | Argentina | Impresoras fiscales | **Pricer** | Pricer Plaza | No | Cartelería (SIA) | No publicado | Mediano-grande | No |
| RGIS GT | T6 | EEUU / GT | Inventarios | No vende etiquetas | No | No | No | Solo mano de obra (anunciada) | Mediano-grande | **Sí** |
| Price Lab | T7c | Perú | **Software** | No vende; ¿aliado? (hipótesis) | Propio | **Sí (núcleo)** | No | Probablemente un aliado | Mediano-grande | **Probable (clientes con operación en GT)** |
| Wiser | T7a | EEUU | No publicado | No vende | Propio | No publicado (reglas) | No | No publicado | Minoristas y marcas | No publicada |
| Omnia Retail | T7b | Países Bajos | No publicado | No vende | Propio | Reglas + IA (elasticidad poco descrita) | No | Onboarding propio (software) | PyME en línea a grande | No publicada |
| Competera | T7c | EEUU / Reino Unido / Singapur (oficinas) | No publicado | No vende | Propio | **Sí (elasticidad)** | No | Propio o integrador (software) | Mediano-grande y grande | No publicada |

---

## 5. Alcance por categoría de cliente

✔ = declarado o caso con nombre · ~ = posible o inferido · — = sin evidencia

| Empresa | Supermercado | Conveniencia | Farmacia | Mascotas / veterinaria | Electrónica | Ferretería / DIY | Moda / deportes | QSR / otros |
|---|---|---|---|---|---|---|---|---|
| Vusion | ✔ | ✔ | ✔ (belleza) | — | ~ | ~ | ✔ | ✔ licorería, óptica |
| Hanshow | ✔ | ~ | ✔ | — | ✔ | ✔ | ✔ | — |
| Pricer | ✔ | ~ | ~ | — | ~ | ~ | ~ | — |
| Huawei + XWeb | ✔ | ✔ | ✔ | — | — | — | ~ multitiendas | — |
| SUNMI GT | ~ | ~ | ~ | ~ | ~ | ~ | ~ | ~ restaurantes |
| SONDA | ✔ | ✔ | ~ | — | — | — | ✔ | — |
| Grupo Hasar | ~ | ~ | ~ | — | — | — | — | — |
| RGIS GT | ✔ | ~ | ~ | — | — | — | — | ✔ industria, salud |
| Price Lab | ✔ | — | ✔ | ✔ | ✔ | ✔ | — | ✔ QSR, telecom, combustible |
| Wiser | — | — | ~ cuidado personal | — | ✔ | ✔ hogar | ✔ moda | ✔ venta en línea |
| Omnia Retail | — | — | ✔ | ✔ | ✔ | ~ hogar | ✔ | ✔ automotriz |
| Competera | ✔ | — | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ autopartes |

**Lectura (corregida 2026-12-05):** mascotas y ferretería **no** están vacías: Omnia y Competera declaran mascotas; Hanshow, Competera y Wiser declaran ferretería u hogar. El hueco posible es **local**: de las que declaran esas categorías, solo Price Lab muestra indicios de clientes en Guatemala (V1). Una categoría declarada no equivale a un caso comprobado.

---

## 6. Hipótesis: ¿empezar por hardware o por SaaS?

### Lo que dice la evidencia

| Camino | Quién lo tomó | Qué necesitó | Resultado | ¿Aplica a GT? |
|---|---|---|---|---|
| **Hardware propio (fabricante)** | Vusion, Hanshow, Pricer, SUNMI | Capital, fábrica, un cliente ancla grande (Wu Mart, Walmart) | Escalan, pero tras 10–30 años; hoy suben a software para defender margen | **No.** Fuera de nuestro alcance |
| **Hardware de terceros + servicio (mediador)** | SONDA, Hasar, XWeb | Una relación previa con el cliente (TI, fiscal, inventarios) y un fabricante que los acepte | Venden proyectos; ingreso recurrente por mantenimiento | **Sí, como socio**, no solos: no tenemos la relación previa ni el volumen para el fabricante |
| **Software primero** | Price Lab (etiquetas vía aliado: hipótesis), Omnia, Competera, Wiser (estas tres sin etiquetas publicadas) | Datos de competidores y, para optimizar, historial de ventas | Price Lab dice operar en 11 países; Omnia declara 390+ clientes | **Sí, es el modelo más parecido al nuestro.** Ojo: Price Lab ya estaría en GT en algunas categorías |
| **SaaS / servicio primero, hardware después** | SONDA en su forma de vender (diagnóstico primero), RGIS (auditoría de precios) | Saber medir el problema del cliente | El diagnóstico arma el caso de negocio que justifica las etiquetas | **Sí.** Es nuestra idea 1 y no exige inventario ni capital |

### Lectura del consultor
- **Los que venden hardware que revisamos son fabricantes grandes o intermediarios con clientes previos.** No vimos una empresa pequeña que haya crecido vendiendo solo etiquetas; la muestra es chica y no prueba que sea imposible.
- **El software exige menos capital que el hardware**, pero no es automático: necesita precios de competidores publicados en línea y datos del cliente. Para GT, con mano de obra barata, el hardware solo tiene sentido cuando el cliente ya vio el valor en **margen, ventas o exactitud**.
- **Riesgo del lado SaaS:** Price Lab ya estaría en Guatemala en electrónica (Distelsa/Max, Unicomer) y ferretería (Novex). Entrar con "pricing con IA" genérico en esas categorías es entrar contra alguien con casos y capital.
- **Recomendación para discutir en la sesión 5:** empezar **por el problema, con software o servicio sin hardware**, en una categoría que Price Lab no tenga cubierta en GT, y traer el hardware vía socio local (SUNMI GT para equipo; RGIS como posible mano de obra de instalación) cuando el dato lo justifique. El orden sería: diagnóstico/auditoría pagada → conector de precios o pricing → piloto ESL de 1–3 tiendas (igual que SONDA).

---

## 7. Patrones de éxito (para usar en la sesión 5)

1. **Se vende el resultado, no la etiqueta.** Margen, ganancia, ventas, exactitud, cumplimiento de precio y tiempo ahorrado. Las cifras son autodeclaradas y miden cosas distintas: no sumarlas ni promediarlas.
2. **Se empieza con algo acotado:** diagnóstico (SONDA), piloto con indicadores (Competera), comparación gratuita (Wiser). No tenemos confirmado que el diagnóstico se cobre.
3. **Piloto chico y medible:** 1–3 tiendas con indicadores definidos (SONDA), o una tienda/formato pequeño (Muffato GO).
4. **La relación previa vende el ESL:** fiscal/POS (Hasar), TI (SONDA), POS (SUNMI). RGIS tiene la relación (inventarios) pero hoy no vende etiquetas.
5. **Retail media cambia el repago:** las marcas pagan parte de la góndola digital (Vusion, SONDA, Pricer Avenue, Hanshow).
6. **Los frescos y lo que vence son el caso de uso de precio dinámico** más citado (SONDA, Hanshow Lumina Aqua, Pricer mermas). En farmacia, el equivalente es el vencimiento de lotes.
7. **Venta en escalera:** primero datos, después reglas, después optimización (Competera vende los datos aparte).
8. **Emparejar productos es parte del producto:** Competera lo garantiza por contrato y Wiser combina trabajo automático y manual.

---

## 8. Insumo para la sesión 5: problemas que más duelen y a quién en Guatemala

Hipótesis a validar, armadas cruzando el benchmarking con los módulos 1–4. **Ninguna está validada con clientes.**

| Segmento GT | Dolor probable | Quién lo resuelve afuera | Quién está ya en GT | Señal a validar en entrevista | Lado de entrada sugerido |
|---|---|---|---|---|---|
| **Supermercado mediano** (cadenas regionales, no Walmart) | Diferencias góndola–caja, horas de etiquetado en promociones, mermas de frescos | Vusion/SONDA, Pricer/Hasar | RGIS (auditoría), SUNMI (hardware) | % de discrepancia, cambios/semana, reclamos Diaco | **Servicio** (auditoría) → ESL por sección (frescos) |
| **Cadena de farmacias** (Galeno, Batres, Cruz Verde–Meykos) | Precio por sucursal, promociones de laboratorio, vencimientos | Price Lab (margen +28% en Bolivia), Huawei/XWeb | No vimos a nadie (búsqueda no exhaustiva) | ¿Quién fija precios? ¿Cuántos cambios? ¿Cuánto pierden por vencimiento? | **SaaS de pricing / conector por cadena**; ESL después |
| **Mascotas y agroveterinarias** | Muchos SKU importados con precio ligado al tipo de cambio y competencia en línea | Price Lab (SOS Veterinaria), Omnia, Competera | No vimos a nadie (búsqueda no exhaustiva) | Frecuencia de cambio de costos, peso del e-commerce, cuántos competidores publican precio | **SaaS** (monitoreo + reglas) |
| **Electrónica y electrodomésticos** | Guerra de precios y temporadas (Black Friday) | Price Lab (+40% ventas) | **Price Lab (probable)** | Confirmar si Distelsa/Max y Unicomer usan Price Lab en GT | Evitar de frente; como mucho ESL en tienda |
| **Ferreterías y materiales** | Precios atados al acero, cemento y tipo de cambio; catálogo grande | Hanshow (Leroy Merlin), Price Lab | **Price Lab (Novex, probable)** | Cambios por semana, cómo actualizan hoy | Por validar; posible nicho de ESL en mayoreo |
| **Conveniencia / tiendas de gasolinera** | Muchas tiendas pequeñas, poco personal, cambios centralizados | Vusion (Walmart Express), Price Lab (Repsol) | SUNMI (POS) | Número de tiendas, POS que usan | ESL barato vía SUNMI + gestión central |

**Preguntas para cerrar en la sesión 5**
1. ¿Qué segmento tiene **más dolor medible y menos competencia** (cruzar columnas "dolor" y "quién está en GT")?
2. ¿Entramos por **servicio (auditoría)**, por **SaaS (pricing/conector)**, o combinados? ¿Qué cobra cada uno y en cuánto tiempo?
3. ¿RGIS y SUNMI son socios o riesgo? ¿Qué les ofrecemos que no tengan (software, análisis)?
4. ¿Price Lab es competidor, referencia o posible aliado (representación en GT)?

---

## 9. Guía para el desarrollo propio

Es **propuesta nuestra (C)** a partir del benchmarking, no validada con clientes. Supone entrar por software, que **sigue en debate** (D7).

### Escalera de producto

| Nivel | Qué entrega | Datos del cliente | Referencia | Pasar al siguiente cuando |
|---|---|---|---|---|
| 0 · Diagnóstico | Comparación de precios de 200–500 productos clave contra competidores | Lista de productos con código | Wiser (comparación gratis), SONDA | El cliente reconoce diferencias que le cuestan |
| 1 · Monitoreo | Panel y alertas diarias | Catálogo (nombre, marca, categoría, GTIN u otro código) | Competera Data, Wiser | El cliente cambia precios usando las alertas |
| 2 · Reglas | Precio sugerido con explicación, piso, techo y margen mínimo; aprobación humana | + costos e inventario | Omnia | Hay 3+ meses de ventas limpias |
| 3 · Elasticidad | Estimación del efecto de cada cambio en las ventas | + ventas por producto, 3+ meses (24 para modelos complejos) | Competera, Price Lab | Se puede medir contra un grupo de control |
| 4 · Ejecución | Envío del precio a POS, tienda en línea o ESL | Integración | Competera (ERP/POS), socio ESL | — |

### Qué construir primero
1. **Emparejamiento de productos** con revisión humana. Medir su precisión desde el día uno.
2. **Recolección de precios** de pocos competidores de una sola categoría.
3. **Reglas explicables** con historial de quién aprobó qué.
4. **Importación simple** (CSV o Excel) antes que integraciones con ERP.
5. **Medición del resultado:** línea base antes del piloto e indicadores acordados.

### Preguntas que deciden si es viable (antes de programar)
- ¿Los competidores del segmento **publican precios en línea** en Guatemala? Si no, el scraping no alcanza y habría que recoger precios en tienda.
- ¿El cliente tiene **códigos de producto y ventas exportables**?
- ¿Cuánto pagaría al mes? Omnia cobra desde €399 a una tienda en línea europea; es una referencia, **no** un precio para Guatemala.
- ¿Es legal recoger esos datos (términos de cada sitio, protección de datos)? Si algún día se combinan datos de varios clientes, revisar también competencia.

### Dónde podríamos diferenciarnos (hipótesis a probar)
El objetivo (D7) es generar más valor que los competidores actuales, así que copiar la escalera no basta. Ninguna de estas ideas está validada, y no verificamos que Price Lab u otros no las ofrezcan ya.

| Idea | Observación que la motiva | Cómo probarla |
|---|---|---|
| Precios recogidos **en tienda** además de en línea | Falta saber cuánto se publica en línea en GT (V10) | Comparar 100 productos en línea y en góndola |
| Producto y soporte en español, adaptado a POS locales | Omnia no tiene sitio en español; los otros dos no nombran clientes en GT | Preguntar en entrevistas qué POS usan y qué soporte esperan |
| Reglas por **tipo de cambio y costo de importación** | Dolor supuesto en mascotas y ferretería | Medir cuántas veces cambió el costo en 6 meses |
| Plan accesible para cadenas medianas | El perfil ideal de Competera es de US$500 M+ | Probar disposición a pagar en entrevistas |

### Lo que no conviene copiar al inicio
Motores de red neuronal, retail media, vigilancia de precio mínimo para marcas (otro cliente y otro producto) y hardware propio.

---

## 10. Pendientes de verificación

| # | Qué verificar | Cómo |
|---|---|---|
| V1 | Si Grupo Distelsa, Max, Unicomer y Novex usan Price Lab **en Guatemala** | Preguntar a Price Lab o a contactos en esas empresas |
| V2 | Si RGIS ha hecho alguna instalación de ESL en GT y con qué marca, o si la página es solo oferta | Llamada a RGIS (ya en tareas) |
| V3 | Distribuidor real de SUNMI en GT (¿A. Melville?), precios y clientes de ESL | Llamar al número del sitio |
| V4 | Si el despliegue de Walmart Centroamérica ya llegó a tiendas de GT y quién instala | Visita a un Walmart Express / Despensa Familiar; preguntar a SONDA |
| V5 | Condiciones de socio de Pricer (vía Hasar) y de Hanshow | Contacto comercial (Q3) |
| V6 | Quién es XWeb y si tiene clientes | Buscar en LinkedIn / contactar |
| V7 | Contenido de la hoja de Google de la sesión | Pasar los datos a este archivo |
| V8 | Origen y años marcados con (C) | Revisar páginas "about" e informes anuales |
| V9 | Quién pone las etiquetas en las implementaciones de Price Lab (¿aliado?, ¿qué marca?) y cómo cobra esa parte | Preguntar a Vania Rivero en la llamada |
| V10 | Qué competidores publican precios en línea en GT, por categoría | Revisar sitios de 3–5 cadenas por segmento |
| V11 | Si Wiser, Omnia o Competera tienen clientes en Guatemala o Centroamérica | Preguntar a cada empresa |
| V12 | Si el diagnóstico de SONDA se cobra, y cuánto | Preguntar a SONDA |

---

## 11. Validación de lo entregado en conversación (2026-12-05)

| Lo que se dijo | Veredicto | Corrección |
|---|---|---|
| Las 7 empresas combinan precios de competidores con ventas históricas del cliente | **Exagerado** | De las tres revisadas, solo Competera lo documenta con claridad. Omnia usa ventas para medir resultados; Wiser solo menciona cruzarlas |
| Competera: Ucrania | **Incompleto** | El sitio muestra oficinas en EEUU, Reino Unido y Singapur; el origen ucraniano queda como (B) |
| Omnia: monitoreo, elasticidad y precio dinámico | **Parcial** | Monitoreo y reglas confirmados; la elasticidad solo se menciona, sin detalle |
| Wiser: sobre todo inteligencia de precios | **Acertado** | Además vende a marcas y vigila precio mínimo. El scraping, antes "probable", queda confirmado |
| Estas empresas apuntan a cadenas medianas y grandes | **Parcial** | Competera sí; Omnia tiene plan para negocios pequeños desde €399 al mes |

Revisión de coherencia del documento: se corrigieron la afirmación de que mascotas y ferretería solo las atendía Price Lab, dos conclusiones demasiado fuertes sobre hardware contra SaaS y el dato no confirmado de que el diagnóstico es cobrable. Las filas de las 9 empresas anteriores **no se reverificaron** en sus sitios.

---

## Fuentes

**Leídas el 2026-12-05**
- [Wiser · Inicio](https://www.wiser.com/), [About](https://www.wiser.com/about-wiser/), [Price Intelligence](https://www.wiser.com/products/price-execution/), [Marcas](https://www.wiser.com/solutions/ecommerce-brands/), [Minoristas](https://www.wiser.com/solutions/retailers/)
- [Omnia · Precios](https://www.omniaretail.com/pricing), [About](https://www.omniaretail.com/about-us), [Monitoreo](https://www.omniaretail.com/price-monitoring-software), [Precio dinámico](https://www.omniaretail.com/dynamic-pricing-software), [Minoristas](https://www.omniaretail.com/solutions/retailers)
- [Competera · Inicio](https://competera.ai/), [Plataforma](https://competera.ai/products/pricing-platform), [Precios e implementación](https://competera.ai/products/pricing-platform/pricing), [Datos de competidores](https://competera.ai/products/competitive-data), [About](https://competera.ai/company/about-us), [Casos](https://competera.ai/resources/case-studies)

**Leídas el 2026-12-02**
- [Hanshow · Company](https://www.hanshow.com/en/company)
- [Vusion · Etiquetas electrónicas](https://www.vusion.com/es/tecnologias/etiquetas-electronicas)
- [SONDA · Folleto Góndola Conectada (Vusion), PDF](https://www.sonda.com/docs/sondanewsitelibraries/landings/vusion/sonda_vusion_brochure_gondola_conectada.pdf?sfvrsn=427b0fd_2)
- [Pricer · Electronic Shelf Labels](https://www.pricer.com/products/electronic-shelf-labels)
- [Grupo Hasar Perú · Etiquetas electrónicas Pricer](https://peru.grupohasar.com/product/etiquetas-electronicas-pricer/)
- [Tabulado · Huawei y XWeb presentan etiquetas electrónicas](https://www.tabulado.net/huawei-y-xweb-presentan-solucion-de-etiquetas-electronicas-inteligentes-para-el-sector-retail/)
- [Price Lab · Inicio](https://pricelabsolutions.com/) y [Blog](https://pricelabsolutions.com/blog/)
- [RGIS Guatemala · Servicios de inventario](https://www.rgis.gt/servicios-de-inventario/) y [Instalación de etiquetas electrónicas](https://www.rgis.gt/auditoria/instalacion-de-etiquetas-electronicas/)
- [SUNMI Guatemala · Productos](https://sunmi.gt/productos/) y [Etiqueta electrónica ESL](https://sunmi.gt/producto/etiqueta-electronica-esl/)

**Búsquedas de apoyo**
- [Andina: startup peruana diseña etiqueta digital de precios](https://andina.pe/agencia/noticia.aspx?id=906240)
- [Forbes Perú: Price Lab](https://forbes.pe/negocios/2024-02-13/esta-startup-peruana-busca-optimizar-el-pricing-de-los-comercios-minoristas-a-traves-de-ia) · [LatamList: pre-semilla US$360 mil](https://latamlist.com/price-lab-secures-360k-in-pre-seed-round/)
- [Mercado: Grupo Hasar en NRF (socios, incluido Pricer)](https://mercado.com.ar/protagonistas/grupo-hasar-participa-por-sexto-ano-consecutivo-en-el-nrf-de-nueva-york) · [Infonegocios: Hasar e impresoras fiscales](https://infonegocios.info/infotecnologia/hacele-pito-catalan-al-verdulero)
- [Toledo do Brasil: distribución de Pricer en Brasil (PDF)](https://www.toledobrasil.com/wp-content/uploads/2024/08/Etiquetas-eletronicas-prix-para-automacao-da-toledo-do-brasil-1.pdf)
- [Mediabanco: etiquetas inteligentes Huawei/XWeb](https://www.mediabanco.com/etiquetas-inteligentes-la-ia-revoluciona-los-supermercados/)
- [Prensa Libre: Grupo Distelsa](https://www.prensalibre.com/tema/grupo-distelsa/)

**No leída:** [hoja de Google de la sesión](https://docs.google.com/spreadsheets/d/1Gs7Z54TNWW6CncVUnQXjNxwukNAbTKG8x0ZxqBWrDJs/edit?gid=0#gid=0) (privada).
