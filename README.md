![Santy’s Boutique](assets/cover.svg)

# Santy’s Boutique

**Gestión comercial · Inventario por sucursal · Aplicación web adaptable**

Una herramienta interna para coordinar catálogo, existencias y ventas de una boutique desde móvil, tablet o escritorio.

## El problema

La operación de varias sucursales necesita distinguir lo disponible de lo reservado, coordinar traslados y mantener trazabilidad en ventas y devoluciones.

## La propuesta

| Necesidad | Respuesta del producto |
| :--- | :--- |
| Organizar prendas | Catálogo con variantes, tallas, colores, fotografías y QR. |
| Consultar disponibilidad | Existencias físicas, reservadas y disponibles por sucursal. |
| Coordinar al equipo | Accesos diferenciados para administración y ventas. |
| Gestionar la operación | Ventas, descuentos, devoluciones parciales y traslados. |
| Revisar resultados | Resumen administrativo y exportación Excel de ventas y existencias. |

## Recorrido de uso

**Consultar catálogo → Revisar disponibilidad → Registrar venta → Consultar resultados**

Los traslados incorporan etapas de solicitud, reserva, envío y recepción. Las devoluciones se vinculan a la venta original.

## Decisiones de producto

- **Disponibilidad clara:** separar stock físico, reservado y disponible.
- **Responsabilidades definidas:** distinguir las acciones de administración y venta.
- **Trazabilidad:** conservar el contexto de entradas, ventas, devoluciones y traslados.
- **Uso adaptable:** atender la operación desde distintas pantallas.

## Tecnologías

**React · TypeScript · Supabase · PostgreSQL**

## Alcance y estado

Primera entrega funcional con entorno de pruebas. La documentación contempla pruebas de operaciones, permisos y flujos web. Continúan pendientes validaciones en dispositivos físicos e impresora, automatización de reservas y otras mejoras operativas antes del uso diario.

Es una herramienta interna: no es una tienda pública, no emite facturación fiscal y no integra pagos. Las ventas requieren conexión.

## Sobre esta presentación

Este repositorio contiene únicamente documentación y una portada editorial original; no incluye código de la aplicación, credenciales, datos de usuarios ni configuración de servicios. La portada no es una captura de la interfaz.

[← Volver al perfil de Martin Costas](https://github.com/pincho23)
