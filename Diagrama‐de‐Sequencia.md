**Navegação Rápida:** [ 🏠 Home / Protótipo ](Home) &nbsp; | &nbsp; [ 🏛️ Diagrama de Classes ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# ⚡ Diagrama de Sequência — Cenário: Assinar Plano de Refeições

> **Disciplina:** Projeto de Software — FCI Mackenzie  
> **Integrantes:** Felipe Torte Pereira (RA: 10417070) | Marcelo Kenzo Okamoto (RA: 10439224)    

---

## 📊 Visualização do Diagrama de Sequência

<div align="center">

<!-- Arraste e solte o PNG exportado do Draw.io/PowerDesigner aqui para gerar o link -->
![Diagrama de Sequência]
<img width="1505" height="1355" alt="diagramadeclasses drawio" src="https://github.com/user-attachments/assets/dfd91310-7899-43fa-bd40-64abeb755c36" />

<p><i>Figura 1: Diagrama de Sequência modelando a interação completa entre Ator, Fronteiras, Controlador e Entidades (Passos 1 a 32).</i></p>

</div>

---

## 📁 Arquivos Editáveis e Fontes

* 📐 **Modelo Editável no Draw.io:** [`Diagrama_Sequencia.drawio`](https://github.com/flptorte/Projeto-minha-refei-o/raw/main/Diagrama_Sequencia.drawio)

---

## 🧭 Mapeamento dos Estímulos e Fragmentos Combinados

O diagrama cobre o fluxo principal e todos os fluxos alternativos (FA) descritos na especificação:

| Bloco de Interação | Estímulos do Ator | Objetos Envolvidos (BCE) | Fragmento / Regra de Negócio |
| :--- | :--- | :--- | :--- |
| **1. Autenticação SMS** (Passos 1-4) | Informa celular e digita token recebido | `:InterfaceAssinatura`, `:cAssinatura`, `:ServicoSMS`, `:ValidacaoSMS` | `alt`: Se código inválido, incrementa tentativas até o limite de 3 (FA1). Se válido, libera os planos. |
| **2. Contratação e Preferências** (Passos 5-9) | Seleciona plano e escolhe tipo de dieta | `:InterfaceAssinatura`, `:cAssinatura`, `:Collection<PlanoAssinatura>`, `:Assinatura`, `:CardapioSemanal` | Cria a instância de `Assinatura` e filtra os itens disponíveis conforme a dieta. |
| **3. Seleção do Cardápio** (Passos 10-19) | Adiciona pratos, acompanhamentos e sobremesas | `:InterfaceAssinatura`, `:cAssinatura`, `:Pedido`, `:ItemPedido` | `loop`: Seleção contínua com guarda `alt` para barrar seleção caso exceda a cota do plano (FA2). |
| **4. Endereço e Checkout** (Passos 20-32) | Informa endereço e dados de pagamento | `:InterfaceAssinatura`, `:cAssinatura`, `:OperadoraCartaoCredito`, `:Pagamento` | `alt`: Se cartão for recusado, mantém pedido em aberto (FA3). Se aprovado, ativa assinatura e emite protocolo. |