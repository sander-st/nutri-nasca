# Plan de Preanálisis de Mercado y Diseño Web: Proyecto Alimentación Saludable Nasca

Este documento detalla el plan estratégico para validar la demanda de un servicio de suscripción de desayunos y almuerzos saludables en Nasca, utilizando un enfoque de **psicología de ventas** y herramientas técnicas ágiles (**Astro** y **Antigravity CLI**).

---

## 1. Estrategia del Embudo de Validación (Funnel)

El objetivo es medir el interés real del público objetivo (oficinistas y personas con falta de tiempo en Nasca) minimizando el riesgo financiero mediante una **prueba de humo** (*smoke test*).

```
[Anuncio en Facebook Ads] 
       │ (Disparador psicológico: Dolor actual vs. Consecuencia futura)
       ▼
[Landing Page en Astro] 
       │ (Estructura AIDA + Concientización sobre la salud)
       ▼
[Formulario de Encuesta] 
       │ (Captura de datos + Segmentación de necesidades)
       ▼
[Conversión / Lead Cualificado] 
       (Base de datos en WhatsApp + Cupón de 30% de descuento)
```

---

## 2. Psicología de Ventas y Puntos de Dolor

Para que la estrategia sea altamente persuasiva, el mensaje no se centrará en "comer vegetales", sino en las consecuencias emocionales y físicas de una mala alimentación.

### Disparadores Psicológicos Clave:
* **Dolor Inmediato (Presente):** La pesadez extrema después de almorzar en la calle (*"el sopor de la tarde"*), la falta de energía para rendir en el trabajo, el gasto diario acumulado en comida de baja calidad y el aumento de peso involuntario.
* **Dolor Latente (Futuro Temido):** El miedo real a desarrollar enfermedades crónicas costosas y limitantes como la **diabetes**, **gastritis crónica**, o problemas cardiovasculares, afectando la estabilidad familiar y financiera.
* **Aversión a la Pérdida:** El usuario siente que si no cambia sus hábitos hoy, perderá sus mejores años de productividad y gastará sus ahorros futuros en clínicas.
* **Recompensa Inmediata:** Un **30% de descuento** en una prueba de 3 días a cambio de solo 1 minuto de su tiempo.

---

## 3. Arquitectura y Diseño Web (Astro + Antigravity CLI)

La página web será una *Landing Page* (página de aterrizaje) de una sola sección, ultra rápida, optimizada para dispositivos móviles (donde se origina el tráfico de Facebook) y libre de distracciones.

### Configuración Técnica Inicial:
1.  **Inicialización del Proyecto:** Uso de `antigravity cli` para el andamiaje, despliegue o gestión de la infraestructura cloud/edge.
2.  **Framework:** **Astro**, seleccionado por su rendimiento superior (cero JavaScript por defecto), velocidad de carga crítica para redes móviles en Nasca y excelente SEO adaptado a componentes aislados.
3.  **Estilos:** Interfaz limpia con una paleta de colores desaturados y profesionales (verdes orgánicos sutiles, fondos claros para legibilidad y acentos contrastantes para los botones de acción).

### Estructura de Contenido de la Landing Page (Modelo AIDA):

#### Bloque 1: Cabecera Impactante (Atención)
* **Titular Principal:** `¿Tu almuerzo diario te está alimentando o te está enfermando lentamente?`
* **Subtítulo:** `Una alternativa balanceada, libre de grasas saturadas y diseñada para el ritmo de la oficina en Nasca.`
* **Elemento Visual:** Contraste fotográfico nítido (Menú tradicional grasoso vs. Almuerzo saludable/fresco).

