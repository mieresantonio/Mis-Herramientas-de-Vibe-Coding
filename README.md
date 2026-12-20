# Lo que hoy uso en diciembre de 2026 y lo que probablemente usaré

Herramientas de Vibe Coding

Proyecto del curso Full Stack Developer con IA (4Geeks). Análisis hecho en diciembre de 2026.

Las puntuaciones de partida de la plantilla del curso son de principios de 2025, así que las revisé contra mi experiencia real y agregué las herramientas que ya uso. Este README separa tres cosas que no quiero mezclar: lo que uso hoy, lo que usaré en el futuro y lo que decidí no sumar como suscripción fija.

## 1. Mis necesidades y contexto

Soy desarrollador Full Stack con IA y trabajo con **React + Flask**. No busco la herramienta más vistosa en una demostración, sino un conjunto pequeño que pueda mantener en proyectos reales, con el código bajo mi control.

Mis proyectos actuales son:

- **GrowData**: plataforma de gestión de cultivos en producción en Render, con tienda de horticultura en preparación, todavía no abierta a clientes. Trabajo en ella como cofundador.
- **Block Ethos**: mi proyecto final de 4Geeks, con React y Flask, hoy como demo en PythonAnywhere, porque permite uso y albergue en despliegue por un mes sin guardar ni comprobar tarjetas de pago.

Mis condiciones reales para elegir son estas:

- El código de todo proyecto serio vive en mi **GitHub**, que es el centro: repositorios, ramas, pull requests, historial y evidencia de trabajo. Ningún generador es la casa permanente de un proyecto si el código no queda en mi GitHub.
- Necesito herramientas que trabajen sobre repositorios reales y código mantenible, no solo pantallas rápidas que después haya que rehacer.
- **Prefiero no mantener varias suscripciones que dupliquen capacidad innecesariamente.** Si una herramienta duplica capacidad innecesariamente, no la sumo; solo entraría si sustituye a otra, y eso se reevaluaría con evidencia.
- Necesito separar el despliegue por capas: frontend, backend Flask y base de datos no viven necesariamente en el mismo sitio.
- Prefiero pocas herramientas en profundidad, con evidencia de uso, antes que muchas suscripciones abiertas sin dominar ninguna.

## 2. Herramientas que uso actualmente y usaré

Escala de 1 a 5, donde 5 es lo más favorable para mis necesidades. «Calificación» mide el encaje con mi realidad, no la calidad abstracta de cada herramienta.

| Herramienta | Hoy | Futuro | Calificación | Para qué |
|---|---|---|---|---|
| Claude Code | Principal | Principal | 5 | Uso principal y código de calidad en GitHub |
| Dirsi / Muse — Agente Personal Revisado | Diario | Diario | 5 | Planificar, revisar, memoria, integrar y más |
| Claude Duet | Diario | Moderadamente | 4 | Investigación de alto nivel e integración de esa investigación al trabajo de Claude Code, y documentos |
| GitHub | Centro de todo | Centro de todo | 5 | Repos, PR, evidencia |
| OpenCode + FreeLLMAPI | Respaldo | Respaldo | 4 | Uso de API para cosas específicas |
| Copilot + Codespaces | Comprobaciones y verificaciones | Comprobaciones y verificaciones | 4 | Apoyo auxiliar en Codespaces; comprobaciones y verificaciones |
| Vercel | Frontend | Frontend y previews | 4 | Previews, UI development e implementación |
| Render | Producción GrowData | Producción | 5 | Frontend, Backend, datos, deploy y más |
| PythonAnywhere | Demos | Demos | 3 | Demos por un mes sin guardar ni comprobar tarjetas de pago |
| Vercel v0 | Puntual | Posible Diseño de Alta Calidad (Con API modelo frontera de Anthropic u OpenAI) | 3 → 5 | Diseño Vibe Coding de la más alta calidad y rapidez (Con API modelo frontera de Anthropic u OpenAI) |

Esta tabla puede estar sujeta a actualizaciones en el futuro.

