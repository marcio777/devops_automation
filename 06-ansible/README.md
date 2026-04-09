## Organização dos Labs Ansible – Estrutura Unificada

### Objetivo:

Consolidar todos os labs de Ansible em uma estrutura única dentro do diretório `~/ansible-lab/`, utilizando um único inventário e subpastas opcionais para organização dos playbooks.

---

### Estrutura de Diretório Sugerida:

```bash
~/ansible-lab/
├── hosts                    # Inventário único
├── playbooks/              # Playbooks organizados por lab
│   ├── setup-basico.yaml
│   └── outros futuros...
```

---

## Lab Ansible 01 – Criando as VMs no Azure

### Objetivo:

Criar duas VMs Ubuntu 20.04 no Azure para servir de controller e target para automação com Ansible

---

### Etapas:

#### 1. Criar Resource Group

```bash
az group create \
  --name ansible-lab-rg \
  --location eastus
```

---

#### 2. Criar a VM controller

```bash
az vm create \
  --name ansible-controller \
  --resource-group ansible-lab-rg \
  --image Canonical:0001-com-ubuntu-server-focal:20_04-lts-gen2:latest \
  --admin-username azureuser \
  --admin-password 'SenhaForte123!@#' \
  --authentication-type password \
  --public-ip-sku Basic
```

---

#### 3. Criar a VM target

```bash
az vm create \
  --name ansible-target \
  --resource-group ansible-lab-rg \
  --image Canonical:0001-com-ubuntu-server-focal:20_04-lts-gen2:latest \
  --admin-username azureuser \
  --admin-password 'SenhaForte123!@#' \
  --authentication-type password \
  --public-ip-sku Basic
```

---

#### 4. Abrir a porta 22 (SSH) nas duas VMs

```bash
az vm open-port --resource-group ansible-lab-rg --name ansible-controller --port 22
az vm open-port --resource-group ansible-lab-rg --name ansible-target --port 22
```

---

#### (Opcional) Expor porta de aplicação (ex: 8081)

```bash
az network nsg rule create \
  --resource-group ansible-lab-rg \
  --nsg-name ansible-targetNSG \
  --name Allow-8081 \
  --priority 1002 \
  --access Allow \
  --protocol Tcp \
  --direction Inbound \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 8081
```

---

### Resultado esperado:

* Duas VMs criadas no Azure (controller e target)
* Acesso SSH liberado nas duas máquinas
* Ambiente pronto para instalação e testes com Ansible

---

## Lab Ansible 02 – Instalar Ansible e testar conexão

### Objetivo:

Instalar o Ansible e sshpass na controller, configurar o inventário e testar a conexão com a target

---

### Etapas:

#### 1. Conectar na VM controller e organizar estrutura

```bash
az vm list-ip-addresses \
  --resource-group ansible-lab-rg \
  --name ansible-controller \
  --query "[].virtualMachine.network.publicIpAddresses[].ipAddress" \
  -o tsv

az vm list-ip-addresses \
  --resource-group ansible-lab-rg \
  --name ansible-target \
  --query "[].virtualMachine.network.publicIpAddresses[].ipAddress" \
  -o tsv

ssh azureuser@<IP_DA_CONTROLLER>
mkdir -p ~/ansible-lab/playbooks
cd ~/ansible-lab
```

---

#### 2. Instalar dependências

```bash
sudo apt update
sudo apt install -y ansible sshpass
```

---

#### 3. Exportar variável de ambiente temporária

```bash
export ANSIBLE_HOST_KEY_CHECKING=False
```

> Essa variável desativa a checagem da chave SSH
> Validade: apenas na sessão atual

---

#### 4. Criar o arquivo de inventário

```bash
vi ~/ansible-lab/hosts
```

Conteúdo:

```ini
[targets]
vmtarget ansible_host=<IP_DA_TARGET> ansible_user=azureuser ansible_password="SenhaForte123!@#" ansible_python_interpreter=/usr/bin/python3
```

---

#### 5. Testar conexão com módulo ping

```bash
ansible -i hosts targets -m ping
```

