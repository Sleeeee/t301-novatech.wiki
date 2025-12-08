# Diagramme de flux – Projet Novatech

## VLAN et flux principaux

---

### 1) VLAN IT

- Accès au Jump Serveur  
  - SSH : 22/TCP  
  - RDP : 3389/TCP  

- DNS interne  
  - DNS : 53/UDP,TCP  

- Proxy (accès Internet)  
  - HTTP : 80/TCP  
  - HTTPS : 443/TCP  

- Reverse Proxy (publication de services internes)  
  - HTTP : 80/TCP  
  - HTTPS : 443/TCP  

- Active Directory / Services d’authentification  
  - Kerberos : 88/TCP,UDP  
  - RPC mapper : 135/TCP  
  - LDAP : 389/TCP,UDP  
  - LDAPS : 636/TCP  
  - SMB/Netlogon : 445/TCP  

- VPN site-to-site  
  - OpenVPN : 1194/UDP (défaut) ou 443/TCP (alternatif)  

- ERP / Applications internes  
  - Accès aux serveurs applicatifs / ERP : HTTPS 443/TCP  

---

### 2) VLAN Prod

- Serveurs applicatifs / ERP accessibles depuis IT, Logistique, R&D  
  - HTTPS : 443/TCP  

- Base de données de prod (PostgreSQL)  
  - Accessible uniquement depuis les serveurs applicatifs (VLAN Prod/IT)  
  - PostgreSQL : 5432/TCP  

- Flux vers VLAN Assemblage  
  - Flux initiés uniquement depuis Prod vers Assemblage  
  - Ports applicatifs industriels (ex. TCP 443 ou ports dédiés, selon l’application industrielle)  

---

### 3) VLAN R&D

- Accès aux machines / VMs contenant du code sensible  
  - HTTPS : 443/TCP  

- VPN client-to-site (accès distant sécurisé pour R&D)  
  - OpenVPN : 1194/UDP (défaut) ou 443/TCP (alternatif)  

---

### 4) VLAN Logistique

- Accès ERP (interface web)  
  - HTTPS : 443/TCP vers les serveurs applicatifs (VLAN Prod/IT)  

- VPN client-to-site (si nécessaire pour les utilisateurs logistiques)  
  - OpenVPN : 1194/UDP (défaut) ou 443/TCP (alternatif)  

---

### 5) VLAN Assemblage

- Aucun flux initié depuis Assemblage vers les autres VLAN  
- Flux autorisés uniquement si initiés depuis VLAN Prod vers VLAN Assemblage  
  - Ports applicatifs industriels spécifiques (à préciser selon l’outil : ex: TCP 443 ou ports propriétaires)  

---

### 6) VLAN Alarmes

- VLAN isolé  
  - Pas de flux direct vers les autres VLAN utilisateurs  
  - Éventuellement : remontée d’alertes vers un serveur de supervision  
    - SNMP : 161/UDP  
    - Syslog : 514/UDP  
    - HTTPS : 443/TCP (console de supervision éventuelle)  

---

### 7) VLAN Caméras

- Caméras IP → NVR / serveur d’enregistrement  
  - RTSP : 554/TCP,UDP (flux vidéo)  
  - HTTP/HTTPS : 80/443/TCP (web d’admin / flux selon modèle)  

- Accès d’administration depuis VLAN IT / Admin  
  - HTTPS : 443/TCP vers NVR / caméras  

---

### 8) VLAN Printers

- Impression réseau depuis VLAN IT / Prod / Logistique / R&D  
  - RAW printing : 9100/TCP  
  - IPP : 631/TCP  
  - SMB : 445/TCP  

---

### 9) VLAN Admin / Management (MG)

- Administration des équipements
  - SSH : 22/TCP  
  - HTTPS (GUI des équipements) : 443/TCP  
  - SNMP : 161/UDP (supervision)  
  - Syslog : 514/UDP (collecte de logs centralisée)  

- Accès restreint  
  - Uniquement depuis des postes d’administration dédiés (VLAN IT/Admin)
