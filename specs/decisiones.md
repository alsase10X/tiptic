# Decisiones — Art Expo PWA + Tarjeta
### Documento de decisiones cerradas · v1 — junio 2026

> **Naturaleza de este documento.** El proyecto es abierto y mutable. Lo que aquí figura como "cerrado" significa: decidido a fecha de hoy, con su porqué registrado, y revisable si aparece evidencia o razonamiento mejor. Nada de esto es verdad absoluta — es el estado del pensamiento. Cualquier herramienta o persona (incluida una IA) que trabaje sobre este proyecto debe tratar estas decisiones como contrato vigente, no como dogma, y los "pendientes" como huecos reales, no como detalles menores.

---

## 1. Arquitectura técnica

**1.1 — Un solo HTML estático y autocontenido por exposición.**
No tres páginas para antes/durante/después, ni generación dinámica en servidor. La página lee sus fechas y decide su estado en cliente (próximamente / en exposición / cerrada).
*Porqué:* los tres momentos son un solo objeto — seccionar es romper el concepto. Y la permanencia es la promesa central del producto: el archivo estático es el artefacto más duradero y barato de la web. Un sistema de generación dinámica acopla la promesa del "después" a que la infraestructura siga viva; el archivo estático cumple la promesa por diseño.

**1.2 — Superficie dinámica mínima.**
Lo único que no puede ser estático: nota al autor, botón interesado, confirmación RSVP. Se resuelve con un endpoint de formulario (servicio externo o función serverless mínima) que recibe y reenvía. Sitio estático + un punto de entrada dinámico. Nada más.

**1.3 — Sin CMS.**
Un CMS resuelve problemas que no existen aún (multiusuario, permisos, edición remota). El sistema completo son dos piezas locales:
- `editor.html` — formulario local con todos los campos posibles (rellenos o vacíos) que lee/escribe el JSON de cada expo
- `build` — script que fusiona plantilla + datos y produce el HTML final

El editor es el embrión del futuro panel self-service. No se está aplazando el panel: se está siendo su primer usuario, que es la mejor forma de descubrir qué necesita antes de construirlo para otros.

**1.4 — Estructura de carpetas.**

```
pwa-1/
├── expos/
│   └── andoni-euba/
│       ├── contenido.json      ← todos los campos de contenido
│       ├── adn.json            ← tipografías, acento, modo, arquetipo
│       └── images/
├── plantilla/                  ← shell base (del build de Andoni Euba)
├── herramientas/
│   ├── editor.html
│   └── build
├── specs/                      ← decisiones y contratos (este archivo vive aquí)
└── dist/                       ← lo publicable
```

---

## 2. Los tres regímenes de diseño

Criterio rector: **la estructura varía solo donde la expresión es la función de la pantalla.**

| Régimen | Pantallas | Modelo |
|---|---|---|
| **Sistema** | Obras, Detalle de obra, Artistas, Sobre la expo | Composición fija + tokens + reglas de presencia/ausencia. Son pantallas instrumento: su virtud es desaparecer ante la obra. La consistencia es calidad, no limitación |
| **Repertorio** | Portada (y su declinación: la tarjeta) | Arquetipos compositivos diseñados a mano, uno a uno. La portada es el cartel — su función es expresar, y ahí la variación estructural tiene valor real |
| **A medida** | Scrollytelling | Módulo con producción propia, fuera del sistema. Su contenido es coreografía (beats, zooms, textos entre obras), no datos en casilleros. Posicionamiento: módulo premium |

*Referencia del régimen sistema:* Smartify y Google Arts & Culture mantienen miles de expos con un solo ADN compositivo. La diferencia percibida entre expos se consigue con capas paramétricas (tipografía, color, variantes de componentes), no con libertad estructural.

---

## 3. ADN = tokens + gramática

El ADN no es solo la piel (colores, tipografías) — incluye la gramática de composición. Dos partes:

**Invariantes de casa (no se tocan):** paleta crema/tinta como base neutra, contención, jerarquía, el principio "la obra es el color" — la obra aporta todo el color del interfaz.

**Variables por expo (decisión humana, una vez por muestra):** par tipográfico derivado del contenido de la obra ("la voz tipográfica sigue al contenido"), color de acento muestreado de la obra, modo claro/oscuro (parámetro por expo, no toggle de visitante), densidad/registro, arquetipo de portada.

**Gramática (diseñada una vez, ejecutada por el build):**
- Cada elemento posible tiene una forma definida (componente)
- Cada pantalla tiene una pila con jerarquía: lo ausente no se renderiza y el espaciado absorbe el hueco — el diseño se hace contando con la ausencia
- Las pocas ausencias estructurales se resuelven con reglas condicionales enumeradas (ej.: 1 artista → su nombre puede ser el título; 3 → lista bajo el título; 0 → el espacio lidera)

**El script no diseña — ejecuta decisiones de diseño tomadas una vez por un humano.** La IA puede ayudar en tiempo de diseño (probar extremos, proponer ante combinaciones raras, siempre con aprobación humana) pero nunca compone en tiempo de generación sin revisión: un ADN interpretado distinto cada vez no es un ADN. La consistencia es el producto.

Lo que se industrializa es la aplicación del criterio, no el criterio. La elección tipográfica y de acento por expo sigue siendo manual — ahí vive la ventaja editorial.

---

## 4. Arquetipos de portada

