**Navegação Rápida:** [ 🏠 Home / Protótipo ](Home) &nbsp; | &nbsp; [ 🏛️ Diagrama de Classes ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# 🏛️ Diagrama de Classes de Domínio (UML 2.0)

> **Projeto de Software — FCI Mackenzie**  
> **Aluno:** Felipe Torte Pereira | **RA:** 10417070  
> **Cenário:** Assinar Plano de Refeições  

---

## 📊 Visualização do Modelo de Domínio DrawIO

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

> **Caso o Mermaid não carregue segue a imagem PNG**

<img width="1838" height="629" alt="diagramadeclasses drawio" src="https://github.com/user-attachments/assets/484aaffd-150d-4b29-9380-6ec8280da946" />
