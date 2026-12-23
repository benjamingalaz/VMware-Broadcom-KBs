# Certificados de vCenter

[Volver al índice](README.md)

## Comprobar vencimientos

Por SSH en la VCSA, como `root`. Solo lee, no cambia nada:

```bash
for store in $(/usr/lib/vmware-vmafd/bin/vecs-cli store list); do
  echo "STORE $store"
  /usr/lib/vmware-vmafd/bin/vecs-cli entry list --store "$store" --text | grep -E "Alias|Not After"
done
```

Este comando revisa los almacenes de VECS. El certificado de firma STS no está ahí: para ese, usa vCert o el KB 318968.

## Herramienta recomendada: vCert

| KB | Para qué | Versiones |
| --- | --- | --- |
| [385107](https://knowledge.broadcom.com/external/article/385107) | Script con menú para revisar y reemplazar los certificados de vCenter | 7.x, 8.x, 9.x |
| [394899](https://knowledge.broadcom.com/external/article/394899) | vCert informa `TenantCredential signing certificate EXPIRED` | 7.0 y 8.0 |

## Servicios caídos o login fallido

| KB | Para qué |
| --- | --- |
| [344201](https://knowledge.broadcom.com/external/article/344201) | Falla el login o no arrancan los servicios por certificados vencidos |

## Certificado STS

| KB | Para qué | Versiones |
| --- | --- | --- |
| [318968](https://knowledge.broadcom.com/external/article/318968) | Comprobar el vencimiento del STS y reemplazarlo | 7.x, 8.x |
| [316619](https://knowledge.broadcom.com/external/article/316619) | `Signing certificate is not valid` o `No healthy upstream` | 7.x, 8.x, 9.x |

## Reemplazar o regenerar

| KB | Para qué | Versiones |
| --- | --- | --- |
| [318946](https://knowledge.broadcom.com/external/article/318946) | Reemplazar certificados SSL con vSphere Certificate Manager | 7.x, 8.x |
| [2112283 (número antiguo)](https://knowledge.broadcom.com/external/article?legacyId=2112283) | Regenerar los certificados con la VMCA autofirmada | 6.x, 7.x, 8.0 |

## Para entender el tema

- [KB 376720: guía de los almacenes de certificados de vCenter](https://knowledge.broadcom.com/external/article/376720)
- [Documentación de vSphere 8.0: cómo se administran los certificados](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-authentication/GUID-779A011D-B2DD-49BE-B0B9-6D73ECF99864.html)
