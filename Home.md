Welcome to the ansible-pull-configuser wiki!


# Folder structure for ansible pull

```python
ansible-pull-project/
├── inventory.yml
├── site.yml
├── roles/
│   ├── my_role/
│   │   ├── tasks/
│   │   │   ├── main.yml
│   │   ├── handlers/
│   │   │   ├── main.yml
│   │   ├── templates/
│   │   ├── files/
│   │   ├── vars/
│   │   │   ├── main.yml
│   │   ├── defaults/
│   │   │   ├── main.yml
│   │   ├── meta/
│   │   │   ├── main.yml
│   │   ├── README.md
```

## Command to create role
```shell
ansible-galaxy init roles/my_role
```

## Site map sample yaml

```yaml
- hosts: localhost
  roles:
    - my_role
```

## Ansible pull command with github

```shell
ansible-pull -U https://github.com/your-repo/ansible-pull-project.git -C site.yml
```

## How to pull this project

```shell
ansible-pull -U https://github.com/hemanth22/ansible-pull-configuser.git
```