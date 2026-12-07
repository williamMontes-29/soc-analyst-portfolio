labs/01-poisoned-credentials/
# Caso 01: PoisonedCredentials (CyberDefenders)

- **Categoría:** Network Forensics
- **Tácticas MITRE ATT&CK:** Credential Access, Collection
- **Herramienta:** Wireshark
- **Enlace al reto:** [CyberDefenders - PoisonedCredentials](https://cyberdefenders.org/blueteam-ctf-challenges/poisonedcredentials/)

## 1. Resumen Ejecutivo
Se analizó la captura de tráfico `PoisonedCredentials.pcap` para investigar un incidente de envenenamiento de resolución de nombres locales (**LLMNR/NBT-NS Poisoning**) seguido de captura y reutilización de credenciales **NTLMv2/SMB** dentro de la red corporativa `cybercactus.local`.
![Evidencia de Wireshark](image001.jpg)

## 2. Metodología y Hallazgos Técnicos

### Q1. Consulta con error tipográfico
- **Hallazgo:** `fileshaare`
- **Evidencia:** Mediante el filtro `llmnr and ip.src == 192.168.232.162`, se detectó que el host `192.168.232.162` envió consultas multicast a `224.0.0.252` buscando el recurso mal escrito `fileshaare` (en lugar de `fileshare`).
![Evidencia de Wireshark](image002.jpg)

### Q2. Dirección IP de la máquina maliciosa (Rogue Machine)
- **Hallazgo:** `192.168.232.215`
- **Evidencia:** Al filtrar por `llmnr`, se observó que `192.168.232.215` respondió mediante paquetes `Standard query response` suplantando el nombre solicitado.
![Evidencia de Wireshark](image006.jpg)

### Q3. Segunda máquina afectada por respuestas envenenadas
- **Hallazgo:** `192.168.232.176`
- **Evidencia:** En el tráfico `LLMNR` y `SMB2` se identificó que `192.168.232.176` también recibió respuestas envenenadas y posteriormente fue objetivo de conexiones SMB desde el equipo atacante.
![Evidencia de Wireshark](image008.jpg)

### Q4. Cuenta de usuario comprometida
- **Hallazgo:** `janesmith`
- **Evidencia:** Filtrando por `smb2` / `ntlmssp`, en el paquete **242** (`Session Setup Request, NTLMSSP_AUTH`) se identificó la autenticación bajo el dominio y usuario `cybercactus.local\janesmith`.
![Evidencia de Wireshark](image0010.jpg)
### Q5. Hostname de la máquina accedida vía SMB
- **Hallazgo:** `AccountingPC`
- **Evidencia:** En el paquete **241** (`Session Setup Response, NTLMSSP_CHALLENGE`), dentro del campo `Target Info` (`NetBIOS computer name` / `DNS computer name`), se confirmó que la IP `192.168.232.176` corresponde al equipo `AccountingPC.cybercactus.local`.

## 3. Recomendaciones de Mitigación (Blue Team)
1. **Deshabilitar LLMNR y NetBIOS sobre TCP/IP** mediante políticas de grupo (GPO) si no son estrictamente necesarios en la red.
2. **Habilitar SMB Signing** de forma obligatoria en servidores y estaciones de trabajo para prevenir ataques de retransmisión (*SMB Relay*).
3. **Configurar reglas de detección en SIEM/IDS** para alertar ante múltiples respuestas LLMNR/NBNS provenientes de un mismo host interno o intentos de autenticación NTLM anómalos.
