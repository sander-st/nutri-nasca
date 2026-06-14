# Nutri-Nasca: Landing Page de Validación de Mercado

Nutri-Nasca es una landing page interactiva y optimizada para dispositivos móviles diseñada para validar la demanda de un servicio de suscripción de desayunos y almuerzos saludables en la ciudad de **Nasca, Perú**. 

El proyecto utiliza un enfoque de **psicología de ventas (AIDA)** y una **prueba de humo (smoke test)** para medir el interés real de profesionales y oficinistas antes de realizar inversiones logísticas y operativas.

---

## 🚀 Tecnologías Utilizadas

- **[Astro](https://astro.build/)**: Framework web moderno enfocado en la velocidad y optimización de entrega de HTML estático.
- **Vanilla CSS**: Estilos a medida que evitan el exceso de código, garantizando un rendimiento óptimo en redes móviles locales.
- **Google Fonts (Outfit)**: Tipografía premium y moderna para mejorar la legibilidad y estética del sitio.
- **Integración con WhatsApp**: Redirección inteligente que detecta si el usuario está en un dispositivo móvil (usando la API clásica de WhatsApp) o en una PC (forzando WhatsApp Web) para evitar fricciones.

---

## 🛠️ Estructura del Proyecto

La landing page se compone de secciones modulares ubicadas en la carpeta [src/components](file:///data/data/com.termux/files/home/desktop/nutri-nasca/src/components):

- **[Hero.astro](file:///data/data/com.termux/files/home/desktop/nutri-nasca/src/components/Hero.astro)**: Cabecera con propuesta de valor y disparadores psicológicos enfocados en el almuerzo del día a día.
- **[PainPoints.astro](file:///data/data/com.termux/files/home/desktop/nutri-nasca/src/components/PainPoints.astro)**: Sección de agitación del dolor físico y financiero de una mala alimentación, generando conciencia sobre la salud a futuro.
- **[Solution.astro](file:///data/data/com.termux/files/home/desktop/nutri-nasca/src/components/Solution.astro)**: Explicación de la suscripción saludable y el incentivo de un **30% de descuento** por lanzamiento.
- **[SurveyForm.astro](file:///data/data/com.termux/files/home/desktop/nutri-nasca/src/components/SurveyForm.astro)**: Formulario interactivo que recopila preferencias (ubicación, tipo de servicio, presupuesto) y datos de contacto, redirigiendo al usuario al chat de WhatsApp del negocio con el mensaje listo.

---

## 🧞 Comandos y Desarrollo

Para ejecutar el proyecto localmente y realizar pruebas, utiliza los siguientes comandos (con `pnpm`):

| Comando | Acción |
| :--- | :--- |
| `pnpm install` | Instala las dependencias del proyecto |
| `pnpm dev` | Inicia el servidor de desarrollo local en `localhost:4321` |
| `pnpm build` | Compila la aplicación optimizada para producción en `./dist/` |
| `pnpm preview` | Previsualiza el build de producción localmente |

---

## 📈 Estrategia de Validación de Clientes

1. **Tráfico dirigido**: Campañas geolocalizadas en Nasca mediante Facebook/Instagram Ads orientadas a personas en oficinas de 23 a 55 años.
2. **Medición de interés (Conversión)**: Conversión definida por los usuarios que envían la encuesta y llegan a WhatsApp para redimir el cupón.
3. **Validación del modelo**: Si la tasa de respuesta supera el 15-20% de las visitas únicas, se procede con la fase de operaciones reales del negocio.
