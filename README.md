# Oasis Digital — Demo

Prototipo navegable de **Oasis Digital**, un sistema de monitoreo de humedales: estaciones con sensores
envían mediciones (pH, temperatura, oxígeno disuelto y nivel del agua), el sistema las guarda, las compara
con umbrales y genera alertas cuando un valor sale de la zona segura.

**👉 Ver la demo: https://<tu-usuario>.github.io/oasis-demo/**

> Esta es una **versión de demostración**: solo la interfaz, con datos de ejemplo fijos.
> No está conectada a la API, a la base de datos ni a estaciones reales, y los cambios no se guardan.

## Cómo entrar

El acceso ya viene escrito: solo pulsa **Entrar**.

Para ver el sistema con otros perfiles, cambia el correo antes de entrar (sirve cualquier clave):

| Correo | Rol | Qué puede hacer |
|---|---|---|
| `admin@oasis.local` | Administrador | Todo: usuarios, umbrales y estaciones |
| `tecnico@oasis.local` | Técnico | Atender alertas y eventos de las estaciones |
| `fiscalizador@oasis.local` | Fiscalizador | Consultar y revisar la auditoría |
| `autoridad@oasis.local` | Autoridad | Solo consulta |

El menú cambia según el rol.

## Qué se puede ver

- **Panel en vivo**: mapa de las estaciones, tarjetas con la última lectura y semáforo verde / amarillo / rojo según los umbrales.
- **Histórico**: gráficos por variable con la zona segura sombreada y rangos de 1 hora a 30 días.
- **Alertas**: lista con filtros, detalle y registro de atenciones.
- **Eventos**: desconexiones, reconexiones y batería baja de las estaciones.
- **Administración**: usuarios, umbrales y alta de estaciones, con sus validaciones.
- **Auditoría**: registro de quién hizo qué y cuándo.

## Sistema completo

La versión real (no incluida en este repositorio) está compuesta por:

- **Estaciones** que publican sus mediciones por **MQTT** (broker Mosquitto con usuario y clave por equipo).
- **API REST** en **Java 21 / Spring Boot**, con seguridad JWT por roles, auditoría y canal en tiempo real (SSE).
- Base de datos **PostgreSQL**.
- Web en **React + TypeScript** (esta interfaz).

---
