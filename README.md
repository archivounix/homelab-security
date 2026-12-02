# homelab-security

Laboratorio doméstico de seguridad: una estación Debian y un servidor de casa endurecidos,
con backups verificados y monitorización. Este repositorio documenta la arquitectura y las
decisiones; **no incluye direcciones, credenciales ni datos de terceros**.

## Qué demuestra

- Que administro un host Linux de principio a fin: cifrado, red, accesos, backups y
  monitorización.
- Que tomo decisiones de seguridad con criterio y las documento.
- Que separo laboratorio de cliente y no publico datos sensibles.
- Que el diseño se puede explicar a alguien no técnico.

## Arquitectura

```
[Internet] ── WireGuard (VPN) ── [Router]
                                   │
                 ┌─────────────────┴─────────────────┐
                 │                                   │
        [Estación Debian]                   [Servidor de casa]
         · LUKS2 sobre LVM                   · RAID1 sobre LUKS2
         · nftables + killswitch             · servicios autohospedados
         · AppArmor, auditd, AIDE            · backups con restic
         · DNS sobre TLS                     · acceso por SSH y Tor
                 │                                   │
                 └────────── monitorización ─────────┘
                          (alertas y salud de discos)
```

## Qué hay implementado

- **Cifrado en reposo:** LUKS2 sobre LVM en la estación y RAID1 sobre LUKS2 en el servidor,
  con copia de las cabeceras y política de apertura bajo demanda.
- **Red:** cortafuegos nftables con *killswitch* para la VPN, WireGuard como salida por
  defecto y DNS sobre TLS contra un resolutor público.
- **Endurecimiento del host:** AppArmor, auditd, AIDE con reglas de integridad, fail2ban y
  actualizaciones automáticas.
- **Backups:** repositorio restic cifrado, ejecución periódica y verificación de que el
  último snapshot existe y es reciente (`backup-verify`).
- **Monitorización:** comprobación de Internet, router, servidor y servicios; aviso si un
  equipo deja de responder y revisión semanal de la salud de los discos.
- **Privacidad:** navegación y servicios expuestos por Tor cuando aplica; minimización de
  datos y separación de entornos.

## Decisiones de diseño

| Decisión | Motivo |
|---|---|
| Cifrado completo, sin TPM | La clave no queda ligada al hardware; el arranque depende de una passphrase |
| *Killswitch* en nftables | Si la VPN cae, el tráfico no sale en claro |
| Backups cifrados y verificados | Un backup que no se prueba no es un backup |
| AIDE + auditd | Integridad de ficheros y trazabilidad de eventos |
| Monitorización propia | Detectar caídas y fallos de disco sin depender de un servicio externo |

## Repositorios relacionados

- [linux-hardening-audit](https://github.com/archivounix/linux-hardening-audit) — auditoría
  del estado de endurecimiento de un host Linux.
- [backup-verify](https://github.com/archivounix/backup-verify) — verificación de snapshots
  de restic desde systemd.

## Estado

Laboratorio propio en funcionamiento desde 2025; documentado en 2026. **No es un entorno de
cliente ni un portfolio de pentest.**

## Límites

- No incluye direcciones, credenciales ni datos de terceros.
- Las decisiones están pensadas para un laboratorio doméstico; en una empresa cambian el
  alcance y los requisitos.
- No sustituye una auditoría independiente.

## Licencia

MIT.
