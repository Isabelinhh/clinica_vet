# clinica_vet
# 🐾 PataNobre — Hospital & Boutique Veterinária

Sistema web desenvolvido para a informatização da rotina de atendimentos de uma clínica veterinária, substituindo controles manuais por uma plataforma integrada para gestão de **Tutores**, **Pets** e **Agendamentos**, com autenticação por tempo de sessão e proteção de dados pessoais em conformidade com a **LGPD**[cite: 2].

🔗 **Acesse o sistema online:** [https://isabelinhh.github.io/clinica_vet/](https://isabelinhh.github.io/clinica_vet/)[cite: 5]

---

## 📋 Funcionalidades Principais

* **Autenticação com Expiração de Sessão:** Tela de login com validação de credenciais, tratamento de falhas de acesso e cronômetro regressivo de sessão com encerramento automático ao expirar[cite: 2].
* **Painel Principal (Dashboard):** Exibe o nome do usuário logado, indicadores da clínica, acesso rápido a todos os módulos e botão de saída (logout)[cite: 2].
* **Gerenciamento de Tutores (LGPD):** Cadastro e edição de tutores com criptografia aplicada ao CPF antes da gravação no banco de dados e exibição mascarada (`***.XXX.XXX-**`) na interface, além de ferramenta de busca com confirmação explícita[cite: 2, 4].
* **Gerenciamento de Pets:** Registro de animais de estimação (nome, espécie, raça, idade e peso) vinculados obrigatoriamente a um tutor já cadastrado[cite: 2, 4].
* **Gerenciamento de Agendamentos:** Listagem cronológica ordenada por data exibindo todos os dados completos do tutor e do pet, com recurso de remarcação rápida de data diretamente no banco de dados[cite: 2].

---

## 🛠️ Tecnologias Utilizadas

* **Frontend:** HTML5, CSS3 (Tailwind CSS) e JavaScript (ES6+)
* **Banco de Dados (SGBD):** PostgreSQL 15 via **Supabase**[cite: 4]
* **Segurança & Criptografia:** Extensão `pgcrypto` (`crypt` e `pgp_sym_encrypt`) e cifragem SHA-256[cite: 2, 4]
* **Hospedagem:** GitHub Pages[cite: 5]

---

## 🗄️ Estrutura do Banco de Dados

O banco de dados relacional (`saep_db.sql`) é composto por quatro tabelas principais com integridade referencial garantida por chaves primárias (`PK`) e estrangeiras (`FK`)[cite: 1, 2, 4]:

* `usuarios`: Armazena os colaboradores autorizados e suas senhas criptografadas[cite: 4].
* `tutores`: Armazena os dados dos responsáveis com CPF criptografado (`BYTEA`)[cite: 4].
* `pets`: Armazena os pacientes vinculados aos respectivos tutores (`tutor_id`)[cite: 4].
* `agendamentos`: Relaciona `tutor_id` e `pet_id` às datas, horários e procedimentos clínicos[cite: 4].

---

## 🔑 Credenciais de Acesso (Ambiente de Demonstração)

Para testar o sistema diretamente pela interface web, utilize uma das contas pré-cadastradas:

| Perfil | E-mail | Senha |
| :--- | :--- | :--- |
| **Diretora Clínica** | `helena@patanobre.com.br` | `nobre2026` |
| **Recepção** | `recepcao@patanobre.com.br` | `atende123` |
| **Gestão** | `gestao@patanobre.com.br` | `saep2026` |

---

## 📁 Estrutura de Arquivos do Projeto

```text
clinica_vet/
├── index.html          # Aplicação web completa (HTML, CSS, JS e integração Supabase)
├── saep_db.sql         # Script DDL e DML para criação e população do banco PostgreSQL
├── der.png             # Diagrama Entidade-Relacionamento do banco de dados
├── documentacao.pdf    # Documentação técnica de software (Anexo 1)
└── README.md           # Documentação geral do repositório
<img width="1017" height="688" alt="Captura de tela 2026-12-01 120048" src="https://github.com/user-attachments/assets/0442921a-3455-4ec4-8aae-42ef113d151b" />