**Dirsi / Muse — Agente Personal Revisado:** Dirsi es el nombre de mi agente personal en Muse. «Revisado» tiene un doble sentido: por un lado, la revisión forma parte de su método de trabajo —planifica, conserva la memoria de los proyectos, integra los resultados y los contrasta con agentes especializados antes de cerrar cada tarea—; por otro, su propio sistema como agente ha sido revisado en profundidad por mí: su memoria, sus reglas de trabajo y la forma en que integra el contexto de mis proyectos. No significa perfección, sino un sistema examinado, corregido y mantenido bajo revisión.

Claude Code es mi uso principal para el código de calidad en GitHub: un agente de código acondicionado al repositorio/proyecto, principal sobre mis repositorios en la ejecución, que guarda el contexto del trabajo y lanza agentes puntuales, pero no es mi agente personal. Claude Duet es mi agente principal de investigación de alto nivel y de integración de esa investigación al trabajo de Claude Code. Por encima de ambos, Dirsi / Muse — Agente Personal Revisado conserva la memoria, planifica, integra y revisa el conjunto.

**PythonAnywhere queda en 3:** Block Ethos está en PythonAnywhere porque permite uso y albergue en despliegue por un mes sin guardar ni comprobar tarjetas de pago; sirve para demos y pruebas gratuitas, pero sus limitaciones y el reset mensual le impiden una calificación más alta como pieza sólida de futuro, a pesar de ser gratis. No es mi plataforma de producción para usuarios reales; ese lugar sigue siendo Render.

**GitHub es el centro y no sumo plataformas por si acaso.** Hugging Face no entra en la tabla principal: solo sería una circunstancia futura si aparece una necesidad concreta de modelos, datasets o demos de IA que GitHub no cubra bien, sin prometer hoy ese uso. Otras plataformas de repositorios solo entrarían por obligación de un cliente o de un equipo que ya trabaje allí, no por preferencia ni por acumular cuentas.

No sumo Cursor, Windsurf, Lovable ni Replit como suscripciones fijas.

**Condición de Vercel v0 (3 → 5):** Claude Code con Dirsi/Muse ya pueden trabajar el diseño directamente sobre mis repositorios, así que v0 no es una necesidad actual. Está por verse más adelante si Vercel v0, con integración por API de un modelo frontera de Anthropic u OpenAI, cumplirá la expectativa de hacerlo lo más rápido con la mejor calidad. Hoy queda en 3 con papel puntual por las limitaciones de calidad de los modelos, y aclaro que nunca lo he usado todavía, teniendo Claude Code: «Puntual» es el papel que le asigno hoy, no un uso ya hecho. El 5 futuro es un posible diseño de alta calidad, no incondicional: supone una integración real por API de un modelo frontera de Anthropic u OpenAI y una prueba propia que demuestre esa alta calidad y rapidez en uso real. Hasta tener ese acceso y esa prueba, v0 no se promete como uso fijo ni sustituye a Claude Code sobre GitHub.

Nota sobre Vercel v0 y GPT-6.3 Astra: según la documentación revisada en diciembre de 2026, usar GPT-6.3 Astra como cerebro de v0 vía AI Gateway depende de plan/workspace Enterprise y tiene coste alto, así que esa vía no entra en mi kit hoy ni es la que supone el 5 futuro de la tabla, que es la integración por API de un modelo frontera de Anthropic u OpenAI con prueba propia.

### Lo que no sumo como suscripción fija

Cursor, Windsurf, Lovable y Replit quedan fuera de mi kit fijo hoy porque duplican capacidad innecesariamente: ya tengo Claude Code para código en repositorio, Dirsi/Muse para planificar, revisar, memoria e integrar, OpenCode + FreeLLMAPI como respaldo por API y Copilot + Codespaces como apoyo en GitHub. Solo entrarían si sustituyen a otra herramienta con evidencia, no sumadas encima ni por la tabla de principios de 2025.

ChatGPT, Gemini y Grok en sus versiones gratuitas quedan como consulta suelta, con calificación 2: preguntas e investigación ligera. Ninguno sustituye a Claude Code, Claude Duet o Dirsi/Muse, ni lo uso como base de producción o de memoria larga.

