# Arquitectura del Sistema

## Descripción

El sistema sigue una arquitectura cliente-servidor distribuida,
permitiendo la comunicación entre frontend, backend y base de datos.

## Componentes

### Frontend
Aplicación web desarrollada en React que interactúa con la API.

### Backend
Servidor Node.js encargado de la lógica de negocio.

### Base de Datos
Sistema PostgreSQL para almacenamiento persistente.

### Servicios Externos
Servicios de autenticación y notificaciones.

## Flujo de Comunicación

Usuario → Frontend → API Backend → Base de Datos

## Beneficios

- Escalabilidad
- Separación de responsabilidades
- Seguridad
- Mantenibilidad