#### Bloque 2: Agitación del Dolor (Interés / Deseo)
* **Cuerpo de Texto Persuasivo:** * *“En Nasca, el tiempo corre rápido y las opciones en la calle siempre son las mismas: frituras, aceites reciclados y exceso de carbohidratos. Terminas de comer y llega el cansancio que arruina tu tarde de trabajo.”*
    * *“Pero el verdadero peligro no es la pesadez de hoy. Es el diagnóstico médico de mañana. La diabetes, el colesterol elevado y la gastritis no avisan; se construyen en cada menú diario que descuidas. Tu salud y tu tranquilidad familiar no deberían ser el precio de trabajar duro.”*

#### Bloque 3: La Solución y Beneficio (Acción)
* **Presentación:** *“Estamos diseñando un sistema de suscripción mensual que lleva desayunos energéticos y almuerzos balanceados directamente a tu oficina o casa en Nasca.”*
* **Llamado a la Acción (CTA):** `Asegura un 30% de Descuento en tu Prueba de 3 Días.`
* **Instrucción:** *“Ayúdanos a elegir los platos perfectos respondiendo 4 preguntas rápidas. Al finalizar, reservarás tu cupón exclusivo de lanzamiento.”*

---

## 4. Estructura de la Encuesta (Formulario Integrado)

Para evitar la fricción, el formulario se incrustará directamente en la sección final de la Landing Page mediante un componente de Astro.

| # | Pregunta | Tipo de Entrada | Opciones de Respuesta | Objetivo de Negocio |
|---|---|---|---|---|
| **1** | ¿Qué servicio te gustaría recibir principalmente? | Opción Múltiple | - Solo Desayuno saludable<br>- Solo Almuerzo balanceado<br>- Ambos (Desayuno y Almuerzo) | Definir la demanda del modelo de negocio. |
| **2** | ¿Cuál es tu mayor problema actual con las comidas en Nasca? | Selección Única | - Todo tiene demasiada grasa/condimento.<br>- No hay opciones sanas cerca de mi oficina.<br>- No tengo tiempo de cocinar temprano. | Validar cuál es el dolor más rentable de solucionar. |
| **3** | ¿Qué aspecto de tu salud te preocupa más cuidar o prevenir? | Selección Única | - Controlar/bajar de peso y tener más energía.<br>- Evitar enfermedades futuras (diabetes, gastritis). | Refinar el marketing de contenido futuro. |
| **4** | ¿Dónde te gustaría recibir el servicio? | Selección Única | - En mi Oficina (Zona Centro / Comercial)<br>- En mi Domicilio | Mapear la logística de delivery en la ciudad. |
| **5** | ¿Cuánto estarías dispuesto a invertir en tu alimentación saludable por día? (Contexto Nasca: Desayuno común S/ 10, Almuerzo S/ 10 a S/ 15) | Selección Única | - S/ 12 por desayuno saludable<br>- S/ 15 por almuerzo balanceado<br>- S/ 25 por el combo completo diario con delivery | Validar la viabilidad de precios y rentabilidad frente al menú tradicional. |
| **6** | ¡Reserva tu 30% de Descuento! | Campos de Texto | - Nombre completo<br>- Número de WhatsApp | **Captación de Leads (Clientes potenciales listos para el cierre).** |

---

## 5. Cronograma de Implementación Flash

* **Fase 1: Configuración y Maquetación (Días 1-2):**
    * Estructurar el proyecto Astro utilizando `antigravity cli`.
    * Escribir el código HTML/CSS enfocado en el copy persuasivo.
    * Integrar el formulario (Google Forms, Typeform o API directa a base de datos).
* **Fase 2: Lanzamiento de Campaña (Día 3):**
    * Crear la campaña en Facebook Ads segmentando geográficamente en **Nasca** (público de 23 a 55 años, enfocado en profesionales, trabajadores de oficina e instituciones).
    * Presupuesto de prueba optimizado para clics hacia el enlace de la web.
* **Fase 3: Análisis de Métricas (Día 7):**
    * Evaluar el porcentaje de conversión: `(Visitas a la web / Encuestas llenadas) * 100`.
    * Si el ratio de conversión de WhatsApps supera el 15-20%, el mercado en Nasca está validado y listo para la fase operativa.
