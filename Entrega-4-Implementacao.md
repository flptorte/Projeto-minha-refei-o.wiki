**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# 💻 Entrega 4 — Implementação em Java do Cenário do Caso de Uso (20% N2)

> **Projeto de Software — FCI Mackenzie**  
> **Integrantes:** Felipe Torte Pereira (RA: `10417070`) | Marcelo Kenzo Okamoto (RA: `10439244`)  
> **Professora:** Dra. Ana Claudia Rossi  

---

## 🎯 Objetivo da Entrega

Traduzir o modelo dinâmico do sistema (**Diagrama de Sequência UML**) em uma implementação prática em Java, garantindo correspondência estrita 1:1 entre o comportamento modelado e o código produzido. A solução contempla todas as camadas arquiteturais do padrão **BCE (Boundary-Control-Entity)** e persiste seus dados em **arquivos CSV**.

---

## 🏗️ Camadas Arquiteturais e Correspondência no Código

### 1. Camada de Fronteira (`<<boundary>>`)
Responsável pela interação com atores externos (humanos ou serviços integrados):
* **`TelaAssinatura`**: Representa a visão (View), simulando em console interativo as **8 telas do protótipo de alta fidelidade**. Não contém regras de negócio: recebe as ações do cliente e delega ao controlador.
* **`ServicoSMS`**: Simula a fronteira de mensageria OTP para autenticação em dois fatores.
* **`OperadoraCartao`**: Simula o gateway de adquirência bancária para autorização síncrona de cartões.

### 2. Camada de Controle (`<<control>>`)
* **`ControladorAssinatura`**: Orquestrador do caso de uso "Assinar Plano de Refeições". Recebe os estímulos da tela, consulta coleções, comanda o ciclo de vida das entidades e devolve DTOs e entidades para renderização.

### 3. Camada de Coleção (`<<collection>>`)
Gerencia o ciclo de vida e pesquisa em memória das entidades com persistência síncrona em CSV:
* **`CadastroAssinantes`**: Localiza e salva clientes validados.
* **`CatalogoPlanos`**: Lista planos de assinatura ativos.
* **`CatalogoPreferencias`**: Lista restrições nutricionais cadastradas.
* **`Cardapio`**: Agrega pratos semanais e aplica filtros dietéticos.
* **`RegistroAssinaturas`**: Repositório central de assinaturas, pedidos, itens, endereços e pagamentos.

### 4. Camada de Entidade (`<<entity>>`)
Representa as regras de negócio intrínsecas e dados do domínio:
* `Assinante`, `ValidacaoCelular`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `ItemCardapio`, `Assinatura`, `Pedido`, `ItemPedido` (*classe associativa*), `EnderecoEntrega`, `CartaoCredito`, `AutorizacaoPagamento`, `Pagamento`.

### 5. Camada de Persistência
* **`ArquivoCSV`**: Manipulador de arquivos delimitados por ponto-e-vírgula (`;`), permitindo leitura e abertura direta no Microsoft Excel ou LibreOffice Calc.

---

## 🔍 Matriz de Rastreabilidade Rigorosa (Sequência ↔ Classes de Projeto ↔ Java)

