# Document de configuration cible (intention) — Projet IBN GI2

Version : 0.1 — Auteure : Meriem Jamili — Statut : à valider avec l'encadrante

## 1. Intention
Tous les routeurs du réseau doivent avoir un nom normalisé, les adresses IP du plan
d'adressage sur leurs interfaces, et les routes statiques permettant la communication
entre tous les réseaux. Tout écart par rapport à cette référence est une dérive.

## 2. Topologie
```
 LAN1 192.168.10.0/24                                  LAN3 192.168.30.0/24
        |                                                     |
      [ R1 ] --10.0.12.0/30-- [ R2 ] --10.0.23.0/30-- [ R3 ]
                                 |
                       LAN2 192.168.20.0/24

 Réseau de gestion 192.168.100.0/24 : nœud Ansible (.10), R1 (.11), R2 (.12), R3 (.13)
```

## 3. Plan d'adressage
| Équipement | Interface | Adresse IP | Rôle |
|---|---|---|---|
| R1 | Gi0/0 | 10.0.12.1/30 | Lien vers R2 |
| R1 | Gi0/1 | 192.168.10.1/24 | LAN1 |
| R1 | Gi0/2 | 192.168.100.11/24 | Gestion |
| R2 | Gi0/0 | 10.0.12.2/30 | Lien vers R1 |
| R2 | Gi0/1 | 10.0.23.1/30 | Lien vers R3 |
| R2 | Gi0/2 | 192.168.20.1/24 | LAN2 |
| R2 | Gi0/3 | 192.168.100.12/24 | Gestion |
| R3 | Gi0/0 | 10.0.23.2/30 | Lien vers R2 |
| R3 | Gi0/1 | 192.168.30.1/24 | LAN3 |
| R3 | Gi0/2 | 192.168.100.13/24 | Gestion |
| Nœud Ansible | eth0 | 192.168.100.10/24 | Poste de contrôle |

## 4. Paramètres surveillés
hostname ; adresse IP et masque des interfaces de données ; routes statiques.
Les interfaces de gestion ne sont pas surveillées (elles portent l'accès Ansible).

## 5. Règles de conformité
- R-01 : le hostname est égal à la valeur de référence.
- R-02 : chaque interface listée porte l'IP et le masque attendus.
- R-03 : chaque route statique listée est présente avec le bon next-hop.
- R-04 : toute différence est signalée DÉRIVE avec : équipement, paramètre, valeur attendue, valeur observée.

## 6. Dérive de démonstration (scénario)
Sur R2, changer l'IP de Gi0/2 (192.168.20.1 -> 192.168.20.254) ou supprimer la route vers 192.168.30.0/24.
Résultat attendu : R1 et R3 CONFORME, R2 DÉRIVE avec le paramètre concerné.

## 7. Interfaces avec les autres membres
- Marwa : lit `group_vars/all.yml` (variables) et `lab/day0/` (état de départ des routeurs).
- Douae : utilise `group_vars/all.yml` comme référence de comparaison.
