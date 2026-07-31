# Progreso

## Estado actual

Certificación *Machine Learning with Python* completa: los 5 proyectos aparecen
superados en freeCodeCamp y las lecciones estaban al 32/32 y 4/4. Siguiente paso:
reclamar la certificación desde los ajustes de la cuenta, que exige aceptar la
política de honestidad académica en persona. Sin bloqueos.

## Registro

### 2026-07-31

- **Hecho:** entregados en freeCodeCamp los 4 proyectos, enlazando cada notebook
  de este repositorio. Los cinco proyectos figuran ya como superados.
- **Bloqueo:** la certificación queda sin reclamar a propósito; ese paso lo da
  Johan.

### 2026-07-31

- **Hecho:** resueltos y ejecutados los 4 notebooks pendientes de la
  certificación. Health Costs con MAE 2027 (límite 3500), Book Recommendation
  KNN con el test superado, SMS Classifier con 98,1 % de accuracy en validación
  y los 7 mensajes de prueba correctos, y Cat and Dog con CNN + aumento de datos.
  Las lecciones en vídeo (TensorFlow 32/32 y How Neural Networks Work 4/4) ya
  estaban completas de antes.
- **Decisión:** ejecutar todo en local (Python 3.9 + TensorFlow 2.20, CPU) en vez
  de Colab, para no depender de la sesión de Google. Obliga a dos ajustes sobre
  las plantillas: quitar `tf-nightly`/`tensorflow-datasets` del clasificador de
  SMS, y fijar `TF_USE_LEGACY_KERAS=1` con `tf_keras` en el de gatos y perros,
  porque `ImageDataGenerator` no existe en Keras 3. Ninguna celda de test tocada.
- **Decisión:** repositorio nuevo para los 4 notebooks en lugar de reutilizar el
  fork `boilerplate-rock-paper-scissors`, que es el boilerplate del quinto
  proyecto y tiene otro historial. Se enlazan entre sí desde el README.
