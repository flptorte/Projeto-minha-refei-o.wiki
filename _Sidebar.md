# 🏛️ Modelo de Domínio — Diagrama de Classes Dicionário

> **Disciplina:** Projeto de Software — FCI Mackenzie  
> **Cenário de Negócio:** Assinar Plano de Refeições  
> **Aluno:** Felipe Torte Pereira | **RA:** 10417070  

---

## Dicionário de Classes do Domínio

Aplicação do método de extração conceitual (Booch / Rumbaugh) sobre o caso de uso:

| Classe | Descrição Conceitual no Domínio |
| :--- | :--- |
| **`Assinante`** | Usuário que contrata o serviço, gerencia preferências alimentares e recebe as entregas. |
| **`PlanoAssinatura`** | Catálogo com opções de contratação (Semanal, Quinzenal, Mensal), cotas de marmitas e periodicidade. |
| **`Assinatura`** | Contrato formal ativo entre o Assinante e o Plano, registrando número de protocolo e ciclo de vida. |
| **`Pedido`** | Instância periódica de fornecimento das refeições gerada a partir da assinatura ativa. |
| **`ItemPedido`** | Elemento associativo/componente que quantifica as porções de cada prato selecionado no pedido. |
| **`ItemRefeicao`** | Pratos principais, acompanhamentos e sobremesas ofertados no cardápio. |
| **`Pagamento`** | Registro da transação financeira autorizada síncronamente pela operadora de cartão de crédito. |

---