Todo lo demás que no uso realmente y no es prometedor para mi flujo queda como algo secundario, solo para pruebas como máximo: no entra en mi conjunto elegido, no recibe suscripción fija y no se promete como uso futuro. Solo saldría de esa categoría si una prueba propia demuestra una ventaja que mi conjunto actual no cubre, y entonces se reevaluaría sustituyendo a otra herramienta, no sumándola.

## 3. Herramientas preseleccionadas y tabla puntuada del curso

Para cumplir el análisis del curso preseleccioné las cinco herramientas de la plantilla original —Vercel v0, Replit, Lovable, Windsurf y Cursor— y completé las filas vacías «Tu Herramienta A/B/C» con mis tres herramientas reales de trabajo sobre repositorio: **Claude Code (A)**, **OpenCode + FreeLLMAPI (B)** y **Copilot + Codespaces (C)**.

Claude Duet es mi agente principal de investigación de alto nivel y de integración de esa investigación al trabajo de Claude Code; Dirsi / Muse — Agente Personal Revisado es mi agente personal revisado, con la memoria, la planificación y la revisión del conjunto. Ninguno de los dos es un generador de pantallas ni un editor sobre el repositorio, por eso están en la tabla de uso actual de la sección 2 y no mezclados como si fueran lo mismo que un generador.

Mantengo solo esta tabla del curso, con sus 8 filas (las 5 de la plantilla más mis herramientas A/B/C), que es la que respeta la consigna; la tabla de la sección 2 ya recoge mi uso real hoy y en el futuro, con la única excepción declarada de Vercel v0: papel puntual asignado hoy, todavía sin usar.

Escala de 1 a 5, donde 5 es lo más favorable para mí: eficiente, independiente, con control y mantenible. Entiendo por eficiente lo que resuelve bien sin pérdida innecesaria de tiempo, dinero ni retrabajo buscando la solución. La columna «Mi calificación» de esta tabla es la de hoy; en Vercel v0, el paso de 3 a 5 es el futuro condicionado que explica la sección 2. En «Costo», 5 significa más económico; en «Dependencia de Plataforma», 5 significa menor dependencia y, por tanto, mayor independencia.

| Herramienta | UI/UX | Costo | Velocidad | Dependencia de Plataforma | Control | Mantenibilidad | Calidad del Código | Reutilización | Mi calificación | Notas/Justificación |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Vercel v0 | 5 | 3 | 5 | 2 | 2 | 1 | 5 | 1 | **3 → 5** | Puntual hoy; 5 futuro condicionado a API frontera y prueba propia. |
| Replit | 4 | 1 | 4 | 1 | 1 | 3 | 5 | 1 | **2** | Solo ejercicios puntuales; caro y dependiente para mi flujo. |
| Lovable | 5 | 3 | 4 | ? | 3 | 3 | 4 | 1 | **2** | Una sola prueba; prototipo rápido, no base mantenible. |
| Windsurf | 3 | 5 | 3 | 5 | 5 | 5 | 5 | 5 | **3** | Capaz, pero duplica capacidad innecesariamente. |
| Cursor | 2 | 4 | 3 | 5 | 4 | 5 | 4 | 5 | **3** | Gran editor; solo si sustituye a otra suscripción. |
| **Claude Code (mi herramienta A)** | 3 | 3 | 4 | 4 | 5 | 5 | 5 | 5 | **5** | Uso principal de código de calidad en GitHub. |
| **OpenCode + FreeLLMAPI (mi herramienta B)** | 3 | 5 | 3 | 5 | 5 | 4 | 3 | 5 | **4** | Respaldo económico verificado en PC, laptop y celular. |
| **Copilot + Codespaces (mi herramienta C)** | 4 | 3 | 4 | 3 | 4 | 5 | 4 | 5 | **4** | Apoyo auxiliar para comprobaciones y verificaciones. |

### Notas / Justificación

