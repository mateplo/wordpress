wordpress
=========

Rôle Ansible qui déploie une stack **LAMP** (Apache, MariaDB, PHP) et installe
**WordPress** sur **Ubuntu** et **Rocky Linux**. Conversion idempotente et
variabilisée du script `Install_wordpress.sh` fourni dans le lab.

Requirements
------------

- Ansible `>= 2.9`.
- Cibles Ubuntu (Debian family) ou Rocky Linux (RedHat family).
- Connexion root (ou `become: true`) sur les hôtes cibles.
- Collection **`community.mysql`** (déclarée dans `meta/requirements.yml`).
  Installée automatiquement avec le rôle :

  ```bash
  ansible-galaxy install mateplo.wordpress
  ansible-galaxy install -r ~/.ansible/roles/<user>.wordpress/meta/requirements.yml
  ```

- Le paquet `python3-pymysql` (Ubuntu) ou `python3-PyMySQL` (Rocky) est installé
  automatiquement par le rôle sur les cibles — pas d'action requise côté
  utilisateur.

Role Variables
--------------

Toutes les variables sont définies dans `defaults/main.yml` et peuvent être
surchargées depuis le playbook appelant.


Dependencies
------------

Collections Ansible requises par le rôle wordpress.
Installation :
ansible-galaxy install -r meta/requirements.yml

Example Playbook
----------------

Déploiement avec les valeurs par défaut :

```yaml
---
- name: Deploy WordPress
  hosts: all
  become: true
  roles:
    - wordpress
```

Déploiement avec surcharge :

```yaml
---
- name: Deploy WordPress
  hosts: all
  become: true
  roles:
    - role: wordpress
      vars:
        wordpress_db_name: monblog
        wordpress_db_user: blog_user
        wordpress_db_password: "S3cret!"
        wordpress_install_dir: /var/www/monblog
```

Exécution :

```bash
ansible-playbook playbooks/wordpress-install.yml
```

License
-------

MIT

Author Information
------------------

mateplo — créé dans le cadre du lab Ansible `ftutorials/ansible`.
