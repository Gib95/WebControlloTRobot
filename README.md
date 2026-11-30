# RoboHand AI

RoboHand AI es una plataforma web para registrar, gestionar y controlar manos robóticas físicas conectadas mediante ESP32.

## Objetivo

Centralizar el acceso y la administración de dispositivos IoT robóticos desde un dashboard privado, permitiendo consultar su estado y preparar controles seguros para sus movimientos.

## Funcionalidades previstas

- Registro e inicio de sesión de usuarios.
- Gestión de dispositivos ESP32 vinculados a cada cuenta.
- Consulta del estado de conexión y de la actividad reciente.
- Control manual de los movimientos de manos robóticas.
- Registro de permisos, órdenes y eventos del dispositivo.
- Integración con MQTT en fases posteriores.
- Asistente de control mediante IA en fases futuras.

## Tecnologías

- Next.js con App Router
- TypeScript
- Tailwind CSS
- Supabase Authentication y PostgreSQL
- Vercel
- GitHub Actions

## Estado del proyecto

El hardware ya existe, pero esta primera fase se centra en preparar la aplicación web y su modelo de datos. Las comunicaciones MQTT, la inteligencia artificial, las actualizaciones OTA y el vídeo no están implementadas todavía.