- **Vercel v0:** Hoy, 3 y papel puntual: para diseño en React desde prompt o captura, exportando el código a GitHub; mi backend Flask queda fuera. Nunca lo he usado todavía, así que está evaluado documentalmente, no por uso real; las subpuntuaciones de esta fila vienen de la plantilla del curso y de la revisión documental, no de una medición propia. El 5 futuro es un posible diseño de alta calidad y supone integración real por API de un modelo frontera de Anthropic u OpenAI y una prueba propia que demuestre la alta calidad y rapidez; hasta entonces no es uso fijo prometido. No confundir con Vercel hosting.
- **Replit:** Todo en el navegador, pero caro y con mucha dependencia para mi flujo serio de GitHub + Flask. Solo ejercicios puntuales.
- **Lovable:** Fue una sola prueba y el resto evaluación documental. Prototipo vistoso en minutos; no lo usaría como base mantenible de GrowData o Block Ethos. La dependencia no venía puntuada en la plantilla original y queda marcada con «?».
- **Windsurf:** Muy capaz y favorito del material de 2025, pero duplica capacidad innecesariamente; otra suscripción no se justifica hoy.
- **Cursor:** Gran editor con IA sobre el repositorio; su UI/UX baja porque no genera pantallas, trabaja sobre mi código. Solo si sustituye a otra suscripción, no sumado.
- **Claude Code (mi herramienta A):** Agente de código acondicionado al repositorio/proyecto y mi uso principal para construir código de calidad en GitHub sobre repositorios reales React + Flask; guarda el contexto del proyecto y lanza agentes puntuales, pero no es mi agente personal. Evidencia de uso real: uso principal de código en GrowData, en producción en Render, y en Block Ethos, demo en PythonAnywhere porque permite uso y albergue en despliegue por un mes sin guardar ni comprobar tarjetas de pago.
- **OpenCode + FreeLLMAPI (mi herramienta B):** Respaldo abierto y económico, con cambio de modelos; verificado funcionando en mis dispositivos PC, laptop y celular. La calidad depende del modelo elegido: plan B, no principal.
- **Copilot + Codespaces (mi herramienta C):** Entorno nativo de GitHub, listo para trabajar, con Copilot como apoyo auxiliar para comprobaciones y verificaciones dentro de Codespaces, sin pagar ningún otro editor encima. No es la IA principal con la que trabajo en el Codespace: cuando hace falta revisar el entorno, Dirsi/Muse puede integrarse al trabajo revisando el Codespace que comparto en el navegador, mientras el código y las decisiones quedan en GitHub.

### Cómo leer esta tabla

- La plantilla mezcla generadores de interfaz (v0, Lovable, Replit) con agentes y editores sobre el repositorio (Cursor, Windsurf, Claude Code). Comparo por encaje con mis necesidades, no solo por el número: por eso Cursor puede tener UI/UX 2 sin ser una mala herramienta.
- Vercel v0 con Calidad del Código 5 pero Mantenibilidad 1 y Reutilización 1 muestra la tensión de la plantilla: genera pantallas buenas que luego hay que trabajar para mantenerlas como proyecto real. Su calificación de hoy es 3, con papel puntual; el 5 futuro, como posible diseño de alta calidad, solo llegaría con la integración real por API de un modelo frontera de Anthropic u OpenAI y mi prueba propia, como dice la sección 2.
- **Evidencia:** Claude Code, OpenCode + FreeLLMAPI y Copilot + Codespaces tienen uso real mío. Cursor, Windsurf, Lovable, Replit y Vercel v0 están evaluados por revisión documental y por la plantilla del curso, no por uso real; Vercel v0 en concreto nunca lo he usado todavía, teniendo Claude Code, y su futuro como posible diseño de alta calidad queda condicionado a esa integración por API y a probarlo yo mismo. Las herramientas con uso real y las evaluadas documentalmente están identificadas como tales.
- Los precios y límites de principios de 2025 no los copio como si fueran actuales: cualquier cifra concreta se reverifica el día de desplegar o pagar.

## 4. Mi conjunto elegido

