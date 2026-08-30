# Respuesta Activa en Wazuh: Mitigación Automatizada de Amenazas en Windows

## Resumen Ejecutivo
Este proyecto demuestra la implementación y validación de un mecanismo de **Respuesta Activa (Active Response)** automatizado utilizando el SIEM **Wazuh** para detectar y mitigar ataques de fuerza bruta sobre SMB/RDP en un host con Windows 10. Al detectar múltiples intentos fallidos de autenticación (Evento ID 4625), el Manager de Wazuh dispara una respuesta automática mediante `netsh.exe` para bloquear la dirección IP del atacante a nivel de firewall del sistema operativo durante un tiempo determinado.

---

## Infraestructura y Entorno
* **SIEM / Manager:** Wazuh Manager 4.x desplegado en Docker (`single-node-wazuh.manager-1`) sobre Kali Linux.
* **Objetivo / Agente:** Windows 10 Enterprise (`192.168.1.37`) ejecutando el Agente de Wazuh.
* **Host Atacante:** Kali Linux (`192.168.1.36`).

---

## Implementación Técnica

### 1. Configuración del SIEM (`ossec.conf`)
La respuesta automatizada se define en el archivo de configuración global del Manager (`/var/ossec/etc/ossec.conf`). Este vincula las reglas desencadenantes con el binario de ejecución del firewall nativo de Windows (`netsh`).

```xml
<ossec_config>
  <active-response>
    <command>netsh</command>
    <location>defined-agent</location>
    <agent_id>002</agent_id>
    <rules_id>60109,60122</rules_id>
    <timeout>60</timeout>
  </active-response>
</ossec_config>
Reglas Objetivo: 60109 y 60122 (Fallos de inicio de sesión / Múltiples intentos fallidos mediante Event Log de Windows).

Módulo de Ejecución: netsh (invoca a netsh.exe ubicado en C:\Program Files (x86)\ossec-agent\active-response\bin\netsh.exe).

Duración del Bloqueo: 60 segundos (timeout).
Fase de Simulación del Ataque y Validación
Paso 1: Prueba de Ejecución Manual (Validación del Binario Local)
Antes de activar el flujo automático, se probó el binario localmente en el host objetivo mediante PowerShell para verificar la creación de reglas en el firewall:
PowerShell
cd C:\Progr*\ossec-agent\active-response\bin
.\netsh.exe add - 192.168.1.36 0000 60109
Verificación:
PowerShell
Get-NetFirewallRule -DisplayName "*Wazuh*" | Select-Object DisplayName, Enabled, Action
Paso 2: Generación Automatizada de la Amenaza
Desde el equipo atacante (Kali Linux), se lanzó una secuencia rápida de intentos de autenticación SMB para forzar la generación del evento 4625 en el equipo objetivo:
for i in {1..10}; do smbclient -L //192.168.1.37 -U usuario%clave_invalida; done
Paso 3: Verificación de la Mitigación
Inmediatamente después del ataque, se comprobó la accesibilidad del puerto desde Kali utilizando netcat:
nc -zv 192.168.1.37 445
Resultado:
WIN10-CLI01 [192.168.1.37] 445 (microsoft-ds) : Connection timed out
Conclusión:
El estado Connection timed out confirma que la Respuesta Activa estableció automáticamente una regla de bloqueo entrante en el Firewall de Windows para la IP 192.168.1.36, mitigando el ataque con éxito.
Conclusiones Clave
Cambio de Binarios en Windows: Las versiones modernas del agente de Wazuh (4.x) utilizan ejecutable nativos .exe (netsh.exe, route-null.exe) en lugar de los antiguos scripts .cmd.

Respuesta Automatizada ante Incidentes: Reduce drásticamente el Tiempo de Remediación (TTR) de horas a segundos al automatizar la mitigación en el firewall tras la correlación de eventos por el SIEM.
