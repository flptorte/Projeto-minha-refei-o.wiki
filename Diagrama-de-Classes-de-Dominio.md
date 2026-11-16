**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# 🏛️ Diagrama de Classes de Domínio (v2 Corrigido)

> **Projeto de Software — FCI Mackenzie**  
> **Integrantes:** Felipe Torte Pereira (RA: `10417070`) | Marcelo Kenzo Okamoto (RA: `10439244`)  
> **Cenário:** Assinar Plano de Refeições  

---

## 📌 Quadro Comparativo: Feedback Docente e Correções Aplicadas

| Item Avaliado | Apontamento da Professora (v1) | Correção Implementada nesta Versão (v2) |
| :--- | :--- | :--- |
| **1. Identificação de Classes** | *Faltou validação do celular, código de confirmação, cardápio e operadora de cartão. Preferências e endereço estavam como atributos.* | Modeladas como classes autônomas de domínio: `ValidacaoCelular`, `CodigoConfirmacao`, `Cardapio`, `OperadoraCartao`, `PreferenciaAlimentar` e `EnderecoEntrega`. |
| **2. Identificação de Atributos** | *Faltam atributos para representar as tentativas de validação do código e dados de autorização de pagamento.* | Incluídos em `CodigoConfirmacao` (`tentativasRealizadas`, `maxTentativas = 3`) e `AutorizacaoPagamento` (`codigoAutorizacao`, `nsu`, `motivoRecusa`, `aprovada`). |
| **3. Associações e Sentido de Leitura** | *Rever entre Assinatura/Pedido e Pedido/Pagamento. Não confundir setas de navegabilidade com sentido de leitura.* | Relações renomeadas com sentido de leitura textual (`>`), remoção de setas conceituais indevidas e vínculo do `Pagamento` diretamente à `Assinatura` (que responde pelo valor contratado). |
| **4. Agregação, Composição e Classe Associativa** | *Composição Assinatura/Pedido precisa de justificativa de ciclo de vida. Faltou agregação e classe associativa para itens selecionados.* | 1) `Cardapio` **agrega** (`o--`) `ItemCardapio`. 2) `ItemPedido` formalizada como **Classe Associativa** (`..`) contendo a `quantidade`. 3) Composição `Assinatura *-- Pedido` justificada formalmente pelo ciclo de vida dependente. |
| **5. Notação UML** | *Padronizar notação UML diferenciando composições e sentidos de leitura.* | Notação 100% aderente ao padrão UML 2.0. |

---

## 📊 Diagrama Conceitual de Domínio (Renderização Nativa)

```mermaid
classDiagram
    direction TB

    %% --- 1. IDENTIFICAÇÃO E VALIDAÇÃO ---
    class Assinante {
        -celular: String
        -celularValidado: Boolean
    }

    class ValidacaoCelular {
        -dataHoraInicio: DateTime
        -validado: Boolean
    }

    class CodigoConfirmacao {
        -codigo: String
        -dataHoraEnvio: DateTime
        -dataHoraExpiracao: DateTime
        -tentativasRealizadas: Integer
        -maxTentativas: Integer = 3
        -confirmado: Boolean
    }

    %% --- 2. PREFERÊNCIAS E CATÁLOGO ---
    class PreferenciaAlimentar {
        -id: Integer
        -nome: String
        -descricao: String
    }

    class Cardapio {
        -semanaReferencia: String
    }

    class ItemCardapio {
        -id: Integer
        -nome: String
        -descricao: String
        -categoria: Categoria
        -disponivel: Boolean
    }

    class PlanoAssinatura {
        -id: Integer
        -nome: String
        -quantidadeRefeicoes: Integer
        -periodicidade: String
        -valor: Decimal
    }

    %% --- 3. CONTRATO E PEDIDO ---
    class Assinatura {
        -numero: String
        -dataContratacao: Date
        -status: StatusAssinatura
        -protocolo: String
    }

    class Pedido {
        -numero: String
        -dataPedido: Date
        -dataPrevisaoEntrega: Date
        -status: StatusPedido
    }

    class ItemPedido {
        <<association class>>
        -quantidade: Integer
    }

    class EnderecoEntrega {
        -cep: String
        -logradouro: String
        -numero: String
        -complemento: String
        -cidade: String
    }

    %% --- 4. PAGAMENTO E AUTORIZAÇÃO EXTERNA ---
    class CartaoCredito {
        -numeroMascarado: String
        -nomeTitular: String
        -validade: String
        -bandeira: String
    }

    class Pagamento {
        -id: String
        -dataHora: DateTime
        -valor: Decimal
        -status: StatusPagamento
    }

    class AutorizacaoPagamento {
        -aprovada: Boolean
        -codigoAutorizacao: String
        -nsu: String
        -motivoRecusa: String
        -dataHora: DateTime
    }

    class OperadoraCartao {
        -nomeOperadora: String
    }

    %% --- RELACIONAMENTOS FORMAIS UML CORRIGIDOS ---
    Assinante "1" -- "1..*" ValidacaoCelular : comprova posse via >
    ValidacaoCelular "1" *-- "1..*" CodigoConfirmacao : gera e controla >

    Assinante "1" -- "1..*" PreferenciaAlimentar : declara >
    ItemCardapio "1..*" -- "1..*" PreferenciaAlimentar : atende a >

    Cardapio "1" o-- "1..*" ItemCardapio : agrega >

    Assinante "1" -- "0..*" Assinatura : contrata >
    PlanoAssinatura "1" -- "0..*" Assinatura : especifica <

    Assinatura "1" *-- "1..*" Pedido : gera >
    Assinatura "1" -- "0..1" EnderecoEntrega : entrega em >

    Pedido "1..*" -- "1..*" ItemCardapio : seleciona >
    Pedido .. ItemPedido : documentado por
    ItemCardapio .. ItemPedido : quantificado por

    Assinatura "1" -- "0..*" Pagamento : liquidada por >
    Pagamento "1" -- "1" CartaoCredito : utiliza >
    Pagamento "1" *-- "1" AutorizacaoPagamento : documentado por >
    OperadoraCartao "1" -- "0..*" AutorizacaoPagamento : emite >
```

---

## 📖 Justificativas Formais de Modelagem

### 1. Justificativa de Composição entre Assinatura e Pedido (`Assinatura *-- Pedido`)
O `Pedido` representa o lote específico de refeições a serem entregues no ciclo da `Assinatura`. Existe dependência total de ciclo de vida: o pedido não pode existir sem um contrato ativo e, caso o cliente desista do processo de contratação no FA3, tanto a assinatura quanto o pedido são sumariamente descartados.

### 2. Justificativa de Agregação no Cardápio (`Cardapio o-- ItemCardapio`)
Os pratos e acompanhamentos (`ItemCardapio`) possuem existência própria no acervo culinário da empresa e são reutilizados dinamicamente a cada semana. A destruição ou expiração de um cardápio semanal não acarreta a exclusão dos pratos de sua base.

### 3. Classe Associativa `ItemPedido`
A seleção de marmitas envolve uma relação de muitos-para-muitos (N:M) entre o lote (`Pedido`) e os itens disponíveis (`ItemCardapio`). O atributo `quantidade` pertence exclusivamente à ocorrência da relação, justificando formalmente a criação de `ItemPedido`.

### 4. Vínculo do Pagamento à Assinatura
O pagamento quita o contrato periódico no valor consolidado do plano (Passo 24). As tentativas malsucedidas do FA3 ficam historicamente registradas na assinatura (`0..*`), até que uma transação seja autorizada e o status do pedido passe a Aprovado.
