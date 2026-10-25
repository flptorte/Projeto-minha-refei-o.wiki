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
    direction TB

    class Assinante {
        -telefone: String
        -nome: String
        -email: String
    }

    class ValidacaoSMS {
        -codigo: String
        -dataHoraEnvio: DateTime
        -dataHoraExpiracao: DateTime
        -quantidadeTentativas: Integer
        -validado: Boolean
    }

    class Endereco {
        -logradouro: String
        -numero: String
        -bairro: String
        -cep: String
        -cidade: String
        -complemento: String
    }

    class PreferenciaAlimentar {
        -tipo: String
        -descricao: String
        -restricoes: String
    }

    class PlanoAssinatura {
        -nome: String
        -quantidadeRefeicoes: Integer
        -periodicidade: String
        -valor: Decimal
    }

    class CardapioSemanal {
        -semanaReferencia: String
        -dataInicio: Date
        -dataFim: Date
        -ativo: Boolean
    }

    class ItemRefeicao {
        -nome: String
        -categoria: String
        -tipoDieta: String
        -disponivel: Boolean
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
        <<association class>>
        -quantidade: Integer
    }

    class Pagamento {
        -idTransacao: String
        -dataHora: DateTime
        -valorPago: Decimal
        -status: String
        -numeroCartaoMascarado: String
        -nomeTitular: String
        -dataValidade: String
        -codigoAutorizacao: String
    }

    class OperadoraCartaoCredito {
        -codigoGateway: String
        -nomeOperadora: String
    }

    %% Relacionamentos Formais UML
    Assinante "1" *-- "1..*" ValidacaoSMS : valida com >
    Assinante "1" *-- "1..*" Endereco : possui >
    Assinante "1" -- "1..*" PreferenciaAlimentar : registra >
    Assinante "1" -- "0..*" Assinatura : contrata >
    
    PlanoAssinatura "1" -- "0..*" Assinatura : rege <
    
    CardapioSemanal "1" o-- "1..*" ItemRefeicao : agrega >
    
    Assinatura "1" *-- "1..*" Pedido : gera >
    Assinatura "1" -- "0..1" Pagamento : liquidada por >
    
    Pedido "1..*" -- "1..*" ItemRefeicao : contem >
    (Pedido, ItemRefeicao) .. ItemPedido
    
    Pagamento "0..*" -- "1" OperadoraCartaoCredito : processado por >
> **Caso o Mermaid não carregue segue a imagem PNG**

<img width="1838" height="629" alt="diagramadeclasses drawio" src="https://github.com/user-attachments/assets/484aaffd-150d-4b29-9380-6ec8280da946" />