---

### Resultado esperado:

* Conexão bem-sucedida com a target
* Resposta `pong` do Ansible

---

## Lab Ansible 03 – Criando e executando seu primeiro playbook

### Objetivo:

Criar um playbook para atualizar pacotes e instalar utilitários na máquina target

---

### Etapas:

#### 1. Criar arquivo do playbook

```bash
cd ~/ansible-lab/playbooks
vi setup-basico.yaml
```

Conteúdo:

```yaml
---
- name: Configurar VM com pacotes básicos
  hosts: targets
  become: true

  tasks:
    - name: Atualizar lista de pacotes
      apt:
        update_cache: yes

    - name: Instalar pacotes úteis
      apt:
        name:
          - htop
          - curl
          - git
        state: present
```

---

#### 2. Verificar variável de ambiente

```bash
export ANSIBLE_HOST_KEY_CHECKING=False
```

---

#### 3. Executar o playbook

```bash
cd ~/ansible-lab
ansible-playbook -i hosts playbooks/setup-basico.yaml
```

---

#### 4. Validar resultados

```bash
ansible -i hosts targets -m shell -a "which htop"
ansible -i hosts targets -m shell -a "htop --version"
```

---

### Resultado esperado:

* Pacotes atualizados e instalados com sucesso
* Primeira execução: `changed: true`
* Segunda execução: `ok: true`

Ambiente funcional para automações com Ansible

## Lab Ansible 04 – Instalando o Docker e executando um container Java

### Objetivo:

Instalar o Docker e rodar a aplicação `iesodias/java-api:latest` na máquina target usando Ansible

---

### Etapas:

#### 1. Criar o arquivo do playbook

```bash
cd ~/ansible-lab/playbooks
nano docker-api.yaml
```

Conteúdo:

```yaml
---
- name: Instalar Docker e rodar aplicação Java
  hosts: targets
  become: true

  tasks:
    - name: Atualizar pacotes
      apt:
        update_cache: yes

    - name: Instalar dependências do Docker
      apt:
        name:
          - apt-transport-https
          - ca-certificates
          - curl
          - software-properties-common
        state: present

    - name: Adicionar chave GPG do Docker
      shell: curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -

    - name: Adicionar repositório do Docker
      shell: add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

    - name: Atualizar pacotes novamente
      apt:
        update_cache: yes

    - name: Instalar Docker
      apt:
        name: docker-ce
        state: present

    - name: Habilitar e iniciar o Docker
      systemd:
        name: docker
        enabled: yes
        state: started

    - name: Instalar pip para Python 3
      apt:
        name: python3-pip
        state: present

    - name: Instalar SDK do Docker para Python
      pip:
        name: docker

    - name: Adicionar usuário ao grupo docker
      user:
        name: "{{ ansible_user }}"
        groups: docker
        append: yes

    - name: Rodar o container com a aplicação Java
      docker_container:
        name: java-api
        image: iesodias/java-api:latest
        state: started
        restart_policy: always
        ports:
          - "8081:8081"
```

---

#### 2. Verificar variável de ambiente

```bash
export ANSIBLE_HOST_KEY_CHECKING=False
```

---

#### 3. Executar o playbook

```bash
cd ~/ansible-lab
ansible-playbook -i hosts playbooks/docker-api.yaml
```

---

#### 4. Validar resultado

```bash
ansible -i hosts targets -m shell -a "docker ps"
```

Você deve ver a imagem `iesodias/java-api:latest` em execução

---

### Resultado esperado:

* Docker instalado corretamente na VM target
* Container `java-api` em execução na porta 8081
* Aplicação acessível via IP público da VM target


## Lab Ansible 06 – Gerenciar usuário, permissões e estrutura de pastas

### Objetivo:

Criar um novo usuário (ex: devops), conceder permissões administrativas e configurar diretórios específicos com as permissões corretas

---

### Etapas:

#### 1. Criar o arquivo do playbook

```bash
cd ~/ansible-lab/playbooks
nano usuario-devops.yaml
```

#### Conteúdo do playbook:

