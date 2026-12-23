# KBs de VMware by Broadcom

Referencia rápida para casos de soporte en vCenter: qué comprobar primero y qué KB oficial abrir.

Es un repositorio personal, sin relación con Broadcom. La fuente válida es siempre el artículo oficial.

## ¿Qué estás viendo?

| Síntoma | Ir a |
| --- | --- |
| vCenter no deja iniciar sesión o sus servicios no arrancan | [Certificados: servicios caídos](certificados.md#servicios-caídos-o-login-fallido) |
| `Signing certificate is not valid` o `No healthy upstream` | [Certificados: STS](certificados.md#certificado-sts) |
| Hay que saber qué certificados vencen y cuándo | [Certificados: comprobar vencimientos](certificados.md#comprobar-vencimientos) |
| Hay que reemplazar o regenerar certificados | [Certificados: reemplazar](certificados.md#reemplazar-o-regenerar) |
| El upgrade de vCenter 7.0 a 8.0 U2 falla en el PreCheck | [Actualizaciones](actualizaciones.md) |

## Antes de tocar nada

Un cambio de certificados que sale mal puede dejar vCenter inaccesible. Según el [KB 344201](https://knowledge.broadcom.com/external/article/344201):

- **vCenter solo:** respaldo, o snapshot de la VM apagada.
- **Enhanced Linked Mode:** apaga todos los vCenter enlazados a la vez y toma un snapshot de cada nodo.
- **vCenter HA:** quita la configuración de VCHA antes de los snapshots.

## Contribuir

Abre un pull request con el síntoma, el número y título del KB, y las versiones que cubre. Un enlace por fila.
