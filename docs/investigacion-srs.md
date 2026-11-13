# Investigación: Especificación de Requerimientos de Software (SRS/ERS)

## 1. ¿Qué es un SRS/ERS y qué problemas evita en un proyecto?
Un **SRS** (*Software Requirements Specification*) o **ERS** (*Especificación de Requerimientos de Software*) es un documento técnico formal que funciona como un contrato entre el cliente y el equipo de desarrollo, describiendo de manera completa y precisa el comportamiento externo, las funciones y las restricciones que debe cumplir un sistema de software antes de ser construido (IEEE, 1998).

**Problemas principales que evita:**
* **Ambigüedad y malentendidos:** Elimina suposiciones sobre lo que el cliente quiere y lo que el programador entiende.
* **Corrupción del alcance (*Scope Creep*):** Evita que se agreguen funciones no planeadas a mitad del desarrollo sin evaluar su impacto en tiempo y costo.
* **Retrabajo y sobrecostos:** Detectar y corregir un error en la fase de requerimientos es hasta 100 veces más económico que corregirlo cuando el sistema ya está en producción (Pressman & Maxim, 2021).
* **Falta de criterios de prueba:** Proporciona la base exacta para que el equipo de QA (aseguramiento de calidad) sepa qué y cómo validar el producto final.

## 2. Secciones propuestas por el estándar IEEE 830
El estándar **IEEE Std 830-1998** (hoy evolucionado hacia la norma ISO/IEC/IEEE 29148) propone una estructura dividida en tres grandes secciones principales:
1. **Introducción:** Define el contexto del documento. Incluye el *Propósito* (a quién va dirigido), el *Alcance* (qué hará y qué no hará el software), *Definiciones, acrónimos y abreviaturas* (glosario), *Referencias* y una *Visión general* de la organización del resto del documento.
2. **Descripción General:** Explica los factores generales que afectan al producto y sus requerimientos sin entrar en detalles técnicos. Contiene la *Perspectiva del producto* (si es independiente o parte de un sistema mayor), *Funciones del producto* (resumen general), *Características de los usuarios* (roles y nivel técnico), *Restricciones* (lenguajes, hardware, normativas) y *Supuestos y dependencias*.
3. **Requerimientos Específicos:** Es el núcleo técnico del documento. Detalla a nivel de diseño e implementación todos los *Requerimientos Funcionales* (entradas, procesos y salidas), *Interfaces externas* (usuario, hardware, software), *Requerimientos de rendimiento*, *Restricciones de diseño* y *Atributos del sistema* (seguridad, disponibilidad, mantenibilidad).

## 3. Características de un buen requerimiento
De acuerdo con Wiegers y Beatty (2013), todo requerimiento bien redactado debe ser:
* **Correcto:** Refleja fielmente una necesidad real del negocio o usuario.
* **No ambiguo:** Tiene una sola interpretación posible para cualquier lector.
* **Completo:** Contiene toda la información necesaria para ser implementado sin asumir datos faltantes.
* **Consistente:** No entra en contradicción con otros requerimientos del mismo documento.
* **Factible:** Es posible desarrollarlo dentro del presupuesto, tiempo y tecnología disponibles.
* **Verificable:** Existe una forma objetiva (prueba, inspección o medición) de comprobar que se cumplió.

**Ejemplo comparativo:**
* ❌ **Malo (ambiguo y no verificable):** *"El sistema debe ser rápido al cargar los reportes y fácil de usar para cualquier empleado."* (No define qué significa "rápido" ni "fácil").
* ✅ **Bueno (no ambiguo y verificable):** *"El sistema debe generar y mostrar en pantalla el reporte mensual de ventas en un tiempo máximo de 3 segundos para consultas de hasta 10,000 registros."*

## 4. Plantillas y herramientas para escribir y versionar un SRS
* **Plantillas estándar:**
  * *IEEE 830 / ISO 29148:* Ideal para proyectos formales o académicos con alcance bien definido.
  * *Volere Requirements Specification Template:* Muy utilizada en la industria; incluye tarjetas detalladas para cada requerimiento con criterios de ajuste.
  * *SRS Ágil (Basado en Historias de Usuario):* Estructura ligera enfocada en épicas, historias de usuario y criterios de aceptación (formato *Dado-Cuando-Entonces*).
* **Herramientas de escritura y versionado:**
  * *Control de versiones en texto plano:* **Markdown (.md)** alojado en **Git / GitHub / GitLab**. Permite historial de cambios línea por línea, revisiones mediante *Pull Requests* y vinculación directa con tareas (*Issues*).
  * *Gestión especializada (ALM):* **Jira** (junto con Confluence), **IBM Engineering Requirements Management DOORS**, **Azure DevOps** o **ReqView**.

---

## Elección de plantilla y justificación
Para este proyecto utilizaremos una **plantilla híbrida basada en el estándar IEEE 830 adaptada a formato Markdown**, incorporando fichas estructuradas (ID, Título, Descripción, Prioridad y Criterio de Aceptación) para la Sección 3. 

**Justificación:** Esta estructura nos brinda el rigor metodológico y la claridad contextual de las secciones 1 y 2 del estándar IEEE 830, pero al escribirse en Markdown dentro de GitHub nos permite mantener el documento ligero, versionado junto al código fuente y transformar cada requerimiento funcional directamente en un *Issue* rastreable en el tablero del equipo.

---

## Referencias (APA 7)
* Institute of Electrical and Electronics Engineers. (1998). *IEEE Recommended Practice for Software Requirements Specifications* (IEEE Std 830-1998). IEEE Computer Society. https://doi.org/10.1109/IEEESTD.1998.88286
* Pressman, R. S., & Maxim, B. R. (2021). *Ingeniería de software: Un enfoque práctico* (9.ª ed.). McGraw-Hill Education.
* Sommerville, I. (2016). *Software Engineering* (10.ª ed.). Pearson.
* Wiegers, K., & Beatty, J. (2013). *Software Requirements* (3.ª ed.). Microsoft Press.

---

## Declaración de uso de Inteligencia Artificial
Se utilizó inteligencia artificial generativa (Gemini) como herramienta de apoyo para estructurar el documento en formato Markdown, sintetizar los conceptos teóricos de la bibliografía consultada y verificar el formato de citación APA 7. La información técnica fue verificada contra los estándares del IEEE y los textos base de Ingeniería de Software mencionados en las referencias.
