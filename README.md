# 🌍 Eco-Audit Agent: AI Compliance Auditor (ISO 14064)

> **Proyecto Capstone:** 5-Day AI Agents Intensive Course with Google (2025)

## 📋 Sobre el Proyecto

**Eco-Audit Agent** es una solución de IA diseñada para automatizar la pre-auditoría de inventarios de Gases de Efecto Invernadero (GEI). Este agente actúa como un puente entre la normativa técnica (**ISO 14064 / GHG Protocol**) y la inteligencia artificial generativa.

El proyecto aborda un problema crítico en la aplicación de LLMs en ingeniería legal y ambiental: la **"alucinación numérica"**. Los modelos de lenguaje son excelentes razonando semánticamente pero imprecisos en matemáticas. Este agente resuelve ese desafío separando el razonamiento jurídico del cálculo aritmético.

## 🚀 Funcionalidades Clave

* **Razonamiento Normativo:** El agente interpreta lenguaje natural desestructurado (ej: "gasté 500 euros en taxis") y lo clasifica según los Alcances 1, 2 o 3 de la normativa.
* **Cero Alucinaciones (Grounding):** Utiliza **Function Calling** para delegar los cálculos matemáticos a una función determinista en Python, garantizando precisión del 100% en los resultados.
* **Manejo de Errores y Sinónimos:** Reconoce variaciones lingüísticas (diésel/gasoil) y gestiona excepciones (falta de datos técnicos) reportándolas como hallazgos de auditoría.
* **Reporte Estructurado:** Genera automáticamente tablas en Markdown listas para informes de sostenibilidad.

## 🛠️ Tecnologías y Arquitectura

Este proyecto implementa los conceptos core aprendidos en el *Google AI Agents Intensive*:

* **Modelo:** Google Gemini 1.5 Flash (optimizado para latencia y razonamiento).
* **SDK:** `google-generativeai` (Python).
* **Agentic Pattern:** Tool Use / Function Calling.
* **Prompt Engineering:** System Instructions estrictas para definir la "Persona" del auditor y forzar formatos de salida.
* **Seguridad:** Gestión de API Keys mediante `Secrets` (DevSecOps best practices).

### Flujo de Trabajo del Agente
1.  **Input:** Usuario introduce datos de consumo desordenados.
2.  **Reasoning:** El LLM analiza el contexto y decide qué herramienta invocar.
3.  **Action:** Ejecuta `calcular_huella_carbono()` en Python con factores de emisión reales.
4.  **Observation:** Recibe el resultado matemático exacto.
5.  **Response:** Genera el informe final integrando el dato calculado con la justificación normativa.

## 👨‍💻 Sobre el Autor

**Pablo López Vaca**
*Legal Compliance | Gestión Ambiental & Sostenibilidad | Datos e IA*

Este proyecto refleja mi visión profesional: la integración de la **seguridad jurídica** y el **rigor técnico** en el desarrollo de soluciones de Inteligencia Artificial. Combino experiencia en *compliance* regulatorio con habilidades avanzadas en ciencia de datos para crear herramientas que no solo son innovadoras, sino también precisas y auditables.

---
*Este repositorio es parte de los entregables finales para la certificación de Agentes de IA de Google & Kaggle.*
