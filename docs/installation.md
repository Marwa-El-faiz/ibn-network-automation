# Guide d'installation du nœud de contrôle (Ansible)

Auteure : Marwa El Faiz

## 1. Environnement et versions

| Outil | Version |
|---|---|
| Système | Ubuntu 24.04.4 LTS (VM VirtualBox) |
| Python | 3.12.3 |
| OpenSSH | 9.6 |
| Git | 2.43.0 |
| Ansible (core) | 2.21.6 |
| ansible-lint | 26.11.0 |
| Collection cisco.ios | 11.6.0 |
| Collection ansible.netcommon | 8.7.1 |
| VS Code | 1.147.0 |

## 2. Installation

    sudo apt update
    sudo apt install -y git python3 python3-venv python3-pip openssh-client
    python3 -m venv ~/venv-ansible
    source ~/venv-ansible/bin/activate
    pip install --upgrade pip
    pip install ansible paramiko ansible-lint
    ansible --version

Les collections cisco.ios et ansible.netcommon sont fournies avec le paquet ansible.
Vérification :

    ansible-galaxy collection list | grep -E "cisco.ios|ansible.netcommon"

## 3. Dépôt Git

    git config --global user.name "Prénom Nom"
    git config --global user.email "email@exemple.com"
    git config --global init.defaultBranch main
    git config --global core.autocrlf input
    ssh-keygen -t ed25519 -C "email@exemple.com"
    git clone git@github.com:Marwa-El-faiz/ibn-network-automation.git

La clé publique (id_ed25519.pub) est ajoutée dans GitHub (Settings, SSH and GPG keys).

## 4. Secrets

Le mot de passe du compte ansible est stocké dans inventory/group_vars/cisco/vault.yml,
chiffré avec Ansible Vault. Le fichier .vault_pass n'est jamais commité (il est dans .gitignore).

## 5. Utilisation

Chaque nouvelle session de terminal :

    cd ~/ibn-network-automation
    source ~/venv-ansible/bin/activate

Playbooks (dossier playbooks/) :

| Playbook | Rôle |
|---|---|
| ping.yml | Tester la connexion et lire la version IOS |
| configure.yml | Appliquer hostname, IP des interfaces et routes statiques |
| collect.yml | Sauvegarder les configurations dans backups/ |
| verify.yml | Vérifier la conformité avec l'intention (group_vars/all.yml) |

Validation sans routeur :

    ansible-playbook playbooks/<nom>.yml --syntax-check
    ansible-lint playbooks/<nom>.yml

Exécution sur les routeurs :

    ansible-playbook playbooks/<nom>.yml
