# Rapport — Partie Conception IBN et architecture réseau
Auteure : Meriem Jamili — Brouillon v0.1 (à relire et adapter)

## 1. Contexte
L'administration d'un réseau de plusieurs équipements impose de répéter des opérations de
configuration sur chaque routeur. Ces interventions manuelles sont longues, source d'erreurs et
rendent le suivi des changements difficile. Ce projet propose un prototype pédagogique qui
formalise une configuration cible, l'applique automatiquement, conserve son historique et
détecte les écarts entre l'état attendu et l'état observé.

## 2. Problématique
Comment exprimer une configuration réseau cible, la déployer de manière cohérente sur plusieurs
équipements Cisco, conserver un historique des configurations et détecter les modifications
non prévues ?

## 3. Principe de l'Intent-Based Networking (IBN)
L'IBN consiste à décrire ce que le réseau doit être (l'intention) plutôt que la suite de
commandes pour y parvenir. Un système traduit ensuite l'intention en configurations, les
active, puis vérifie en continu que l'état réel correspond à l'intention.

| Fonction IBN | Mise en œuvre dans le projet |
|---|---|
| Expression de l'intention | Document de configuration cible et fichier de variables YAML (`group_vars/all.yml`) |
| Traduction | Playbooks Ansible (Marwa El Faiz) |
| Activation | Exécution des Playbooks sur les routeurs |
| Assurance | Collecte des configurations, comparaison et rapport CONFORME / DÉRIVE (Douae Tijani) |

Limite assumée : le prototype illustre certains principes de l'IBN. Il ne constitue pas une
plateforme IBN industrielle et n'utilise pas d'intelligence artificielle ; l'intention est
traduite en paramètres et règles explicites.

## 4. Architecture proposée
- Nœud de contrôle Linux/Ubuntu exécutant Ansible.
- Trois routeurs Cisco (simulés ou physiques) : R1, R2, R3.
- Dépôt Git pour versionner les fichiers et les sauvegardes de configuration.
- Mécanisme de comparaison entre configuration cible et configuration collectée.

Précision : Git ne surveille pas directement les routeurs. Il versionne les fichiers qui lui
sont fournis. La collecte est donc réalisée par Ansible avant la comparaison.

Flux logique : définition de la cible, lecture de l'inventaire et des variables par Ansible,
connexion aux équipements et application des paramètres, collecte de l'état, comparaison avec
la référence, enregistrement dans Git, présentation du résultat de conformité.

## 5. Topologie et plan d'adressage
Voir `docs/topologie.png` et `docs/intention.md`.

## 6. Paramètres surveillés et règles de conformité
Trois paramètres sont surveillés : nom d'équipement, adresses IP des interfaces de données,
routes statiques. Une différence sur l'un d'eux est signalée DÉRIVE avec l'équipement, la
valeur attendue et la valeur observée.

## 7. Limites
Maquette de démonstration en environnement isolé ; nombre d'équipements limité ; commandes et
modules dépendants du modèle et de la version d'IOS ; pas de remédiation automatique.