```yaml
---
- name: Criar usuário e gerenciar permissões
  hosts: targets
  become: true

  tasks:
    - name: Criar usuário devops com senha e bash
      user:
        name: devops
        password: "{{ 'Devops123!@#' | password_hash('sha512') }}"
        shell: /bin/bash
        groups: sudo,docker
        append: yes
        state: present

    - name: Criar diretório de aplicação
      file:
        path: /opt/app
        state: directory
        owner: devops
        group: devops
        mode: '0755'

    - name: Criar diretório de logs
      file:
        path: /opt/logs
        state: directory
        owner: devops
        group: devops
        mode: '0755'

    - name: Criar arquivo de teste no diretório de app
      copy:
        content: "Aplicação iniciada em {{ ansible_date_time.date }} {{ ansible_date_time.time }}\n"
        dest: /opt/app/status.txt
        owner: devops
        group: devops
        mode: '0644'

    - name: Criar arquivo de log simulado
      shell: echo "log iniciado em $(date)" > /opt/logs/inicial.log
```

---

### Executar o playbook:

```bash
cd ~/ansible-lab
ansible-playbook -i hosts playbooks/usuario-devops.yaml
```

---

### Validar resultado:

```bash
ansible -i hosts targets -m shell -a "ls -l /opt"
ansible -i hosts targets -m shell -a "cat /opt/app/status.txt"
ansible -i hosts targets -m shell -a "id devops"
```

---

### Resultado esperado:

* Usuário `devops` criado com senha e shell bash
* Permissões de `sudo` e acesso ao `docker`
* Estrutura `/opt/app` e `/opt/logs` criada com dono correto
* Arquivos `status.txt` e `inicial.log` gerados e preenchidos



## Lab Ansible 05 – Provisionar banco de dados PostgreSQL com tabelas e indexes

### Objetivo:

Instalar o PostgreSQL na máquina target, criar tabelas de uma aplicação e adicionar indexes para colunas usadas em WHERE, JOIN e ORDER BY

---

### Etapas:

#### 1. Criar o playbook de setup do banco

```bash
cd ~/ansible-lab/playbooks
nano database-setup.yaml
```

#### Conteúdo do playbook:

```yaml
---
- name: Instalar PostgreSQL e criar estrutura do banco de dados
  hosts: targets
  become: true

  vars:
    db_name: appdb
    db_user: appuser
    db_password: "{{ vault_db_password }}"

  tasks:
    - name: Instalar PostgreSQL e dependências
      apt:
        name:
          - postgresql
          - postgresql-contrib
          - libpq-dev
          - python3-psycopg2
        state: present
        update_cache: yes

    - name: Garantir que o PostgreSQL está rodando
      systemd:
        name: postgresql
        enabled: yes
        state: started

    - name: Criar usuário do banco de dados
      become_user: postgres
      community.postgresql.postgresql_user:
        name: "{{ db_user }}"
        password: "{{ db_password }}"
        role_attr_flags: CREATEDB
        state: present

    - name: Criar banco de dados da aplicação
      become_user: postgres
      community.postgresql.postgresql_db:
        name: "{{ db_name }}"
        owner: "{{ db_user }}"
        encoding: UTF8
        state: present

    - name: Criar tabela users
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: |
          CREATE TABLE IF NOT EXISTS users (
            id SERIAL PRIMARY KEY,
            username VARCHAR(100) NOT NULL,
            email VARCHAR(255) NOT NULL UNIQUE,
            status VARCHAR(20) DEFAULT 'active',
            created_at TIMESTAMP DEFAULT NOW()
          );

    - name: Criar tabela products
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: |
          CREATE TABLE IF NOT EXISTS products (
            id SERIAL PRIMARY KEY,
            name VARCHAR(200) NOT NULL,
            category VARCHAR(100),
            price NUMERIC(10,2) NOT NULL,
            stock INT DEFAULT 0,
            created_at TIMESTAMP DEFAULT NOW()
          );

    - name: Criar tabela orders
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: |
          CREATE TABLE IF NOT EXISTS orders (
            id SERIAL PRIMARY KEY,
            user_id INT NOT NULL REFERENCES users(id),
            product_id INT NOT NULL REFERENCES products(id),
            quantity INT NOT NULL DEFAULT 1,
            total_amount NUMERIC(10,2) NOT NULL,
            status VARCHAR(30) DEFAULT 'pending',
            order_date TIMESTAMP DEFAULT NOW()
          );

    - name: Criar tabela audit_logs
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: |
          CREATE TABLE IF NOT EXISTS audit_logs (
            id SERIAL PRIMARY KEY,
            user_id INT REFERENCES users(id),
            action VARCHAR(50) NOT NULL,
            entity_type VARCHAR(50) NOT NULL,
            entity_id INT NOT NULL,
            description TEXT,
            created_at TIMESTAMP DEFAULT NOW()
          );

    - name: Criar tabela payments
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: |
          CREATE TABLE IF NOT EXISTS payments (
            id SERIAL PRIMARY KEY,
            order_id INT NOT NULL REFERENCES orders(id),
            method VARCHAR(30) NOT NULL,
            status VARCHAR(20) DEFAULT 'pending',
            paid_at TIMESTAMP,
            amount NUMERIC(10,2) NOT NULL
          );
```