- **Código en repositorio real:** Claude Code como uso principal de código, agente acondicionado al repositorio/proyecto.
- **Memoria, integración y revisión:** Dirsi / Muse — Agente Personal Revisado, a diario, para planificar el trabajo, conservar la memoria de los proyectos e integrar y revisar los resultados con agentes especializados.
- **Investigación de alto nivel integrada:** Claude Duet no sirve solo para investigar y producir documentos; sirve para integrar esa investigación justo al trabajo de Claude Code, de forma que lo investigado se convierte en decisiones, criterios y contexto aplicables en el repositorio, con revisión antes de usar cada entrega. Diario en mi etapa actual y moderadamente después.
- **Verdad del código:** GitHub como centro de todo.
- **Respaldo económico:** OpenCode + FreeLLMAPI.
- **Editor y entorno de apoyo:** Copilot como apoyo auxiliar en Codespaces, si ya está incluido; no es la IA principal del Codespace, y Dirsi/Muse puede integrarse revisando el Codespace compartido en el navegador.
- **Producción:** Render para backend y datos; GrowData se queda ahí.
- **Frontend nuevo:** Vercel con previews por rama o pull request; mi portafolio estático actual sigue en GitHub Pages, como detalla la sección 5.
- **Demo Flask:** PythonAnywhere, con calificación 3, mientras Block Ethos sea demo, porque permite uso y albergue en despliegue por un mes sin guardar ni comprobar tarjetas de pago; sus limitaciones y el reset mensual lo dejan en demos a pesar de ser gratis.
- **Diseño Vibe Coding:** Vercel v0 hoy puntual y con calificación 3, sin haberlo usado todavía; en el futuro, posible diseño de alta calidad con calificación 5 solo si se cumple su condición —integración real por API de un modelo frontera de Anthropic u OpenAI y prueba propia que lo demuestre—, exportando siempre el código a mi GitHub, con mi backend Flask fuera de v0 y sin prometerlo como uso fijo hasta cumplir esa condición.
- **No sumo ahora:** Cursor y Windsurf a la vez, ni Lovable o Replit como suscripciones fijas, porque duplican capacidad innecesariamente. Todo lo demás que no uso realmente y no es prometedor queda secundario, solo para pruebas como máximo.

## 5. Despliegue: dónde vive cada cosa, hoy y en el futuro

En la lección aparece «Vercel» y ahí hay dos cosas distintas que conviene no confundir:

- **Vercel v0** es el generador de interfaces con IA de la tabla puntuada: hoy puntual (3, nunca usado todavía) y en el futuro posible diseño de alta calidad (5) solo con API de modelo frontera de Anthropic u OpenAI y prueba propia.
- **Vercel (hosting)** es la plataforma para desplegar el frontend ya construido, con vistas previas por rama o pull request.

Mi despliegue realista para React + Flask no es «todo en Vercel»: Vercel es excelente para el frontend y no es el sitio natural de un backend Flask con base de datos persistente. Mi realidad de hoy ya lo demuestra:

| Pieza | Hoy | Futuro recomendado | Por qué |
|---|---|---|---|
| GrowData en producción | Render, con servicio y base de datos, en vivo | Quedarse en Render hasta tener una razón medida para migrar | Ya funciona en producción; migrar por moda arriesga el servicio. |
| Frontend React nuevo | GitHub Pages para mi portafolio estático | Vercel hosting para proyectos con vista previa por pull request; GitHub Pages para estático simple | La vista previa da una URL de prueba de cada cambio antes de mergear; Pages basta y cuesta cero para portafolio. |
| Backend Flask de Block Ethos | PythonAnywhere, demo de Block Ethos | PythonAnywhere mientras sea demo; Render si pasa a producción | Block Ethos está en PythonAnywhere porque permite uso y albergue en despliegue por un mes sin guardar ni comprobar tarjetas de pago; es suficiente y gratuito para una demo, pero sus limitaciones y el reset mensual lo dejan en 3 y solo para demos; en producción se necesita el nivel de Render. |
| Base de datos | La de Render en GrowData | La del mismo proveedor del backend | Separar aplicación y datos entre proveedores añade latencia, claves y puntos de fallo sin beneficio demostrado hoy. |
| Diseño de pantalla con v0 | Todavía no lo he usado; hoy su papel es puntual, con calificación 3; Claude Code con Dirsi/Muse ya pueden trabajar el diseño directamente sobre el repositorio | Posible diseño de alta calidad (5) solo con integración real por API de un modelo frontera de Anthropic u OpenAI y prueba propia, exportando el código a GitHub y desplegando el resultado en Vercel | v0 genera el diseño; el código vive en mi repositorio y se despliega donde yo decido. Sin esa condición cumplida, no es uso fijo ni casa permanente del proyecto. |
| Todo en el navegador | — | Replit solo para ejercicios puntuales | Cómodo para practicar; dependencia y costo altos para ser la base de un proyecto serio. |

