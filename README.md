# Syntra Web (Migração do Sistema Desktop)

## 📌 Visão Geral

O **Syntra Web** é a evolução do sistema original Syntra (desktop em Java Swing) para uma aplicação web baseada em **Spring Boot + Thymeleaf + MySQL**, seguindo o padrão arquitetural **MVC (Model - View - Controller)**.

Este projeto foi desenvolvido com foco acadêmico, visando aplicar conceitos de organização de código, integração com banco de dados e construção de sistemas reais.

---

## 🧠 Contexto do Projeto

O sistema original foi desenvolvido utilizando:

- Java Swing (interface gráfica)
- DAO (acesso manual ao banco)
- MySQL

Arquitetura antiga:


Swing → DAO → MySQL


Com a evolução do projeto, foi realizada uma migração para uma arquitetura moderna:


Thymeleaf → Controller → Repository → MySQL


---

## 🎯 Objetivo da Migração

- Substituir interface desktop por interface web
- Padronizar o projeto no modelo MVC
- Melhorar organização e escalabilidade
- Facilitar manutenção e evolução do sistema
- Atender aos requisitos acadêmicos do projeto

---

## 🧱 Estrutura do Projeto


SyntraWeb/
├── src/main/java/
│ └── br.com.syntra/
│ ├── controller/ → Recebe requisições HTTP
│ ├── model/ → Representação das tabelas (Entities)
│ ├── repository/ → Acesso ao banco (JPA)
│ └── SyntraApplication.java
│
├── src/main/resources/
│ ├── templates/ → Páginas HTML (Thymeleaf)
│ ├── static/css/ → Arquivos de estilo
│ └── application.properties → Configuração do banco


---

## ⚙️ Tecnologias Utilizadas

### Backend
- Java
- Spring Boot
- Spring Data JPA

### Frontend
- HTML
- CSS
- Thymeleaf

### Banco de Dados
- MySQL

---

## 🔌 Configuração do Banco de Dados

Arquivo: `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/syntra
spring.datasource.username=root
spring.datasource.password=1234

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## 🔄 Relação com o Projeto Antigo

O projeto original NÃO foi removido, mas passou a ter o papel de:

- Referência de regras de negócio
- Base para migração de funcionalidades
- Apoio na validação de lógica

## ❌ Não reaproveitado diretamente:
- DAO
- Conexao.java
- Telas Swing
## ✅ Reaproveitado conceitualmente:
- Estrutura do banco de dados
- Regras de negócio (estoque, demandas, garantia)
- Fluxo do sistema
## 🧩 Funcionalidades do Sistema
Cadastro de clientes
Registro de demandas
Controle de estoque (entrada e saída)
Vinculação de materiais às demandas
Registro de garantias
Abertura de chamados
🔁 Fluxo da Aplicação
Usuário acessa uma página (HTML)
Requisição é enviada ao Controller
Controller processa e chama o Repository
Repository interage com o MySQL
Dados retornam para a View (Thymeleaf)
🚀 Execução do Projeto
Importar projeto no IDE (IntelliJ ou Eclipse)
Configurar o banco de dados no application.properties
Executar a classe:
SyntraApplication.java
Acessar no navegador:
http://localhost:8080
📚 Padrão Arquitetural

O projeto segue o padrão:

MVC (Model - View - Controller)
Model: Representa os dados (tabelas do banco)
View: Interface (HTML com Thymeleaf)
Controller: Controla o fluxo da aplicação
🧠 Considerações Finais

O Syntra Web representa uma evolução significativa em relação ao sistema desktop, trazendo:

Melhor organização de código
Maior aderência ao mercado
Facilidade de manutenção
Integração real com aplicações web

Este projeto mantém a simplicidade necessária para fins acadêmicos, ao mesmo tempo em que introduz conceitos modernos de desenvolvimento.
