# Bellows 📸

Bellows (Fuelle) es una aplicación de cámara premium y minimalista para iOS que conecta el hardware moderno de los smartphones con las interacciones analógicas mecánicas y nostálgicas del pasado.

Inspirada en las clásicas cámaras plegables de mediados de siglo (cámaras de fuelle), toda la interfaz está diseñada en torno a la satisfacción táctil, la elasticidad física y la precisión mecánica.

---

## ── La Experiencia Principal ──

### 📐 Despliegue del Fuelle desde el Notch
En lugar de tocar botones tradicionales, Bellows se inicia con una pantalla limpia e inmersiva. Para activar el visor:
1. **Arrastra hacia abajo** desde el área segura superior (simulando el desplegado físico del fuelle de cuero).
2. A medida que arrastras, una **animación de resorte fluida y elástica** expande dinámicamente el acordeón del fuelle, revelando un microvisor para capturas rápidas de tipo apuntar y disparar.
3. Arrastrar más allá del umbral mecánico despliega por completo la consola principal de la cámara con una transición orgánica.

---

## 🎨 Lenguaje de Diseño y Estética

Diseñado con un estilo retro premium que valora el espacio en blanco, la tipografía limpia y los colores orgánicos.

*   **Paleta Cream (Retro Cálido):**
    *   `Fondo Cream`: `#FDFBF7` / `#F7F4EB` — tono cálido nostálgico con textura de papel antiguo.
    *   `Tipografía Charcoal`: `#2B2B2A` — sepia oscuro de alto contraste.
    *   `Marrón Cuero Vintage y Oro Mate`: Colores de acento elegantes y táctiles para resaltar las acciones mecánicas clave.
*   **Respuesta Táctica (Haptics):** Preparado con ganchos de integración para la respuesta háptica nativa (Taptic Engine) de iOS y efectos de sonido de obturador mecánico de alta fidelidad.

---

## 🛠 Pila Tecnológica y Arquitectura

*   **Framework:** 100% SwiftUI
*   **Animaciones:** Mecánica personalizada de resorte vector-elástico y física de resorte interactiva nativa de SwiftUI.
*   **Arquitectura:** Clean Architecture + MVVM, desacoplando los mecanismos de captura de hardware de los módulos de interacción de la interfaz de usuario.
*   **Requisitos:** iOS 17.0+ y dispositivos iPhone equipados obligatoriamente con Notch o Dynamic Island (muesca flotante de Face ID).

---

## 🗺 Hoja de Ruta (Roadmap)

- [x] Fase 1: Configuración de repositorios y prototipo físico de arrastre elástico.
- [ ] Fase 2: Integración de la sesión de captura de cámara (`AVFoundation`) en el microvisor.
- [ ] Fase 3: Implementación de diales mecánicos interactivos para Velocidad de Obturación e ISO.
- [ ] Fase 4: Biblioteca de estilos de película (Film Stocks) y efectos de shaders personalizados.
- [ ] Fase 5: Sonidos mecánicos de obturador y mapeo detallado del motor háptico.

---

*Desarrollado por Juan M. C.*  
*Proyecto Showcase de Portafolio*