| Passo do Caso de Uso | Estímulo no Diagrama de Sequência | Método nas Classes de Projeto | Classe e Método em Java | Linha / Arquivo |
| :---: | :--- | :--- | :--- | :--- |
| **Passo 1** | `informarCelular(numero)` | `TelaAssinatura.informarCelular(numero)` | `TelaAssinatura.informarCelular` | [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java) |
| **Passo 2** | `solicitarCodigo(numero)` | `ControladorAssinatura.solicitarCodigo(numero)` | `ControladorAssinatura.solicitarCodigo` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passo 2** | `<<create>>() / enviarCodigo()` | `ServicoSMS.enviarCodigo(cel, cod)` | `ServicoSMS.enviarCodigo` | [`ServicoSMS.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/ServicoSMS.java) |
| **Passo 3** | `informarCodigo(codigo)` | `TelaAssinatura.informarCodigo(codigo)` | `TelaAssinatura.informarCodigo` | [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java) |
| **Passo 4** | `validar(codigo)` | `ValidacaoCelular.validar(codigo)` | `ValidacaoCelular.validar` | [`ValidacaoCelular.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/entity/ValidacaoCelular.java) |
| **FA1.1 - FA1.3** | `exibirCodigoInvalido(rest)` | `TelaAssinatura.exibirCodigoInvalido(rest)` | `TelaAssinatura.exibirCodigoInvalido` | [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java) |
| **FA1.5** | `solicitarNovoCodigo()` | `ControladorAssinatura.solicitarNovoCodigo()` | `ControladorAssinatura.solicitarNovoCodigo` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passo 5** | `listarPlanosDisponiveis()` | `CatalogoPlanos.listarPlanosDisponiveis()` | `CatalogoPlanos.listarPlanosDisponiveis` | [`CatalogoPlanos.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/collection/CatalogoPlanos.java) |
| **Passo 6** | `selecionarPlano(idPlano)` | `ControladorAssinatura.selecionarPlano(id)` | `ControladorAssinatura.selecionarPlano` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passo 7-9** | `registrarPreferencias(ids)` | `ControladorAssinatura.registrarPreferencias(ids)` | `ControladorAssinatura.registrarPreferencias` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passo 10,13,16**| `listarItens(categoria)` | `Cardapio.listarItens(cat, prefs)` | `Cardapio.listarItens` | [`Cardapio.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/collection/Cardapio.java) |
| **Passos 11-18** | `adicionarItens(cat, selecao)`| `ControladorAssinatura.adicionarItens(cat, map)` | `ControladorAssinatura.adicionarItens` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **FA2.1 - FA2.3** | `verificarLimite(quantidade)` | `Assinatura.verificarLimite(qtd)` | `Assinatura.verificarLimite` | [`Assinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/entity/Assinatura.java) |
| **Passo 19** | `obterResumoPedido()` | `ControladorAssinatura.obterResumoPedido()` | `ControladorAssinatura.obterResumoPedido` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passos 20-22** | `registrarEndereco(...)` | `ControladorAssinatura.registrarEndereco(...)` | `ControladorAssinatura.registrarEndereco` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passos 23-24** | `aguardarPagamento()` | `Assinatura.aguardarPagamento()` | `Assinatura.aguardarPagamento` | [`Assinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/entity/Assinatura.java) |
| **Passos 25-27** | `solicitarAutorizacao(...)` | `OperadoraCartao.solicitarAutorizacao(...)` | `OperadoraCartao.solicitarAutorizacao` | [`OperadoraCartao.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/OperadoraCartao.java) |
| **FA3.1 - FA3.4** | `exibirPagamentoRecusado(msg)`| `TelaAssinatura.exibirPagamentoRecusado(msg)` | `TelaAssinatura.exibirPagamentoRecusado` | [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java) |
| **FA3.6** | `encerrarSemAtivacao()` | `ControladorAssinatura.encerrarSemAtivacao()` | `ControladorAssinatura.encerrarSemAtivacao` | [`ControladorAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/control/ControladorAssinatura.java) |
| **Passos 28-30** | `ativar()` / `aprovar()` | `Assinatura.ativar()` / `Pedido.aprovar()` | `Assinatura.ativar` e `Pedido.aprovar` | [`Assinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/entity/Assinatura.java) |
| **Passos 31-32** | `exibirConfirmacao(ass)` | `TelaAssinatura.exibirConfirmacao(ass)` | `TelaAssinatura.exibirConfirmacao` | [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java) |

---

## 🛠️ Meio de Persistência em Arquivo (CSV)

Os arquivos de dados residem no diretório [`implementacao/dados/`](../tree/main/implementacao/dados):

1. **`planos.csv`**: Armazena id, nome, quantidade de refeições, periodicidade e valor.
2. **`preferencias.csv`**: Armazena id, nome e descrição dos perfis dietéticos.
3. **`cardapio.csv`**: Armazena os itens disponíveis, categoria culinária e preferências compatíveis.
4. **`assinantes.csv`**: Registra celulares cadastrados, flag de validação e lista de preferências.
5. **`assinaturas.csv`**: Registra contratos de assinatura, datas, status (`EM_ELABORACAO`, `AGUARDANDO_PAGAMENTO`, `ATIVA`, `CANCELADA`) e número de protocolo.
6. **`pedidos.csv`**: Registra os lotes de refeições com data e previsão de entrega calculada.
7. **`itens_pedido.csv`**: Registra a classe associativa com pratos e quantidades selecionadas.
8. **`enderecos.csv`**: Registra endereços de entrega validados.
9. **`pagamentos.csv`**: Registra transações com dados mascarados, status e código de autorização da operadora.

---

## 💻 Como Compilar e Testar

### 1. Execução Direta via Scripts
* No Windows: executar `implementacao/executar.bat`
* No Linux/macOS: `./implementacao/executar.sh`

### 2. Bateria de Testes Automatizados de Aceitação
Para validar a conformidade de todos os fluxos sem necessidade de digitação:
* No Windows: executar `implementacao/testar.bat`

Output obtido na validação automatizada:
```text
======================================================================
 BATERIA DE TESTES DE INTEGRAÇÃO - CENÁRIOS DE CASO DE USO (BCE) 
======================================================================

[TESTE 1] Executando Fluxo Principal (Caminho Feliz completo - Passos 1 a 32)...
  ✔ Fluxo Principal aprovado! Protocolo gerado: MR-2026-8766

[TESTE 2] Executando FA1: Código inválido na 1ª tentativa, sucesso na 2ª...
  ✔ FA1 (Retry com Sucesso) aprovado!

[TESTE 3] Executando FA1: 3 tentativas inválidas -> Solicitação de novo código...
  ✔ FA1 (Limite de 3 Tentativas e Novo Código) aprovado!

[TESTE 4] Executando FA2: Quantidade de refeições acima do limite do plano...
  ✔ FA2 (Barragem de Limite e Ajuste) aprovado!

[TESTE 5] Executando FA3: Cartão recusado pela operadora, troca e aprovação...
  ✔ FA3 (Recusa, Retenção em Aguardando Pagamento e Sucesso) aprovado!

[TESTE 6] Executando FA3: Cartão recusado e cliente opta por desistir...
  ✔ FA3 (Desistência e Encerramento sem Ativação) aprovado!

>>> TODOS OS TESTES PASSARAM COM SUCESSO! 100% DE CONFORMIDADE! <<<
```
