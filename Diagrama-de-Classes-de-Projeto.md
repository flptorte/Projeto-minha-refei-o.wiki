**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# 📐 Diagrama de Classes de Projeto (v2 Corrigido) — Padrão BCE

> **Projeto de Software — FCI Mackenzie**  
> **Integrantes:** Felipe Torte Pereira (RA: `10417070`) | Marcelo Kenzo Okamoto (RA: `10439244`)  

---

## 📌 Quadro Comparativo: Feedback Docente e Correções Aplicadas

| Critério Avaliado | Apontamento da Professora (v1) | Correção Implementada nesta Versão (v2) |
| :--- | :--- | :--- |
| **1. Identificação de Novas Classes** | *Problemas no Diagrama de Sequência propagados para as Classes de Projeto. Faltam coleções e boundaries.* | Adicionadas formalmente as classes de projeto: `TelaAssinatura` (`<<boundary>>`), `ControladorAssinatura` (`<<control>>`), `ServicoSMS`, `OperadoraCartao`, as 5 Coleções (`CadastroAssinantes`, `CatalogoPlanos`, `CatalogoPreferencias`, `Cardapio`, `RegistroAssinaturas`) e a classe utilitária de persistência `ArquivoCSV`. |
| **2. Rastreabilidade de Métodos (DS ↔ DCP)** | *Inconsistência de métodos entre sequência e classes de projeto.* | Todos os métodos identificados nas mensagens do Diagrama de Sequência estão alocados na respectiva classe receptora, com nomes, parâmetros, visibilidade e tipos idênticos. |
| **3. Relacionamentos e Navegabilidade** | *Rever mapeamento de relacionamentos e tipos derivados da sequência.* | 1) A Visão (`TelaAssinatura`) possui associação direcionada com o `ControladorAssinatura`. 2) O controlador possui associações direcionadas com as coleções e boundaries externas, e dependências `<<create>>` com as entidades geradas no fluxo. 3) Persistência desacoplada em CSV utilizada pelas coleções. |

---

## 📊 Diagrama de Classes de Projeto (Renderização Nativa)

