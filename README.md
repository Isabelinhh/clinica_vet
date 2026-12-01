# 🐾 PataNobre — Hospital & Boutique Veterinária

Sistema web desenvolvido para a informatização da rotina de atendimentos de uma clínica veterinária, substituindo controles manuais por uma plataforma integrada para gestão de **Tutores**, **Pets** e **Agendamentos**, com autenticação por tempo de sessão e proteção de dados pessoais em conformidade com a **LGPD**[cite: 2].

🔗 **Acesse o sistema online:** [https://isabelinhh.github.io/clinica_vet/](https://isabelinhh.github.io/clinica_vet/)[cite: 5]

---

## 📋 Funcionalidades Principais

* **Autenticação com Expiração de Sessão:** Tela de login com validação de credenciais, tratamento de falhas de acesso e cronômetro regressivo de sessão com encerramento automático ao expirar.
* **Painel Principal (Dashboard):** Exibe o nome do usuário logado, indicadores da clínica, acesso rápido a todos os módulos e botão de saída (logout).
* **Gerenciamento de Tutores (LGPD):** Cadastro e edição de tutores com criptografia aplicada ao CPF antes da gravação no banco de dados e exibição mascarada (`***.XXX.XXX-**`) na interface, além de ferramenta de busca com confirmação explícita.
* **Gerenciamento de Pets:** Registro de animais de estimação (nome, espécie, raça, idade e peso) vinculados obrigatoriamente a um tutor já cadastrado.
* **Gerenciamento de Agendamentos:** Listagem cronológica ordenada por data exibindo todos os dados completos do tutor e do pet, com recurso de remarcação rápida de data diretamente no banco de dados[cite: 2].

---

## 🛠️ Tecnologias Utilizadas

* **Frontend:** HTML5, CSS3 (Tailwind CSS) e JavaScript (ES6+)
* **Banco de Dados (SGBD):** PostgreSQL 15 via **Supabase**[cite: 4, 9]
* **Segurança & Criptografia:** Extensão `pgcrypto` (`crypt` e `pgp_sym_encrypt`) e cifragem SHA-256
* **Hospedagem:** GitHub Pages[cite: 5]

---

## 🗄️ Estrutura e Diagrama do Banco de Dados (DER)

O banco de dados relacional (`saep_db.sql`) é composto por quatro tabelas principais com integridade referencial garantida por chaves primárias (`PK`) e estrangeiras (`FK`):

* `usuarios`: Armazena os colaboradores autorizados e suas senhas criptografadas (`senha_hash`).
* `tutores`: Armazena os dados dos responsáveis com CPF criptografado (`cpf_criptografado` em `BYTEA`).
* `pets`: Armazena os pacientes vinculados aos respectivos tutores (`tutor_id`).
* `agendamentos`: Relaciona `tutor_id` e `pet_id` às datas, horários e procedimentos clínicos[cite: 9].

![Diagrama Entidade-Relacionamento](./Captura%20de%20tela%202026-12-01%20120048.png)

---

## 🔑 Credenciais de Acesso (Ambiente de Demonstração)

Para testar o sistema diretamente pela interface web, utilize uma das contas pré-cadastradas:

| Perfil | E-mail | Senha |
| :--- | :--- | :--- |
| **Diretora Clínica** | `helena@patanobre.com.br` | `nobre2026` |
| **Recepção** | `recepcao@patanobre.com.br` | `atende123` |
| **Gestão** | `gestao@patanobre.com.br` | `saep2026` |

---

## 📁 Estrutura de Arquivos do Repositório

```text
clinica_vet/
├── index.html                           # Aplicação web completa (HTML, CSS, JS e integração Supabase)
├── Captura de tela 2026-12-01 120048.png # Diagrama Entidade-Relacionamento (DER)
├── Documento sem título.pdf             # Documentação técnica de software (Anexo 1)
└── README.md                            # Documentação geral do repositório

