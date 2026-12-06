# Caso de Persistencia — Proyecto "Detección de Ataques Evasivos IDS/IPS"

Proyecto en equipo del curso Ciberseguridad, Universidad de Lima (2026-2).
Este repositorio documenta únicamente el caso que ejecuté: persistencia en
Windows Server 2022 (AD) y su análisis de detección con 4 motores.

## Objetivo
Evaluar si Suricata, Snort, Zeek y Wazuh detectan una técnica de persistencia
en host cuando el atacante desactiva previamente la auditoría de Windows, y
correlacionar los hallazgos de red y de host con un asistente de IA (Gemini/MCP).

## Topología 
- Atacante: Kali Linux
- Sensor: Ubuntu con tcpdump, Suricata y Snort (offline), Zeek
- Víctima: Windows Server 2022 con Active Directory
- SIEM: Wazuh
- Correlación: consola CLI con Gemini vía MCP ("Centinela")
<img width="883" height="242" alt="image" src="https://github.com/user-attachments/assets/22b8c2c6-06cb-4676-87b9-3392d50929be" />


## Resumen del ataque
1. Obtención de credenciales válidas mediante cracking offline dirigido
   (diccionario basado en el nombre de la organización simulada).
2. Generación de un payload reverse shell y acceso remoto administrativo
   al servidor mediante shell remota por PowerShell.
3. Desactivación de Windows Defender y de los registros de auditoría de
   Windows antes de continuar.
4. Creación de una tarea programada que ejecuta el payload al inicio del
   sistema, con el usuario System.
5. Verificación de la persistencia tras reiniciar el servidor 
6. Automatización del listener del lado del atacante para hacerlo reproducible.

*No se incluyen comandos ni parámetros de explotación: el objetivo de este
repositorio es mostrar el análisis de detección, no un procedimiento ofensivo.*

## Marco de referencia
El ataque se mapeó mediante Centinela (Gemini) a las siguientes técnicas de
MITRE ATT&CK:
- **T1053 (Scheduled Task/Job)**: creación de una tarea programada con el
  cmdlet `Register-ScheduledTask` de PowerShell para ejecutar el payload al
  inicio del sistema.
- **T1562 (Impair Defenses)**: desactivación de Windows Defender y de los
  registros de auditoría antes de crear la tarea.

## Resultados por herramienta

| Herramienta | ¿Detectó el ataque? | Qué vio |
|---|---|---|
| **Suricata** (offline, PCAP) | Sí | Acceso por WinRM y sesión Meterpreter (230 de 510 alertas relevantes) |
| **Snort** (offline, mismo PCAP) | No | 0 % de alertas relevantes; solo ruido de pruebas de conectividad |
| **Zeek** (offline, conn.log) | No alerta, sí traza | 30 conexiones (15 del ataque): WinRM (puerto 5985) y Meterpreter (puerto 4444) |
| **Wazuh** (host) | Parcial | Detectó el login inicial y la evasión de auditoría (Defense Evasion); no vio la tarea programada por falta de telemetría |
| **Centinela (Gemini/MCP)** | — | Correlacionó host + red para reconstruir la secuencia completa del ataque |

## Hallazgo principal
Un atacante con privilegios de administrador puede desactivar la auditoría de
Windows y dejar ciego al SIEM frente al evento específico de persistencia,
aunque **la propia acción de desactivar los logs queda registrada y es
detectable**. Esto muestra que la telemetría de host y de red son
complementarias: lo que uno no ve, el otro puede revelarlo.

## Observación adicional (no concluyente)
En una ejecución posterior, más rápida que la documentada, Wazuh no llegó a
registrar ni el evento de evasión de auditoría. Esto sugiere que la velocidad
de ejecución del atacante podría afectar la capacidad del SIEM de capturar
eventos, pero no se validó de forma controlada ni se repitió el experimento.

## Mi aporte
EEjecuté el caso de persistencia (pasos 1 a 6) y realicé el análisis completo
de detección sobre este caso: Suricata y Snort (offline, PCAP), Zeek (offline,
conn.log), Wazuh (host) y la correlación con Centinela (Gemini/MCP).

## Limitaciones de esta documentación
Las máquinas virtuales del laboratorio ya no están disponibles; este
repositorio recoge el análisis y las conclusiones del informe final del curso,
no el entorno ejecutable.

## Evidencias


**Persistencia verificada tras reinicio (sesión Meterpreter automática):**

<img width="702" height="667" alt="image" src="https://github.com/user-attachments/assets/af54bfad-38f0-437f-ac2f-3735e33a4098" />


**Zeek: conexiones por puerto de destino (conn.log filtrado):**

<img width="870" height="887" alt="image" src="https://github.com/user-attachments/assets/815d297d-7e85-4309-b204-cbf68c2682df" />

**Alertas de Suricata relevantes al ataque:**

<img width="883" height="894" alt="image" src="https://github.com/user-attachments/assets/e38924a2-c436-4915-adce-fc4e0c72702d" />

**Snort sin alertas relevantes (0%):**

<img width="883" height="823" alt="image" src="https://github.com/user-attachments/assets/5547c2d6-50c3-45f1-983f-ae2dcc9aed48" />

**Wazuh: ausencia de evento de la tarea programada:**

<img width="883" height="267" alt="image" src="https://github.com/user-attachments/assets/a5224099-a1cf-4c7f-b80b-f13ed709d300" />