Mi regla de despliegue, en una frase:

> Frontend en Vercel o GitHub Pages, backend Flask y datos en Render para producción, PythonAnywhere solo para demos, y el código siempre en mi GitHub. Vercel v0 sirve hoy como opción puntual de diseño —todavía sin usar— y solo sería un posible diseño de alta calidad en el futuro con API de modelo frontera de Anthropic u OpenAI y prueba propia; no es la casa permanente del proyecto.

## 6. Conclusión

Mi elección no es la lista más larga, sino el conjunto que ya demostró funcionar en mis proyectos: Claude Code para construir sobre repositorios reales, Dirsi / Muse — Agente Personal Revisado para planificar, revisar, memoria, integrar y más, Claude Duet para la investigación de alto nivel y su integración al trabajo de Claude Code, a diario en mi etapa actual y moderadamente después, GitHub como centro, OpenCode + FreeLLMAPI como respaldo económico y Copilot + Codespaces como apoyo auxiliar, no como IA principal del Codespace. En despliegue, Render sostiene la producción de GrowData, Vercel será la casa del frontend nuevo con previews y PythonAnywhere queda solo para demos, con calificación 3 por sus limitaciones y el reset mensual a pesar de ser gratis. Hugging Face no forma parte de la tabla principal: solo entraría en el futuro si aparece una necesidad concreta de modelos, datasets o demos de IA, y otras plataformas solo por obligación de cliente o equipo.

Vercel v0 queda hoy como diseño puntual con calificación 3, sin haberlo usado todavía. Su futuro como posible diseño Vibe Coding de la más alta calidad y rapidez, con calificación 5, está por verse y supone la integración real por API de un modelo frontera de Anthropic u OpenAI y una prueba propia que lo demuestre; hasta cumplir esa condición no lo prometo como uso fijo ni sustituye a Claude Code sobre GitHub.

Cursor, Windsurf, Lovable y Replit no entran como suscripciones fijas hoy porque duplican capacidad innecesariamente, y todo lo demás que no uso realmente y no es prometedor queda secundario, solo para pruebas como máximo. Si mis proyectos cambian, reevaluaré una sustitución con evidencia de uso, no por una tabla de principios de 2025.

**Consideración final sobre repositorios que no sean de GitHub:** GitHub es el centro de mi trabajo, pero dependiendo del caso o de los clientes puede ser necesario trabajar en repositorios de otra plataforma —por ejemplo, si un cliente o equipo ya trabaja allí, o si un proyecto concreto exige modelos, datasets o demos de IA—. Serían casos puntuales o excepcionales, decididos por la necesidad del proyecto y no por preferencia: se trabaja donde el caso lo exija, sin convertir esa plataforma en mi casa principal ni prometer hoy un uso que todavía no existe.

---

> **Confirmación de trabajo propio:** Confirmo que este análisis es trabajo propio, realizado por mí, Antonio Mieres, en diciembre de 2026, a partir de mi experiencia real con las herramientas que uso y de la revisión documental identificada como tal en la sección 3.

*Análisis de Antonio Mieres, diciembre de 2026. Las herramientas con uso real y las evaluadas por revisión documental están identificadas como tales en la sección 3.*