---

#### 2. Executar o playbook de setup

```bash
cd ~/ansible-lab
ansible-playbook -i hosts playbooks/database-setup.yaml
```

---

#### 3. Criar o playbook de indexes

As colunas abaixo foram identificadas como candidatas a index por serem usadas em consultas com WHERE, JOIN ou ORDER BY:

| Tabela       | Coluna                    | Motivo                          |
|--------------|---------------------------|---------------------------------|
| users        | status                    | WHERE (filtro por status)       |
| users        | username                  | WHERE (busca por nome)          |
| users        | created_at                | ORDER BY (ordenação por data)   |
| products     | category                  | WHERE (filtro por categoria)    |
| products     | name                      | WHERE (busca por nome)          |
| products     | price                     | ORDER BY (ordenação por preço)  |
| products     | created_at                | ORDER BY (ordenação por data)   |
| orders       | user_id                   | JOIN/WHERE (FK para users)      |
| orders       | product_id                | JOIN/WHERE (FK para products)   |
| orders       | status                    | WHERE (filtro por status)       |
| orders       | order_date                | ORDER BY/WHERE (data do pedido) |
| orders       | user_id, status           | WHERE (composto)                |
| audit_logs   | user_id                   | JOIN/WHERE (FK para users)      |
| audit_logs   | action                    | WHERE (filtro por ação)         |
| audit_logs   | entity_type, entity_id    | WHERE (busca por entidade)      |
| audit_logs   | created_at                | ORDER BY (ordenação por data)   |
| payments     | order_id                  | JOIN/WHERE (FK para orders)     |
| payments     | status                    | WHERE (filtro por status)       |
| payments     | method                    | WHERE (filtro por método)       |
| payments     | paid_at                   | ORDER BY (ordenação por data)   |

> Nota: `users.email` já possui um index implícito por conta da constraint `UNIQUE`. As colunas `id` (PRIMARY KEY) de todas as tabelas também já possuem index automático.

```bash
cd ~/ansible-lab/playbooks
nano database-indexes.yaml
```

#### Conteúdo do playbook:

