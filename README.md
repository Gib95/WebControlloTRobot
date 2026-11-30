# RoboHand AI

RoboHand AI es una plataforma web alojada en la nube para registrar, gestionar y controlar manos robóticas físicas conectadas mediante ESP32.

## Objetivo

Centralizar el acceso y la administración de dispositivos IoT robóticos desde un dashboard privado, permitiendo consultar su estado y preparar controles seguros para sus movimientos. La web y sus servicios se desplegarán en la nube para que los usuarios puedan acceder a la plataforma desde un navegador.

## Funcionalidades previstas

- Registro e inicio de sesión de usuarios.
- Gestión de dispositivos ESP32 vinculados a cada cuenta.
- Consulta del estado de conexión y de la actividad reciente.
- Control manual de los movimientos de manos robóticas.
- Registro de permisos, órdenes y eventos del dispositivo.
- Integración con MQTT mediante EMQX en fases posteriores.
- Asistente de control mediante IA en fases futuras.

## Tecnologías elegidas

| Tecnología | Uso |
| --- | --- |
| Next.js | Aplicación web y API |
| TypeScript | Lenguaje principal |
| Tailwind CSS | Diseño e interfaz |
| Supabase | Autenticación y PostgreSQL |
| Vercel | Despliegue de la web en la nube |
| MQTT / EMQX | Comunicación con los dispositivos ESP32 (prevista; aún no implementada) |
| GitHub | Repositorio y control de versiones |
| GitHub Actions | Automatización de pruebas y comprobaciones |

## Estado del proyecto

El hardware ya existe, pero esta primera fase se centra en preparar la aplicación web y su modelo de datos. El alojamiento en Vercel y los servicios de Supabase deberán configurarse para el despliegue. Las comunicaciones MQTT/EMQX, la inteligencia artificial, las actualizaciones OTA y el vídeo no están implementados todavía. No se debe asumir que existe una conexión activa con el hardware hasta completar y validar esa integración.