```mermaid
classDiagram
    direction TB

    %% =========================================================================
    %% 1. FRONTEIRAS (BOUNDARIES)
    %% =========================================================================
    class TelaAssinatura {
        <<boundary>>
        -controlador: ControladorAssinatura
        -celularInformado: String
        -planoSelecionado: PlanoAssinatura
        +iniciar() void
        +informarCelular(numero: String) void
        +informarCodigo(codigo: String) ResultadoValidacao
        +solicitarNovoCodigo() void
        +selecionarPlano(idPlano: int) void
        +informarPreferencias(idsPreferencias: List~int~) void
        +selecionarItens(categoria: Categoria, selecao: Map~int, int~) boolean
        +confirmarEndereco(cep: String, log: String, num: String, comp: String, cid: String) void
        +informarDadosCartao(num: String, titular: String, val: String, cvv: String) boolean
        +desistirAssinatura() void
        +exibirSolicitacaoCodigo(celular: String) void
        +exibirCodigoInvalido(tentativasRestantes: int) void
        +exibirTentativasEsgotadas() void
        +exibirPlanos(planos: List~PlanoAssinatura~) void
        +solicitarPreferencias(preferencias: List~PreferenciaAlimentar~) void
        +exibirItens(categoria: Categoria, itens: List~ItemCardapio~, limite: int) void
        +exibirLimiteExcedido(categoria: Categoria, limite: int) void
        +exibirResumo(pedido: Pedido) void
        +solicitarEndereco() void
        +exibirPagamento(valorTotal: BigDecimal) void
        +exibirPagamentoRecusado(motivo: String) void
        +exibirConfirmacao(assinatura: Assinatura) void
        +exibirEncerramento() void
    }

    class ServicoSMS {
        <<boundary>>
        -saida: PrintStream
        -ultimoCodigoEnviado: String
        +enviarCodigo(celular: String, codigo: String) boolean
        +getUltimoCodigoEnviado() String
    }

    class OperadoraCartao {
        <<boundary>>
        +solicitarAutorizacao(cartao: CartaoCredito, valor: BigDecimal) AutorizacaoPagamento
    }

    %% =========================================================================
    %% 2. CONTROLADOR (CONTROLLER)
    %% =========================================================================
    class ControladorAssinatura {
        <<control>>
        -cadastroAssinantes: CadastroAssinantes
        -catalogoPlanos: CatalogoPlanos
        -catalogoPreferencias: CatalogoPreferencias
        -cardapio: Cardapio
        -registroAssinaturas: RegistroAssinaturas
        -servicoSMS: ServicoSMS
        -operadoraCartao: OperadoraCartao
        -assinante: Assinante
        -validacao: ValidacaoCelular
        -assinatura: Assinatura
        +solicitarCodigo(celular: String) void
        +validarCodigo(codigo: String) ResultadoValidacao
        +obterTentativasRestantes() int
        +solicitarNovoCodigo() void
        +listarPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano: int) List~PreferenciaAlimentar~
        +registrarPreferencias(idsPreferencias: List~int~) void
        +listarItens(categoria: Categoria) List~ItemCardapio~
        +adicionarItens(categoria: Categoria, selecao: Map~int, int~) boolean
        +obterResumoPedido() Pedido
        +registrarEndereco(cep: String, log: String, num: String, comp: String, cid: String) BigDecimal
        +efetuarPagamento(num: String, titular: String, val: String, cvv: String) AutorizacaoPagamento
        +encerrarSemAtivacao() void
        +obterAssinatura() Assinatura
    }

    %% =========================================================================
    %% 3. COLEÇÕES E PERSISTÊNCIA (COLLECTIONS & PERSISTENCE)
    %% =========================================================================
    class ArquivoCSV {
        -arquivo: Path
        -cabecalho: String
        +lerRegistros() List~String[]~
        +substituirRegistros(indiceChave: int, chave: String, novos: List~String[]~) void
    }

    class CadastroAssinantes {
        <<collection>>
        -arquivo: ArquivoCSV
        -assinantes: Map~String, Assinante~
        +buscarPorCelular(celular: String) Assinante
        +salvar(assinante: Assinante) void
    }

    class CatalogoPlanos {
        <<collection>>
        -planos: List~PlanoAssinatura~
        +listarPlanosDisponiveis() List~PlanoAssinatura~
        +buscarPlano(idPlano: int) PlanoAssinatura
    }

    class CatalogoPreferencias {
        <<collection>>
        -preferencias: Map~int, PreferenciaAlimentar~
        +listarPreferencias() List~PreferenciaAlimentar~
        +buscarPreferencias(ids: List~int~) List~PreferenciaAlimentar~
    }

    class Cardapio {
        <<collection>>
        -semanaReferencia: String
        -itens: Map~int, ItemCardapio~
        +listarItens(cat: Categoria, prefs: List~PreferenciaAlimentar~) List~ItemCardapio~
        +buscarItem(idItem: int) ItemCardapio
    }

    class RegistroAssinaturas {
        <<collection>>
        -arquivoAssinaturas: ArquivoCSV
        -arquivoPedidos: ArquivoCSV
        -arquivoItens: ArquivoCSV
        -arquivoEnderecos: ArquivoCSV
        -arquivoPagamentos: ArquivoCSV
        +salvar(assinatura: Assinatura) void
    }

    %% =========================================================================
    %% 4. ENTIDADES DE DOMÍNIO (ENTITIES)
    %% =========================================================================
    class Assinante {
        <<entity>>
        -celular: String
        -celularValidado: boolean
        -preferencias: List~PreferenciaAlimentar~
        -enderecos: List~EnderecoEntrega~
        +confirmarCelular() void
        +registrarPreferencias(novas: List~PreferenciaAlimentar~) void
        +adicionarEndereco(endereco: EnderecoEntrega) void
        +isCelularValidado() boolean
    }

    class ValidacaoCelular {
        <<entity>>
        -dataHoraInicio: LocalDateTime
        -codigos: List~CodigoConfirmacao~
        -validado: boolean
        +gerarCodigo() CodigoConfirmacao
        +validar(codigoInformado: String) ResultadoValidacao
        +getTentativasRestantes() int
        +getCodigoAtual() CodigoConfirmacao
        +isValidado() boolean
    }

    class CodigoConfirmacao {
        <<entity>>
        -codigo: String
        -dataHoraEnvio: LocalDateTime
        -dataHoraExpiracao: LocalDateTime
        -tentativasRealizadas: int
        -confirmado: boolean
        +conferir(codigoInformado: String) boolean
        +tentativasEsgotadas() boolean
        +estaExpirado() boolean
        +getTentativasRestantes() int
        +getCodigo() String
    }

    class PreferenciaAlimentar {
        <<entity>>
        -id: int
        -nome: String
        -descricao: String
        +getId() int
        +getNome() String
        +getDescricao() String
    }

    class PlanoAssinatura {
        <<entity>>
        -id: int
        -nome: String
        -quantidadeRefeicoes: int
        -periodicidade: String
        -valor: BigDecimal
        +getLimiteRefeicoes() int
        +getValor() BigDecimal
    }

    class ItemCardapio {
        <<entity>>
        -id: int
        -nome: String
        -descricao: String
        -categoria: Categoria
        -preferenciasAtendidas: List~PreferenciaAlimentar~
        -disponivel: boolean
        +atende(preferencias: List~PreferenciaAlimentar~) boolean
        +getCategoria() Categoria
    }

    class Assinatura {
        <<entity>>
        -numero: String
        -dataContratacao: LocalDate
        -status: StatusAssinatura
        -protocolo: String
        -endereco: EnderecoEntrega
        -pedidos: List~Pedido~
        -pagamentos: List~Pagamento~
        +verificarLimite(quantidade: int) boolean
        +definirEndereco(endereco: EnderecoEntrega) void
        +aguardarPagamento() void
        +calcularValorTotal() BigDecimal
        +registrarPagamento(pagamento: Pagamento) void
        +ativar() String
        +cancelar() void
        +getPedido() Pedido
    }

    class Pedido {
        <<entity>>
        -numero: String
        -dataPedido: LocalDate
        -dataPrevisaoEntrega: LocalDate
        -status: StatusPedido
        -itens: List~ItemPedido~
        +adicionarItem(item: ItemCardapio, quantidade: int) void
        +aprovar() void
        +cancelar() void
        +getQuantidade(categoria: Categoria) int
        +getItens() List~ItemPedido~
    }

    class ItemPedido {
        <<association class>>
        -item: ItemCardapio
        -quantidade: int
        +acrescentar(adicional: int) void
        +getQuantidade() int
    }

    class EnderecoEntrega {
        <<entity>>
        -cep: String
        -logradouro: String
        -numero: String
        -complemento: String
        -cidade: String
    }

    class CartaoCredito {
        <<entity>>
        -numero: String
        -nomeTitular: String
        -validade: String
        -cvv: String
        +getNumeroMascarado() String
        +getBandeira() String
    }

    class AutorizacaoPagamento {
        <<entity>>
        -aprovada: boolean
        -codigoAutorizacao: String
        -nsu: String
        -motivoRecusa: String
        -dataHora: LocalDateTime
        +isAprovada() boolean
    }

    class Pagamento {
        <<entity>>
        -id: String
        -valor: BigDecimal
        -dataHora: LocalDateTime
        -cartao: CartaoCredito
        -autorizacao: AutorizacaoPagamento
        -status: StatusPagamento
        +isAprovado() boolean
    }

    %% =========================================================================
    %% 5. RELACIONAMENTOS ARQUITETURAIS E DE DOMÍNIO
    %% =========================================================================
    TelaAssinatura --> ControladorAssinatura : aciona
    ControladorAssinatura --> ServicoSMS : delega envio
    ControladorAssinatura --> OperadoraCartao : solicita autorização
    ControladorAssinatura --> CadastroAssinantes : pesquisa / persiste
    ControladorAssinatura --> CatalogoPlanos : consulta
    ControladorAssinatura --> CatalogoPreferencias : consulta
    ControladorAssinatura --> Cardapio : pesquisa
    ControladorAssinatura --> RegistroAssinaturas : persiste

    CadastroAssinantes ..> ArquivoCSV : usa
    RegistroAssinaturas ..> ArquivoCSV : usa

    %% Dependências de criação direta (<<create>>) do Controlador
    ControladorAssinatura ..> ValidacaoCelular : <<create>>
    ControladorAssinatura ..> Assinatura : <<create>>
    ControladorAssinatura ..> EnderecoEntrega : <<create>>
    ControladorAssinatura ..> CartaoCredito : <<create>>
    ControladorAssinatura ..> Pagamento : <<create>>

    %% Estrutura de Domínio
    Assinante "1" -- "1..*" ValidacaoCelular : comprova via >
    ValidacaoCelular "1" *-- "1..*" CodigoConfirmacao : compõe >
    Assinante "1" -- "1..*" PreferenciaAlimentar : possui >
    Cardapio "1" o-- "1..*" ItemCardapio : agrega >
    ItemCardapio "1..*" -- "1..*" PreferenciaAlimentar : compatível com >

    Assinante "1" -- "0..*" Assinatura : contrata >
    PlanoAssinatura "1" -- "0..*" Assinatura : parametriza <
    Assinatura "1" *-- "1..*" Pedido : compõe >
    Assinatura "1" -- "0..1" EnderecoEntrega : envia para >
    Assinatura "1" -- "0..*" Pagamento : liquidada por >

    Pedido "1..*" -- "1..*" ItemCardapio : inclui >
    Pedido .. ItemPedido : documentado por
    ItemCardapio .. ItemPedido : quantificado por

    Pagamento "1" -- "1" CartaoCredito : utiliza >
    Pagamento "1" *-- "1" AutorizacaoPagamento : possui >
    OperadoraCartao ..> AutorizacaoPagamento : <<create>>
```