- Un arquetipo es una composición de portada diseñada a mano, completa, dentro de la cual operan los tokens y las reglas de presencia como en cualquier pantalla
- El repertorio crece despacio: cada arquetipo nace de una expo real que lo pide. No se diseñan en abstracto
- **Cada arquetipo define tres salidas:** portada digital (viva: estados temporales, scroll, posible carrusel), tarjeta anverso (el fotograma — la composición congelada a lo irreductible) y tarjeta reverso (ficha mínima + QR, en el mismo registro)
- **Arquetipo nº 1 = la portada de Andoni Euba**, pendiente de formalizar como spec

---

## 5. La tarjeta física

**5.1 — Qué es (y qué no).** La tarjeta NO se define como conector físico-digital: como conector es reemplazable (un QR en la pared hace ese trabajo gratis). Su valor insustituible es el inverso: da cuerpo a lo digital. Es la expo hecha objeto — prueba de que ocurrió, acto de selección al entregarla, primer objeto profesional del artista emergente, disparador de memoria. Sin tarjeta, el producto cae de categoría: pasa de "objeto con profundidad digital" a "generador de microsites" y el precio se discute a la baja.

**5.2 — Es la declinación impresa de la identidad.** Portada y cara artística de la tarjeta no se coordinan: son dos instancias del mismo diseño (tradición de la gráfica de exposiciones: una identidad, declinada en soportes). Consecuencias:
- *Bucle de reconocimiento:* escanear la tarjeta abre el mismo objeto que se tiene en la mano. Años después, tarjeta y archivo se anclan mutuamente porque comparten cara
- *Economía:* el diseño de la tarjeta sale gratis del diseño de la portada. Queda la logística de imprenta como único coste operativo
- El reverso también lleva el ADN — QR compuesto como un colofón, ficha en el registro tipográfico de la muestra. El reverso descuidado delataría más que nada

**5.3 — Segmentación (no universal).** Incluida en paquete base para artistas y galerías privadas; opcional para espacio cultural público. "Fundacional" significa que el posicionamiento se construye sobre ella, no que esté en todos los paquetes.

**5.4 — Test observacional en pilotos.** La tesis de la tarjeta es verificable mirando: ¿las tarjetas acaban en estanterías y carteras, o en el fondo de bolsos sin escanear? Observar gana a deducir.

**5.5 — Implicación técnica desde el día uno:** la imagen elegida por expo debe tener resolución suficiente para imprenta; tener en cuenta conversión de color pantalla→papel.

---

## 6. Posicionamiento y comunicación

- El modelo validado por la evidencia disponible es secuencial: **lo funcional actúa como filtro de entrada; lo emocional decide entre lo que pasó el filtro.** ("El funcional da el permiso racional, el emocional cierra la venta" — formulación propia, más fiel a la investigación que el mito "todo es emocional")
- Emocional ≠ irracional: el miedo del galerista a parecer poco profesional es información real sobre riesgo real
- La comunicación pesa más que el producto en la *primera* venta; el producto domina la segunda y el boca a boca. El circuito español es pequeño y conectado: **la promesa emocional se calibra a lo que el producto ya cumple, no a lo que cumplirá**
- La disciplina de copy vigente (pieza, presencia, contexto, continuidad...) es la aplicación correcta de este principio

---

## 7. Flujo de trabajo

- División: **criterio y decisiones en chat (Claude) → specs como archivos en `specs/` → ejecución por agente de código (Codex / Claude Code) contra los specs → revisión de vuelta en chat**
- Las decisiones viven en el repo, no en la memoria ni en prompts sueltos. Los specs se suben también al proyecto de Claude para que ambos lados trabajen contra el mismo contrato
- Multi-LLM: misma spec puede darse a dos agentes y quedarse con la mejor ejecución

---

## 8. Plan de trabajo

**Fase 0 — Specs (sin código):**
1. ~~Este documento~~ ✓
2. Inventario de elementos por pantalla interior: elementos posibles, jerarquía en la pila, reglas condicionales de presencia/ausencia (se deriva de los cinco documentos de sección)
3. Esquema de `contenido.json` + `adn.json` (derivado del inventario — el esquema de datos y la gramática son las dos caras del mismo contrato)
4. Spec del arquetipo nº 1 (Andoni Euba) con sus tres salidas

**Fase 1 — Código (agente contra specs):**
5. Parametrizar el build de Andoni Euba: decisiones visuales → variables CSS, contenido → JSON. Plantilla cero
6. Script de build
7. **Test de estrés:** quitar y poner elementos (1/3/0 artistas, sin horario, sin redes...) y documentar cada rotura como regla que faltaba en el inventario. Es el mecanismo de validación de toda la gramática
8. `editor.html`, en último lugar — su formulario se deriva del esquema ya validado con una expo real

---

## 9. Pendientes relevantes (huecos reales, no detalles)

- **Canal de entrega** de nota al autor y botón interesado. Propuesta sobre la mesa: email inmediato para interés (señal de venta, urge), acumulado periódico para notas (feedback, no urge). Sin dashboard en fase inicial
- **Propiedad/portabilidad** de fichas de obra y artista entre expos y entre propietarios. Aplazado conscientemente: no pesa como vector de venta ahora y el coste de cambio en código es bajo. Revisar antes de la primera galería en suscripción
- **Audiocontexto generado (TTS):** condicionado a probar calidad real de voz sintética en castellano antes de prometerlo. Riesgo de registro en un producto cuya tesis es la calidad editorial
- **Alcance del offline:** acotar la promesa a "las secciones visitadas funcionan offline" hasta resolver caché de audio/media en service worker
- **Activación del modo web-portfolio** post-cierre (manual vs automático) — ligado a la decisión de propiedad
