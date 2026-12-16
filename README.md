# Yttem Slot Recovery

**Prototipo frontend 0.1 — demostración pública**

Yttem Slot Recovery explora una agenda inteligente para negocios que trabajan con citas: barberías, peluquerías, centros de uñas y otros servicios con duración y disponibilidad programables.

## Probar la demo
Cuando GitHub Pages esté activo: https://fran2000ia-source.github.io/Yttem-Slot-Recovery/

## Incluye
- Resumen de negocio y agenda ficticia.
- Clientes con fiabilidad observada, recurrencia, preferencias y valor histórico como dimensiones separadas.
- Detección de hueco y selección orientativa de clientes compatibles.
- Envío y aceptación simulados de propuestas.
- Formulario de reserva pública demostrativo.
- Reinicio del estado de la demo.

## Ejecutar localmente
Abre `index.html` en un navegador moderno. No requiere instalación, dependencias ni backend.

## Límites
- Todos los datos son ficticios.
- No se envían SMS, WhatsApp ni correos.
- No existe backend, autenticación, persistencia compartida ni multi-tenancy.
- El formulario no transmite ni almacena los datos introducidos.
- Las puntuaciones son ilustrativas, no probabilidades calibradas.
- No utilizar para gestionar reservas reales.

## Publicación
El workflow de GitHub Actions despliega el sitio estático cuando GitHub Pages está configurado con origen **GitHub Actions**.

## Próximos hitos
1. Validar recorrido y comprensión de la propuesta.
2. Diseñar modelo de datos y reglas de disponibilidad.
3. Implementar backend transaccional para impedir dobles adjudicaciones.
4. Añadir privacidad, consentimiento, autenticación y separación por negocio.
5. Integrar calendario y notificaciones.
6. Medir huecos recuperados, tiempo de ocupación, aceptación y valor neto.

Yttem Research Lab · 2026
