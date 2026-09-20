# 🏛️ Modelo de Domínio — Diagrama de Classes

> **Disciplina:** Projeto de Software — FCI Mackenzie  
> **Cenário de Negócio:** Assinar Plano de Refeições  
> **Aluno:** Felipe Torte Pereira | **RA:** 10417070  

---

## 1. Dicionário de Classes do Domínio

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

## 2. Diagramas de Classes (Modelagens Disponibilizadas)

### A. Versão SAP PowerDesigner (OOM / UML 2.0 Formal)

*(Arraste o print exportado do PowerDesigner diretamente aqui)*
![Diagrama de Classes - SAP PowerDesigner](link-ou-print-do-powerdesigner.png)

* 📁 **Arquivo nativo do modelo:** [`MinhaRefeicao_Dominio.oom`](../blob/main/docs/MinhaRefeicao_Dominio.oom)

---

### B. Versão Draw.io / Renderização Mermaid

```mermaid
classDiagram
    direction LR

    class Assinante {
        -telefone: String
        -nome: String
        -email: String
        -enderecoEntrega: String
        -preferenciaAlimentar: String
    }

    class PlanoAssinatura {
        -nome: String
        -quantidadeRefeicoes: Integer
        -periodicidade: String
        -valor: Decimal
    }

    class Assinatura {
        -numeroProtocolo: String
        -dataInicio: Date
        -status: String
    }

    class Pedido {
        -numeroPedido: Integer
        -dataPedido: Date
        -dataPrevisaoEntrega: Date
        -status: String
        -valorTotal: Decimal
    }

    class ItemPedido {
        -quantidade: Integer
    }

    class ItemRefeicao {
        -nome: String
        -categoria: String
        -tipoDieta: String
        -disponivel: Boolean
    }

    class Pagamento {
        -idTransacao: String
        -dataHora: DateTime
        -valorPago: Decimal
        -status: String
        -ultimosDigitosCartao: String
    }

    Assinante "1" --> "0..*" Assinatura : contrata >
    PlanoAssinatura "1" <-- "0..*" Assinatura : baseia-se em <
    Assinatura "1" *-- "1..*" Pedido : gera >
    Pedido "1" *-- "1..*" ItemPedido : composto por >
    ItemPedido "0..*" --> "1" ItemRefeicao : referencia >
    Pedido "1" --> "0..1" Pagamento : liquidado por >