**Navegação Rápida:** [ 🏠 Home / Protótipo ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio (N1) ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência (N2) ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto (N2) ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# 📐 Diagrama de Classes de Projeto (DCD) — N2

> **Disciplina:** Projeto de Software — FCI Mackenzie  
> **Integrantes:** Felipe Torte Pereira (RA: 10417070) | Marcelo Kenzo Okamoto (RA: 10439244)  
> **Padrão Arquitetural:** BCE (Boundary-Control-Entity) — Bezerra (2015)  

---

## 📊 Visualização do Diagrama de Classes de Projeto

<div align="center">

<!-- Arraste aqui a imagem exportada do Draw.io do Diagrama de Classes de Projeto -->
<img width="3480" height="2191" alt="diagramadeclassesdeprojeto drawio" src="https://github.com/user-attachments/assets/0b63acd7-9d1d-45f5-8234-64c9bc911d56" />


<p><i>Figura 1: Diagrama de Classes de Projeto com especificação formal de métodos, classes arquiteturais e dependências.</i></p>

</div>

---

## 🧭 Diferenciação: Modelo de Domínio (N1) vs. Classes de Projeto (N2)

| Aspecto | Diagrama de Classes de Domínio (N1) | Diagrama de Classes de Projeto (N2) |
| :--- | :--- | :--- |
| **Foco** | Conceitual (Mundo real e regras de negócio)[cite: 3, 9]. | Solução de Software orientada a objetos (Implementação)[cite: 8, 9]. |
| **Classes Presentes** | Apenas Entidades de Negócio (`Assinante`, `Pedido`...)[cite: 1, 3]. | Entidades + Fronteiras (`<<boundary>>`), Controladores (`<<control>>`) e Coleções (`<<collection>>`)[cite: 8, 9, 16]. |
| **Métodos e Operações** | Omitidos (modelo estático declarativo)[cite: 3, 9]. | Obrigatórios, mapeados diretamente a partir das mensagens do Diagrama de Sequência[cite: 8, 11, 12]. |
| **Relacionamentos** | Associações conceituais, composições e agregações[cite: 3, 6]. | Mantém as estruturas e introduz relações de Dependência (`..>`) a partir do Controlador[cite: 8, 9]. |

---

## 📋 Mapeamento das Novas Classes e Métodos (Rastreabilidade)

### 1. Fronteiras (`<<boundary>>`)
* **`InterfaceAssinatura`**: Representa a camada de visão (View/UI) com a qual o ator interage diretamente[cite: 8]. Responsável por exibir dados e capturar entradas do usuário[cite: 8].
* **`ServicoSMS`**: Classe de fronteira com o serviço externo de mensageria para envio de tokens OTP[cite: 1, 8].
* **`OperadoraCartaoCredito`**: Fronteira externa com a adquirente bancária para verificação e autorização síncrona de pagamento[cite: 1, 8, 12].

### 2. Controlador de Caso de Uso (`<<control>>`)
* **`cAssinatura`**: Orquestrador do processo de negócio do caso de uso "Assinar Plano de Refeições"[cite: 1, 9]. Centraliza as requisições da interface, coordena a criação das entidades e despacha as regras de negócio sem reter estado persistente[cite: 8, 9].

### 3. Coleções (`<<collection>>`)
* **`Collection_PlanoAssinatura`**: Objeto de coleção responsável por manter e consultar a lista de planos cadastrados (`getPlano()`, `listarPlanosAtivos()`)[cite: 1, 16].

### 4. Métodos Mapeados do Diagrama de Sequência
* `ValidacaoSMS.validar(codigo)`: Mapeado da validação de token (Passo 4 e FA1).
* `Assinatura.validarLimiteRefeicoes(qtd)`: Mapeado da checagem de cota de marmitas (Passo 11 e FA2).
* `Assinatura.ativarAssinatura()` e `gerarProtocolo()`: Mapeados da finalização com aprovação da operadora (Passos 29-30).
* `OperadoraCartaoCredito.solicitarAutorizacao(...)`: Mapeado do envio de dados do cartão (Passo 26).

---

## 📁 Arquivos Editáveis e Fontes

* 📐 **Modelo Editável no Draw.io:** [`Diagrama_Classes_Projeto.drawio`](https://github.com/flptorte/Projeto-minha-refei-o/raw/main/Diagrama_Classes_Projeto.drawio)