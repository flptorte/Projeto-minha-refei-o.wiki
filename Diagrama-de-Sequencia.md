**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# ⚡ Diagrama de Sequência (v2 Corrigido) — Cenário: Assinar Plano de Refeições

> **Projeto de Software — FCI Mackenzie**  
> **Integrantes:** Felipe Torte Pereira (RA: `10417070`) | Marcelo Kenzo Okamoto (RA: `10439244`)  

---

## 📌 Quadro Comparativo: Feedback Docente e Correções Aplicadas

| Critério Avaliado | Apontamento da Professora (v1) | Correção Implementada nesta Versão (v2) |
| :--- | :--- | :--- |
| **1. Estímulos do Ator** | *Nomes não adequados no estímulo.* | Renomeados com verbos de negócio precisos (`informarCelular`, `informarCodigo`, `selecionarPlano`, `informarPreferencias`, `selecionarItens`, `confirmarEndereco`, `informarDadosCartao`, `desistirAssinatura`). |
| **2. Objetos Envolvidos (BCE)** | *Faltam objetos relevantes (coleções, Prato, Entrega, Endereço...). Violação do padrão BCE.* | 1) Inclusão das coleções: `CadastroAssinantes`, `CatalogoPlanos`, `CatalogoPreferencias`, `Cardapio` e `RegistroAssinaturas`. 2) Respeito estrito ao BCE: a visão só dialoga com o Controlador; entidades e coleções não acessam a interface. |
| **3. Distribuição de Estímulos e `<<create>>`** | *Faltam objetos, estímulos e mensagens `<<create>>` explícitas.* | Inclusão de `<<create>>` explícitos para `ValidacaoCelular`, `CodigoConfirmacao`, `Assinante`, `Assinatura`, `Pedido`, `ItemPedido`, `EnderecoEntrega`, `CartaoCredito`, `AutorizacaoPagamento` e `Pagamento`. |
| **4. Assinatura de Métodos e Retornos** | *Faltam mensagens e tipagem nas assinaturas.* | Todos os métodos agora possuem assinatura completa, tipos consistentes e retornos mapeados 1:1 com o código Java. |
| **5. Fluxos Alternativos (FA1, FA2, FA3)** | *Incompletos ou não representados com clareza.* | 1) **FA1**: Loop com até 3 tentativas e fallback para solicitação de novo código. 2) **FA2**: Bloqueio de seleção superior à cota do plano. 3) **FA3**: Recusa bancária, retenção em `Aguardando Pagamento`, troca de cartão ou desistência formal. |

---

## 📊 Diagrama de Sequência (Renderização Nativa)

