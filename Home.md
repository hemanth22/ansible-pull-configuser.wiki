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
```
ansible-galaxy init roles/my_role
```

## Site map sample yaml

```
- hosts: localhost
  roles:
    - my_role
```