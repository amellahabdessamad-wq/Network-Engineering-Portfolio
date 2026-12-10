# Secure Banking Network Infrastructure

**Projet de conception, déploiement et sécurisation d'une infrastructure réseau bancaire multi-sites**  
Environnement de simulation : **Cisco Packet Tracer**

## 1. Présentation
Maquette pédagogique reliant un siège bancaire à trois agences situées à Tanger, Salé et Rabat. Le projet met en œuvre la segmentation VLAN, le routage OSPF dans un WAN simulé, des tunnels VPN IPsec site-à-site, une DMZ, des ACL IOS et des mécanismes de sécurité de commutation.

> **Périmètre :** simulation académique. Ce projet ne constitue pas une architecture bancaire de production.

## 2. Architecture
- **Agences :** Tanger (R-BR1, SW-BR1), Salé (R-BR2, SW-BR2), Rabat (R-BR3, SW-BR3).
- **WAN simulé :** ISP-PE-TANGER, ISP-PE-SALE, ISP-PE-RABAT, ISP-P-CORE, ISP-PE-HQ.
- **Siège :** R-HQ, SW-OUTSIDE, SW-INSIDE, SW-CORE, SW-DMZ.
- **Serveurs :** SRV-WEB, SRV-APP, SRV-DB.

Le schéma éditable est disponible dans [03_Topology/Topology_SecureBank.mmd](03_Topology/Topology_SecureBank.mmd).

## 3. Plan VLAN des agences
| Agence | VLAN 10 – STAFF | VLAN 20 – ATM | VLAN 30 – GUEST | VLAN 99 – MANAGEMENT |
|---|---|---|---|---|
| Tanger | 10.20.10.0/24 | 10.20.20.0/24 | 10.20.30.0/24 | 10.20.99.0/24 |
| Salé | 10.30.10.0/24 | 10.30.20.0/24 | 10.30.30.0/24 | 10.30.99.0/24 |
| Rabat | 10.40.10.0/24 | 10.40.20.0/24 | 10.40.30.0/24 | 10.40.99.0/24 |

## 4. Centre de données
| Zone | VLAN | Réseau | Adresse |
|---|---:|---|---|
| DMZ | 10 | 10.10.10.0/24 | SVI 10.10.10.254 ; SRV-WEB 10.10.10.10 |
| APPLICATION | 20 | 10.10.20.0/24 | SVI 10.10.20.1 ; SRV-APP 10.10.20.10 |
| DATABASE | 30 | 10.10.30.0/24 | SVI 10.10.30.1 ; SRV-DB 10.10.30.10 |
| MANAGEMENT | 99 | 10.10.99.0/24 | SVI 10.10.99.1 |
| HQ-TRANSIT | 100 | 10.10.1.0/24 | R-HQ 10.10.1.1 ; SW-CORE 10.10.1.2 |

## 5. Technologies
- VLAN, trunking et routage inter-VLAN
- OSPF Area 0 dans le WAN simulé
- VPN IPsec site-à-site
- ACL étendues IOS
- DHCP Snooping, Port Security et SSH v2
- Services HTTP/HTTPS de Packet Tracer

## 6. Résultats et preuves
- Le navigateur de TNG-STAFF-PC01 affiche https://10.10.10.10 et le portail SecureBank.
- show crypto isakmp sa affiche les peers 10.255.1.1, 10.255.2.1 et 10.255.3.1 en QM_IDLE / ACTIVE.
- Les captures show crypto ipsec sa montrent des compteurs non nuls pour les trois peers. Certaines SA affichent des receive errors (20 pour une SA Tanger et 12 pour Salé). Les compteurs sont propres à des SA/sélecteurs distincts; les captures ne permettent pas de conclure que tous les tunnels sont sans erreur.
- Sur SW-BR1, DHCP Snooping est activé sur les VLAN 10, 20, 30 et 99; six bindings sont visibles; SSH v2 est actif.
- Sur SW-BR1, Port Security est affiché sur Fa0/1, Fa0/2, Fa0/3, Fa0/4 et Fa0/7, avec une adresse MAC sécurisée par port et zéro violation au moment de la capture.

## 7. Limites
Les ACL IOS sont stateless; established ne remplace pas un pare-feu stateful. Le serveur Packet Tracer observé ne proposait pas de service MySQL/Database : une session réelle TCP/3306 n'a pas été validée. Le portail Web est démonstratif et ne fournit ni authentification bancaire réelle ni transactions. Les captures de sécurité détaillées concernent SW-BR1; elles ne constituent pas une nouvelle vérification visuelle de SW-BR2 et SW-BR3.

## 8. Organisation
- 01_Packet_Tracer/ : fichier de simulation, après vérification et suppression des identifiants.
- 02_Documentation/ : rapport technique.
- 03_Topology/ : diagramme éditable.
- 04_Screenshots/ : preuves de configuration et de tests.
- 05_Configurations/ : extraits expurgés.
- 06_Test_Results/ : résultats et limites des tests.

## 9. Sécurité avant publication
Le fichier Packet Tracer contenant des identifiants de connexion n'est pas inclus dans ce premier dépôt. Il sera ajouté après suppression/remplacement des mots de passe et vérification de la version finale. Ne jamais publier de mots de passe, clés pré-partagées IPsec ou secrets.