```mermaid
sequenceDiagram
    autonumber
    actor A as :Assinante
    participant Tela as <<boundary>><br/>:TelaAssinatura
    participant Ctrl as <<control>><br/>:ControladorAssinatura
    participant CadCli as <<collection>><br/>:CadastroAssinantes
    participant Cli as <<entity>><br/>:Assinante
    participant V as <<entity>><br/>:ValidacaoCelular
    participant Cod as <<entity>><br/>:CodigoConfirmacao
    participant SMS as <<boundary>><br/>:ServicoSMS
    participant ColP as <<collection>><br/>:CatalogoPlanos
    participant ColPref as <<collection>><br/>:CatalogoPreferencias
    participant Ass as <<entity>><br/>:Assinatura
    participant Card as <<collection>><br/>:Cardapio
    participant Ped as <<entity>><br/>:Pedido
    participant EndEnt as <<entity>><br/>:EnderecoEntrega
    participant RegAss as <<collection>><br/>:RegistroAssinaturas
    participant Op as <<boundary>><br/>:OperadoraCartao
    participant Pag as <<entity>><br/>:Pagamento

    %% Bloco 1: Validação de Celular e SMS (Passos 1 a 4 + FA1)
    rect rgb(240, 245, 255)
    note right of A: 1. Autenticação OTP via SMS (Passos 1 a 4 + FA1)
    A->>Tela: informarCelular(numero)
    Tela->>Ctrl: solicitarCodigo(numero)
    Ctrl->>CadCli: assinante := buscarPorCelular(numero)
    opt [assinante não cadastrado]
        Ctrl-->>Cli: <<create>>(numero)
    end
    Ctrl-->>V: <<create>>(assinante)
    Ctrl->>V: codigo := gerarCodigo()
    V-->>Cod: <<create>>()
    Ctrl->>SMS: enviarCodigo(numero, codigo.getCodigo())
    Ctrl-->>Tela: solicitarCodigo()
    Tela-->>A: exibirSolicitacaoCodigo(numero)

    loop [Validação de Código / FA1: até 3 tentativas]
        A->>Tela: informarCodigo(codigo)
        Tela->>Ctrl: resultado := validarCodigo(codigo)
        Ctrl->>V: resultado := validar(codigo)
        V->>Cod: conferir(codigo)
        alt [código inválido e tentativas < 3 (FA1.1 - FA1.3)]
            Ctrl->>V: rest := getTentativasRestantes()
            Ctrl-->>Tela: exibirCodigoInvalido(rest)
            Tela-->>A: exibirAlertaErro(rest)
        else [tentativas esgotadas = 3 (FA1.5)]
            Ctrl-->>Tela: exibirTentativasEsgotadas()
            Tela-->>A: exibirEncerramentoValidacao()
            A->>Tela: solicitarNovoCodigo()
            Tela->>Ctrl: solicitarNovoCodigo()
            Ctrl->>V: codigo := gerarCodigo()
            V-->>Cod: <<create>>()
            Ctrl->>SMS: enviarCodigo(numero, codigo.getCodigo())
        else [código válido (Passo 4 / FA1.4)]
            Ctrl->>Cli: confirmarCelular()
            Ctrl->>CadCli: salvar(assinante)
            Ctrl->>ColP: planos := listarPlanosDisponiveis()
            Ctrl-->>Tela: exibirPlanos(planos)
            Tela-->>A: exibirPlanosDisponiveis(planos)
        end
    end
    end

    %% Bloco 2: Seleção de Plano e Preferências (Passos 5 a 9)
    rect rgb(245, 255, 245)
    note right of A: 2. Seleção de Plano e Preferências (Passos 5 a 9)
    A->>Tela: selecionarPlano(idPlano)
    Tela->>Ctrl: preferencias := selecionarPlano(idPlano)
    Ctrl->>ColP: plano := buscarPlano(idPlano)
    Ctrl-->>Ass: <<create>>(assinante, plano)
    Ass-->>Ped: <<create>>(numeroPedido)
    Ctrl->>ColPref: preferencias := listarPreferencias()
    Ctrl-->>Tela: solicitarPreferencias(preferencias)
    Tela-->>A: exibirOpcoesPreferencias(preferencias)

    A->>Tela: informarPreferencias(idsPreferencias)
    Tela->>Ctrl: registrarPreferencias(idsPreferencias)
    Ctrl->>ColPref: prefs := buscarPreferencias(idsPreferencias)
    Ctrl->>Cli: registrarPreferencias(prefs)
    Ctrl->>CadCli: salvar(assinante)
    Ctrl-->>Tela: confirmarRegistroPreferencias()
    end

    %% Bloco 3: Montagem das Marmitas por Categoria (Passos 10 a 19 + FA2)
    rect rgb(255, 250, 240)
    note right of A: 3. Montagem do Pedido por Categoria (Passos 10 a 19 + FA2)
    loop [Para cada Categoria: Pratos Principais, Acompanhamentos, Sobremesas]
        Tela->>Ctrl: itens := listarItens(categoria)
        Ctrl->>Card: itens := listarItens(categoria, assinante.getPreferencias())
        Ctrl-->>Tela: exibirItens(categoria, itens, limite)
        Tela-->>A: exibirOpcoesCardapio(categoria, itens)

        A->>Tela: selecionarItens(categoria, selecao)
        Tela->>Ctrl: ok := adicionarItens(categoria, selecao)
        Ctrl->>Ass: ok := verificarLimite(qtdTotal)
        alt [quantidade > limite do plano (FA2)]
            Ctrl-->>Tela: false (limite excedido)
            Tela-->>A: exibirLimiteExcedido(categoria, limite)
        else [quantidade dentro do limite]
            loop [para cada item selecionado]
                Ctrl->>Card: item := buscarItem(idItem)
                Ctrl->>Ped: adicionarItem(item, quantidade)
                Ped-->>Ped: <<create>> ItemPedido(item, quantidade)
            end
            Ctrl-->>Tela: true (itens adicionados)
        end
    end
    Tela->>Ctrl: pedido := obterResumoPedido()
    Ctrl-->>Tela: pedido
    Tela-->>A: exibirResumoPedido(pedido)
    end

    %% Bloco 4: Endereço de Entrega (Passos 20 a 24)
    rect rgb(255, 245, 245)
    note right of A: 4. Endereço e Transição para Aguardando Pagamento (Passos 20 a 24)
    Tela-->>A: solicitarEndereco()
    A->>Tela: confirmarEndereco(cep, logradouro, numero, complemento, cidade)
    Tela->>Ctrl: valorTotal := registrarEndereco(cep, logradouro, numero, compl, cidade)
    Ctrl-->>EndEnt: <<create>>(cep, logradouro, numero, compl, cidade)
    Ctrl->>Cli: adicionarEndereco(EndEnt)
    Ctrl->>Ass: definirEndereco(EndEnt)
    Ctrl->>Ass: aguardarPagamento()
    Ctrl->>RegAss: salvar(Ass)
    Ctrl->>Ass: valorTotal := calcularValorTotal()
    Ctrl-->>Tela: exibirPagamento(valorTotal)
    Tela-->>A: exibirTelaPagamento(valorTotal)
    end

    %% Bloco 5: Gateway de Pagamento e Ativação (Passos 25 a 32 + FA3)
    rect rgb(240, 255, 250)
    note right of A: 5. Pagamento e Ativação (Passos 25 a 32 + FA3)
    loop [Processamento do Pagamento / FA3]
        A->>Tela: informarDadosCartao(num, titular, validade, cvv)
        Tela->>Ctrl: autorizacao := efetuarPagamento(num, titular, validade, cvv)
        Ctrl-->>Cartao: <<create>>(num, titular, validade, cvv)
        Ctrl->>Ass: valor := calcularValorTotal()
        Ctrl->>Op: autorizacao := solicitarAutorizacao(Cartao, valor)
        Op-->>AutorizacaoPagamento: <<create>>(aprovada, cod, nsu, motivo)
        Ctrl-->>Pag: <<create>>(valor, Cartao, autorizacao)
        Ctrl->>Ass: registrarPagamento(Pag)

        alt [pagamento recusado (FA3.1)]
            Ctrl->>RegAss: salvar(Ass)
            Ctrl-->>Tela: exibirPagamentoRecusado(motivo)
            Tela-->>A: exibirErroPagamento(motivo)
            opt [cliente opta por desistir (FA3.6)]
                A->>Tela: desistirAssinatura()
                Tela->>Ctrl: encerrarSemAtivacao()
                Ctrl->>Ass: cancelar()
                Ass->>Ped: cancelar()
                Ctrl->>RegAss: salvar(Ass)
                Ctrl-->>Tela: exibirEncerramento()
                Tela-->>A: exibirProcessoEncerrado()
            end
        else [pagamento autorizado (Passo 27)]
            Ctrl->>Ass: protocolo := ativar()
            Ass->>Ped: aprovar()
            Ctrl->>RegAss: salvar(Ass)
            Ctrl->>Ctrl: obterAssinatura()
            Ctrl-->>Tela: exibirConfirmacao(Ass)
            Tela-->>A: exibirConfirmacaoAtivacao(protocolo, dataEntrega)
        end
    end
    end
```
