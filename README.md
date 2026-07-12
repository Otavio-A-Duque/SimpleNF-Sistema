# 🧾 SimpleNF - Ecossistema

O **SimpleNF** é um ecossistema completo para gerenciamento de vendas e emissão de notas fiscais. O sistema foi desenhado para ser resiliente e escalável, dividindo-se em três softwares independentes que se comunicam de forma assíncrona.

---

## 🛠️ Tecnologias Utilizadas

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0202?style=for-the-badge&logo=flyway&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
---

## 🏗️ Divisão do Ecossistema

O projeto é composto por três repositórios e contextos principais:

1. **SimpleNF-Interface (Client):** Interface do usuário para controle de vendas e visualização de notas *(A definir)*.
2. **SimpleNF-Sistema (API):** O *core business* em Java/Spring Boot que processa as regras de negócio e as vendas.
3. **SimpleNF-MotorNF (Mensageria):** Serviço focado no consumo de filas para processamento pesado e assíncrono (ex: geração, assinatura e emissão da NF).

---

## 📁 Estrutura de Pastas e Responsabilidades

### 💻 Código-Fonte (`src/main/java`)
```text
com.simplenf
│
├── 📁 controller       # Endpoints REST e validações de payload
│   └── 📁 dto          # Objetos de entrada/saída (Request/Response)
├── 📁 service          # Regras de negócio e validações da aplicação
│   └── 📁 exception    # Exceções de negócio controladas
├── 📁 repository       # Camada de persistência e comunicação com o banco
├── 📁 model            # Entidades JPA (Mapeamento das tabelas)
├── 📁 infra            # Configurações globais (Segurança, CORS, Beans)
└── 📁 util             # Classes utilitárias e auxiliares