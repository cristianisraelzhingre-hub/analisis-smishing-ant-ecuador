# Análisis pasivo de smishing: suplantación ANT (Ecuador)

- **Fecha de análisis:** 2026-12-27
- **Vector:** SMS con enlace engañoso (`hxxps://ant[.]gobsc[.]eu[.]cc/ec`)
- **IP resuelta:** `149.41.136.231` (`149.41.136.0/24`, Tencent Cloud)
- **Nameservers:** `ns1.namemartns.com`, `ns2.namemartns.com`
- **SHA-256 (`respuesta.bin`, 10 B):** `d5312698ae8ed2fff78966508b00a43ad353abf75cdfaff4e0d162384acb48b0`

## Metodología y hallazgos
1. Reconocimiento DNS y WHOIS pasivo sin interacción interactiva en navegador.
2. Correlación de NS (`namemartns.com`) con campañas previas observadas en el laboratorio.
3. Cabecera `HTTP/1.1 200 OK` (`openresty`) con carga mínima (10 bytes: ASCII `Redirected` sin cabecera `Location`), compatible con *cloaking*, geolocalización/filtrado o baja del *landing*.

## Nota de seguridad
Sin datos personales, números de teléfono ni capturas sin revisar del dispositivo.
