# 🌌 Linux Access Control Lab – User and Group Management

A hands-on Linux administration project focused on user management, group configuration, filesystem permissions, and access control.

## 📌 Project Overview

This project simulates the administration of a classified information system inspired by the Star Wars universe.

The challenge consists of creating user accounts, organizing groups, managing directory structures, and configuring access permissions according to each user's role and security clearance.

Using Linux command-line tools, the project explores how user identities, group memberships, and Unix permissions work together to protect sensitive information.

## 🎯 Objectives

- Create and manage Linux users and groups.
- Configure home directories and login shells.
- Create and organize filesystem structures.
- Apply ownership and permissions recursively.
- Test access restrictions using different user accounts.
- Prevent unauthorized users from accessing protected directories.

## ⚙️ Lab Environment

### User Accounts and Groups

Seven user accounts were created and assigned to five groups according to their roles.

| Username | Groups | Login Shell |
|---|---|---|
| `mestre_yoda` | lideres, mestres | `/usr/bin/bash` |
| `mace_windu` | lideres, mestres | `/usr/bin/bash` |
| `qui_gon_jinn` | mestres, jedi | `/usr/bin/bash` |
| `obi_wan_kenobi` | jedi | `/usr/bin/bash` |
| `luke_skywalker` | padawan | `/usr/bin/bash` |
| `grogu_baby_yoda` | padawan | `/usr/sbin/nologin` |
| `darth_maul` | lorde_sith | `/usr/bin/bash` |

Groups created:

- `lideres`
- `mestres`
- `jedi`
- `padawan`
- `lorde_sith`

## 🧭 Implementation

### Objective 1 – User and Group Management

Linux accounts and groups were created using `useradd` and `groupadd`.

User properties were configured through command options:

- `-c`: Defines the user's full name.
- `-m`: Creates the home directory.
- `-d`: Specifies the home directory path.
- `-s`: Defines the login shell.
- `-G`: Assigns supplementary groups.

**Example:**

```bash
sudo useradd -c "Mestre Yoda" \
-m -d /home/mestre_yoda \
-s /usr/bin/bash \
-G lideres,mestres mestre_yoda
```

Grogu's account was configured with `/usr/sbin/nologin` to prevent normal interactive shell access.

**Verification:**

```bash
getent passwd
getent group
id mestre_yoda
```

### Objective 2 – Directory and File Management

A directory hierarchy was created under `/home/users/ordem-jedi/`, containing four subdirectories and their respective text files and shell scripts.

**Directory structure:**

```text
ordem-jedi/
├── licoes/
│   ├── 7_erros_mais_cometidos_pelos_jedis.txt
│   ├── com_yoda_aprender_voce_deve.txt
│   └── dica_do_yoda.sh
├── manuais/
│   ├── fragmentos_biblia_jedi.txt
│   └── sistema_biblioteca.sh
├── missoes/
│   ├── Coruscant.txt
│   ├── Tatooine.txt
│   ├── Dagobah.txt
│   └── mensagem_jedi.sh
├── segredos/
│   ├── Estrela_da_Morte.txt
│   └── holograma_para_obi_wan.sh
├── melhores_bares_da_galaxia.txt
└── banda_alienigena.sh
```

Files were created using `touch`, edited with `nano`, and shell scripts were granted execution permissions using `chmod +x`.

**Verification:**

```bash
tree /home/users/ordem-jedi
```

### Objective 3 – Ownership and Permission Management

Directory ownership, group associations, and access permissions were configured recursively using `chown`, `chgrp`, and `chmod`.

**Ownership and group configuration:**

| Directory | Owner | Group |
|---|---|---|
| `ordem-jedi/` | `mestre_yoda` | `jedi` |
| `licoes/` | `mestre_yoda` | `padawan` |
| `manuais/` | `mace_windu` | `mestres` |
| `missoes/` | `obi_wan_kenobi` | `jedi` |
| `segredos/` | `mestre_yoda` | `mestres` |

**Permission configuration:**

| Directory | Owner | Group | Others | Mode |
|---|---|---|---|:---:|
| `licoes/` | `rw-` | `r-x` | `r--` | 654 |
| `manuais/` | `rwx` | `r-x` | `r--` | 754 |
| `missoes/` | `-w-` | `r-x` | `---` | 250 |
| `segredos/` | `rwx` | `r--` | `---` | 740 |
| `ordem-jedi/` | `r--` | `rwx` | `r--` | 474 |

**Example:**

```bash
sudo chown -R mestre_yoda /home/users/ordem-jedi
sudo chgrp -R jedi /home/users/ordem-jedi
sudo chmod -R 474 /home/users/ordem-jedi
```

The access tests demonstrated an important Linux security concept: **execute permission (`x`) is required to traverse directories**.

Even when users have permissions on a subdirectory, they cannot access it if an ancestor directory does not allow traversal.

**Verification:**

```bash
ls -ld /home/users/ordem-jedi
ls -l /home/users/ordem-jedi
namei -l /home/users/ordem-jedi/segredos
```

### Objective 4 – Preventing Unauthorized Access

The final challenge was to prevent Darth Maul, a member of the `lorde_sith` group, from navigating through the protected directory hierarchy.

The main directory was configured with permission mode `474`, granting execute permission only to members of the `jedi` group.

Since Darth Maul does not belong to that group, he falls under the `others` permission category and cannot traverse the main directory.

An additional security measure would be to restrict his interactive shell:

```bash
sudo usermod -s /usr/sbin/nologin darth_maul
```

*Note: This additional command is a suggested hardening measure, not an action documented as executed in the original report.*

## 🛠️ Technologies and Commands

**Environment:** Linux, Bash, and command-line administration.

| Command | Purpose |
|---|---|
| `useradd` / `usermod` | Create and modify user accounts. |
| `groupadd` | Create groups. |
| `passwd` | Manage user passwords. |
| `id` / `getent` | Inspect users and groups. |
| `mkdir` / `touch` | Create directories and files. |
| `nano` | Edit file contents. |
| `chown` / `chgrp` | Manage ownership and groups. |
| `chmod` | Configure permissions. |
| `ls -l` / `tree` | Inspect files and directory structures. |
| `namei` | Inspect permissions along a filesystem path. |

## 📚 Key Concepts Learned

- **Identity and Access Management (IAM):** User and group administration.
- **Principle of Least Privilege:** Restricting access according to user responsibilities.
- **Unix Permissions:** Understanding read, write, and execute permissions.
- **Filesystem Security:** Protecting directories through ownership and permissions.
- **Access Control:** Understanding how Linux evaluates user and group permissions.
- **Shell Restrictions:** Limiting interactive access to system accounts.

## 👤 Contributor

**Gabrielly da Silva Pereira**

## 🎓 Academic Context

Developed as part of a university practical assignment focused on Linux system administration and access control.

Through a fictional galactic scenario, the project demonstrates how Linux commands can be used to manage identities, organize resources, and protect sensitive information against unauthorized access.

---

**In a galaxy where information is power, access control is the first line of defense.** 🌌🔐
