**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

# 🥗 Plataforma Minha Refeição — Serviço de Assinatura de Marmitas

> **Projeto de Software**  
> **Faculdade de Computação e Informática (FCI) — Universidade Presbiteriana Mackenzie**  
> **Professora:** Dra. Ana Claudia Rossi  

---

## 📌 Identificação dos Integrantes do Grupo

* **Felipe Torte Pereira** — RA: `10417070`  
* **Marcelo Kenzo Okamoto** — RA: `10439244`  
* **Curso:** Ciência da Computação (4º Semestre)  
* **Cenário de Caso de Uso:** Assinar Plano de Refeições  

---

## 🧭 Estrutura Completa das Entregas do Projeto

Toda a documentação técnica, modelagem dinâmica e estática e o código-fonte estão organizados de forma rastreável:

| Entrega | Foco da Atividade | Documentação e Artefatos |
| :--- | :--- | :--- |
| **Entrega 1 (N1)** | Especificação do Cenário e Protótipo de Telas | [Apresentação e Mapeamento dos 32 Passos](Home#fluxo-principal) |
| **Entrega 2 (N1)** | Diagrama de Classes de Domínio | [Modelo Conceitual de Domínio (v2 Corrigido)](Diagrama-de-Classes-de-Dominio) |
| **Entrega 3 (N2)** | Diagrama de Sequência e Classes de Projeto | [Diagrama de Sequência (v2)](Diagrama-de-Sequencia) e [Classes de Projeto (v2)](Diagrama-de-Classes-de-Projeto) |
| **Entrega 4 (N2)** | Implementação Java (BCE + CSV) e Demonstração | [Implementação Java e Rastreabilidade 1:1](Entrega-4-Implementacao) |
| **Auditoria** | Autoavaliação com base na rúbrica | [Checklist de Autoavaliação Preenchido](Checklist-Autoavaliacao) |

---

## 🎥 Vídeo Explicativo e Demonstração do Sistema

* **Link da Apresentação em Vídeo:** `https://youtu.be/SEU_LINK_DO_VIDEO_AQUI` *(Inserir link da gravação)*
* **Duração:** ~10 a 12 minutos
* **Conteúdo do Vídeo:**
  1. Apresentação do caso de uso e divisão de papéis entre os integrantes.
  2. Demonstração da evolução dos modelos conceituais para classes de projeto (BCE).
  3. Relação direta entre mensagens do Diagrama de Sequência e métodos Java.
  4. Demonstração interativa rodando o Caminho Feliz (32 passos).
  5. Demonstração dos Fluxos Alternativos FA1 (SMS inválido e estouro de 3 tentativas), FA2 (quantidade excedendo o plano) e FA3 (cartão recusado, troca de cartão e desistência).
  6. Inspeção dos arquivos CSV gerados na persistência.

---

## 📋 Cenário de Uso: Assinar Plano de Refeições

* **Ator Principal:** Assinante (Cliente).
* **Ator Secundário:** Operadora de Cartão de Crédito (Gateway adquirente externo).
* **Pré-condições:** Planos de assinatura disponíveis e cardápio semanal atualizado.
* **Pós-condições:** Dados do assinante validados e armazenados, plano selecionado, periodicidade definida, preferências alimentares registradas, refeições selecionadas, endereço de entrega armazenado e pagamento confirmado.
