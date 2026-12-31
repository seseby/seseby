<h1 align="center">Sebastian Cristea</h1>

<p align="center">
  <strong>Administración de sistemas · Redes · Ciberseguridad defensiva</strong><br>
  Técnico en Sistemas Microinformáticos y Redes (SMR/SMX) · Estudiante de ASIR · Girona, España
</p>

<p align="center">
  <a href="https://seseby.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://seseby.github.io/assets/Sebastian-Cristea-CV.pdf">CV en PDF</a> ·
  <a href="https://www.linkedin.com/in/sebastian-cristea-10438a1b5/">LinkedIn</a> ·
  <a href="https://seseby.github.io/#contacto">Contacto</a>
</p>

En mis prácticas de soporte informático aprendí a documentar los pasos que resolvían cada incidencia. Ahora estudio ASIR en La Salle FP Online y uso mi laboratorio Linux para investigar alertas y comprobar si las medidas que aplico funcionan.

Busco una oportunidad junior en **soporte IT, administración de sistemas o análisis de alertas en un SOC**.

## Investigaciones de seguridad

### [Wazuh y Nginx · ¿Qué archivos se descargaron?](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/incident-reports/web-exposure.md)

En un ejercicio controlado dejé dos archivos de despliegue en un servidor web. Wazuh detectó el reconocimiento, pero para identificar las descargas tuve que contrastar las alertas con los registros de Nginx. Tras retirar los archivos, comprobé que ambas rutas devolvían `404` y que la portada seguía respondiendo con `200`.

[Arquitectura del homelab](https://github.com/seseby/homelab-cybersecurity-portafolio#arquitectura-del-laboratorio) · [Alerta y evidencias en Wazuh](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/06-wazuh-siem.md)

### [Brutus · ¿Qué acceso SSH abrió una terminal?](https://github.com/seseby/Writeups/blob/main/hackthebox/brutus/README.md)

En este reto forense de Hack The Box, SSH registró dos autenticaciones correctas de `root` desde la misma IP. Comparé `auth.log` y `wtmp` en UTC para identificar cuál abrió una sesión interactiva. Después reconstruí cuándo se creó una cuenta y cuándo recibió permisos de administración.

[Más investigaciones y laboratorios de seguridad](https://github.com/seseby/Writeups)

## Sistemas, automatización y desarrollo

| Proyecto | Qué hice |
| --- | --- |
| [Redes con Ubuntu](https://github.com/seseby/ASIR/blob/main/%F0%9F%93%81%20M01%20-%20Implantaci%C3%B3n%20de%20sistemas%20operativos/MIDLAB/README.md) | Dividí una red `/23` en dos `/24`, configuré un equipo como router y comprobé el recorrido del tráfico con `mtr`. |
| [Copias de seguridad con Bash](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/scripts/backup-homelab.sh) | Programé copias diarias con `cron` y documenté una [prueba de restauración en un directorio temporal](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/05-backup-restore.md). |
| [SportHub Alliance](https://github.com/seseby/ASIR/blob/main/%F0%9F%93%81%20M02%20-%20Gesti%C3%B3n%20de%20bases%20de%20datos/ENDTERM%20-%20SportHub%20Alliance/README.md) | Automaticé la migración de 19 tablas de MariaDB a PostgreSQL y comparé los recuentos en ambos motores. |
| [Vulnera](https://github.com/seseby/Vulnera) | Desarrollé un [buscador de vulnerabilidades](https://vulnera-ble.vercel.app/) en JavaScript con datos de EUVD, gestionada por ENISA. Los contadores por severidad abarcan todas las páginas de resultados. |

[Ver todas mis prácticas de ASIR](https://github.com/seseby/ASIR) · [Código de mi portfolio](https://github.com/seseby/seseby.github.io)
