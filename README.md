# IBN Network Automation

Prototype de réseau piloté par l'intention (IBN) : une configuration cible est
appliquée sur plusieurs équipements Cisco avec Ansible, les configurations sont
sauvegardées et versionnées avec Git, et les dérives par rapport à la référence
sont détectées.

## Équipe
- Meriem Jamili : conception IBN, topologie, plan d'adressage
- Marwa El Faiz : automatisation Ansible
- Douae Tijani : Git, sauvegardes, détection de dérive

## Structure
- `inventory/` : inventaire Ansible et variables
- `playbooks/` : playbooks de configuration, collecte et vérification
- `backups/` : configurations collectées
- `scripts/` : comparaison et rapport de dérive
- `docs/` : cahier des charges, schémas, guides