```yaml
---
- name: Criar indexes para colunas usadas em WHERE, JOIN e ORDER BY
  hosts: targets
  become: true

  vars:
    db_name: appdb

  tasks:
    # Indexes para tabela users
    - name: "Index users.status (WHERE: filtrar por status ativo/inativo)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_users_status
          ON users (status);

    - name: "Index users.username (WHERE: busca por nome de usuário)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_users_username
          ON users (username);

    - name: "Index users.created_at (ORDER BY: ordenação por data de criação)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_users_created_at
          ON users (created_at);

    # Indexes para tabela products
    - name: "Index products.category (WHERE: filtrar por categoria)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_products_category
          ON products (category);

    - name: "Index products.name (WHERE: busca por nome do produto)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_products_name
          ON products (name);

    - name: "Index products.price (ORDER BY: ordenação por preço)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_products_price
          ON products (price);

    - name: "Index products.created_at (ORDER BY: ordenação por data de criação)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_products_created_at
          ON products (created_at);

    # Indexes para tabela orders
    - name: "Index orders.user_id (JOIN/WHERE: relacionamento com users)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_orders_user_id
          ON orders (user_id);

    - name: "Index orders.product_id (JOIN/WHERE: relacionamento com products)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_orders_product_id
          ON orders (product_id);

    - name: "Index orders.status (WHERE: filtrar por status do pedido)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_orders_status
          ON orders (status);

    - name: "Index orders.order_date (ORDER BY/WHERE: ordenação e filtro por data)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_orders_order_date
          ON orders (order_date);

    - name: "Index composto orders(user_id, status) (WHERE: pedidos por usuário e status)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_orders_user_id_status
          ON orders (user_id, status);

    # Indexes para tabela audit_logs
    - name: "Index audit_logs.user_id (JOIN/WHERE: relacionamento com users)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_audit_logs_user_id
          ON audit_logs (user_id);

    - name: "Index audit_logs.action (WHERE: filtrar por tipo de ação)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_audit_logs_action
          ON audit_logs (action);

    - name: "Index composto audit_logs(entity_type, entity_id) (WHERE: busca por entidade)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_audit_logs_entity
          ON audit_logs (entity_type, entity_id);

    - name: "Index audit_logs.created_at (ORDER BY: ordenação por data)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_audit_logs_created_at
          ON audit_logs (created_at);

    # Indexes para tabela payments
    - name: "Index payments.order_id (JOIN/WHERE: relacionamento com orders)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_payments_order_id
          ON payments (order_id);

    - name: "Index payments.status (WHERE: filtrar por status do pagamento)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_payments_status
          ON payments (status);

    - name: "Index payments.method (WHERE: filtrar por método de pagamento)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_payments_method
          ON payments (method);

    - name: "Index payments.paid_at (ORDER BY: ordenação por data de pagamento)"
      become_user: postgres
      community.postgresql.postgresql_query:
        db: "{{ db_name }}"
        query: >
          CREATE INDEX IF NOT EXISTS idx_payments_paid_at
          ON payments (paid_at);
```

---

#### 4. Executar o playbook de indexes

```bash
cd ~/ansible-lab
ansible-playbook -i hosts playbooks/database-indexes.yaml
```

---

#### 5. Validar os indexes criados

```bash
ansible -i hosts targets -m shell -a "sudo -u postgres psql -d appdb -c \"\\di\""
```

---

### Resultado esperado:

* PostgreSQL instalado e configurado na VM target
* Banco `appdb` criado com usuário `appuser`
* Tabelas `users`, `products`, `orders`, `audit_logs` e `payments` criadas
* 20 indexes criados para otimizar consultas com WHERE, JOIN e ORDER BY
* Playbooks idempotentes (podem ser executados múltiplas vezes sem erro)


## 💣 Lab Final – Destruir o ambiente Ansible no Azure

### 🌟 Objetivo:

Remover todas as VMs, IPs, discos e recursos criados no laboratório do Ansible no Azure

---

### 🛠️ Etapas:

#### 🔎 1. Verifique os recursos criados (opcional)

```bash
az resource list --resource-group ansible-lab-rg --output table
```

> Isso mostra todos os recursos dentro do grupo `ansible-lab-rg`, incluindo VMs, IPs, discos e mais

---

#### 🗑️ 2. Apagar o Resource Group (e tudo dentro dele)

```bash
az group delete --name ansible-lab-rg --yes --no-wait
```

> Explicando:
>
> * `--yes`: confirma automaticamente a exclusão
> * `--no-wait`: roda o processo em segundo plano, sem travar o terminal

---

### ✅ Resultado esperado:

* As VMs `ansible-controller` e `ansible-target` são removidas
* IPs públicos, discos, NICs, NSGs e VNet também são apagados
* Nenhum recurso do lab permanece no Azure
