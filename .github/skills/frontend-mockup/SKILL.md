---
name: frontend-mockup
description: >
  Úsalo cuando el usuario necesite generar rápidamente prototipos de interfaz,
  bocetos de páginas o mockups UI. Palabras clave de activación: mockup,
  prototipo, boceto, wireframe, layout de página, "hazme una pantalla".
  Entrega un único archivo HTML interactivo, para alinear diseño, no para
  producción.
---

# Skill de Mockup Frontend

## Principios clave

El objetivo de este Skill es producir **borradores de interfaz rápidos,
comparables e interactivos** para fijar la dirección de diseño antes de
implementar el frontend real.

**Tres reglas de hierro:**
1. **Entrega en un solo archivo**: cada mockup es un `.html` independiente,
   con CSS y JS inline. Sin herramientas de build, sin CDN, sin paquetes npm.
2. **Interactividad antes que pixel-perfect**: los enlaces deben poder
   clicarse, el hover debe dar feedback y debe haber al menos un cambio de
   estado (abrir modal, filtrar, cambiar tabs). Un borrador que “se mueve”
   vale más que una imagen estática perfecta.
3. **Contenido real antes que Lorem ipsum**: usa títulos, botones, nombres
   y números reales. No rellenes con texto de relleno.

## Pasos de ejecución

### Paso 1: Confirmar alcance
Pregunta al usuario (o infiere del contexto):
- ¿Qué **página** es? ¿Cuál es su función principal?
- ¿Hay **captura de referencia o diseño existente** que haya que respetar?
- ¿Necesita **varias propuestas** para comparar? Si sí, genera 2–3 versiones
  con direcciones de diseño distintas.

### Paso 2: Definir dirección visual
Antes de escribir código, resume en una frase, por ejemplo:
- “Limpio, editorial, tipo Linear”
- “Alta densidad de información, para panel de administración”
- “Relajado, bordes redondeados, sombras suaves, para producto de consumo”

No busques “que se vea bien en general”. Elige una dirección clara y
mantenla en todo el mockup.

### Paso 3: Generar el HTML
- Ruta de salida: `mockups/<feature-name>.html`
- Stack: **HTML nativo + `<style>` inline + `<script>` inline**
- Responsive: al menos adaptado a móvil (`max-width: 640px`) y escritorio
- Estados obligatorios:
  - Estado por defecto / con datos
  - **Estado vacío** (mensaje cuando la lista no tiene contenido)
  - Al menos un estado interactivo (abrir modal, cambiar tab, etc.)

### Paso 4: Autochequeo
Antes de entregar, verifica:
- [ ] El archivo se abre directamente en el navegador sin errores de consola
- [ ] Hay al menos una interacción clicable
- [ ] El estado vacío es visible o hay un comentario que explique cómo activarlo
- [ ] No hay dependencias externas hardcodeadas

## Formato de entrega

Al entregar, proporciona:
1. La ruta del archivo generado
2. Una frase sobre la dirección de diseño
3. Si generaste varias propuestas, una tabla con las diferencias entre ellas
