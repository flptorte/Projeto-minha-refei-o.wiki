**Navegação Rápida:** [ 🏠 Home ](Home) &nbsp; | &nbsp; [ 🏛️ Modelo de Domínio ](Diagrama-de-Classes-de-Dominio) &nbsp; | &nbsp; [ ⚡ Diagrama de Sequência ](Diagrama-de-Sequencia) &nbsp; | &nbsp; [ 📐 Diagrama de Classes de Projeto ](Diagrama-de-Classes-de-Projeto) &nbsp; | &nbsp; [ 💻 Implementação Java (Entrega 4) ](Entrega-4-Implementacao) &nbsp; | &nbsp; [ ✅ Checklist ](Checklist-Autoavaliacao) &nbsp; | &nbsp; [ 📦 Repositório ](../)

---

# ✅ Checklist de Autoavaliação Oficial Preenchido

> **Diagramas de Sequência e de Classes de Projeto / Implementação** | 20% da nota N2  
> **Projeto:** Minha Refeição – Serviço de Assinatura de Marmitas  
> **Grupo:** Felipe Torte Pereira (RA: `10417070`) e Marcelo Kenzo Okamoto (RA: `10439244`)  
> **Cenário de uso:** Assinar Plano de Refeições  
> **Data:** 15/11/2026  

---

### 1. Estímulos do ator e respostas do sistema (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| Cada ação do ator prevista no cenário aparece como mensagem ou interação correspondente. | ☑ **Sim** ☐ Parcial ☐ Não | [Diagrama de Sequência](Diagrama-de-Sequencia): Estímulos nomeados explicitamente (`informarCelular`, `informarCodigo`, `selecionarPlano`, `selecionarItens`...). |
| O sistema responde a cada estímulo, inclusive nas condições de erro previstas. | ☑ **Sim** ☐ Parcial ☐ Não | Respostas modeladas e implementadas na [`TelaAssinatura.java`](../tree/main/implementacao/src/br/mackenzie/minharefeicao/boundary/TelaAssinatura.java): `exibirCodigoInvalido`, `exibirLimiteExcedido`, `exibirPagamentoRecusado`. |
| As interações estão na ordem do cenário de uso e correspondem ao protótipo. | ☑ **Sim** ☐ Parcial ☐ Não | Ordem sequencial idêntica aos 32 passos e às 8 telas do protótipo PowerPoint. |

**Pontuação estimada do critério:** `1,0 / 1,0`

---

### 2. Objetos envolvidos na resposta aos estímulos (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| As lifelines representam instâncias/objetos pertinentes ao cenário, com nomes e tipos claros. | ☑ **Sim** ☐ Parcial ☐ Não | [Diagrama de Sequência](Diagrama-de-Sequencia): lifelines rotuladas com estereótipos explícitos (`:TelaAssinatura`, `:ControladorAssinatura`, `:Assinante`...). |
| Foram identificados objetos de interface (boundary), controle (control) e domínio (entity), quando necessários. | ☑ **Sim** ☐ Parcial ☐ Não | Pacotes separados: `boundary`, `control`, `collection` e `entity`. |
| Cada objeto tem uma responsabilidade justificável; não há objetos supérfluos. | ☑ **Sim** ☐ Parcial ☐ Não | Padrão arquitetural BCE rigorosamente aplicado. |
| Integrações externas previstas no cenário estão representadas (ex.: operadora de cartão). | ☑ **Sim** ☐ Parcial ☐ Não | Objetos de fronteira externa `:ServicoSMS` e `:OperadoraCartao`. |

**Pontuação estimada do critério:** `2,0 / 2,0`

---

### 3. Distribuição das responsabilidades entre objetos (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| A interface recebe interações do ator, sem concentrar regras de negócio indevidamente. | ☑ **Sim** ☐ Parcial ☐ Não | `TelaAssinatura` apenas formata saída de console e captura input, delegando 100% ao controlador. |
| Objetos de controle coordenam o fluxo e delegam responsabilidades adequadamente. | ☑ **Sim** ☐ Parcial ☐ Não | `ControladorAssinatura` atua puramente como mediador e orquestrador de transações. |
| Objetos de domínio executam responsabilidades coerentes com seus dados. | ☑ **Sim** ☐ Parcial ☐ Não | `Assinatura` valida cota e gera protocolo; `ValidacaoCelular` gerencia expiração de tokens OTP. |
| Não há um único objeto realizando todas as operações do cenário. | ☑ **Sim** ☐ Parcial ☐ Não | Divisão clara entre 14 classes de domínio, 5 coleções e 3 fronteiras. |

**Pontuação estimada do critério:** `2,0 / 2,0`

---

### 4. Mensagens e assinaturas de métodos (2,0 pontos)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| As mensagens têm nomes de operações significativos e verbos adequados. | ☑ **Sim** ☐ Parcial ☐ Não | `solicitarCodigo()`, `validarCodigo()`, `selecionarPlano()`, `adicionarItens()`, `efetuarPagamento()`. |
| As assinaturas apresentam parâmetros e tipos coerentes quando necessários. | ☑ **Sim** ☐ Parcial ☐ Não | Tipagem explícita (`BigDecimal valor`, `String celular`, `Map<Integer, Integer> selecao`). |
| Retornos e resultados relevantes são claros e consistentes com as mensagens. | ☑ **Sim** ☐ Parcial ☐ Não | DTOs e enums formais: `ResultadoValidacao`, `AutorizacaoPagamento`. |
| Fragmentos alt/opt/loop e condições de guarda são utilizados corretamente quando necessários. | ☑ **Sim** ☐ Parcial ☐ Não | Fragmentos combinados formalizados no [Diagrama de Sequência](Diagrama-de-Sequencia). |
| Os fluxos alternativos e de exceção do cenário foram contemplados. | ☑ **Sim** ☐ Parcial ☐ Não | **FA1** (SMS), **FA2** (cota de refeições) e **FA3** (recusa de cartão e desistência). |

**Pontuação estimada do critério:** `2,0 / 2,0`

---

### 5. Novas classes de projeto identificadas (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| Classes adicionais necessárias foram identificadas a partir das interações. | ☑ **Sim** ☐ Parcial ☐ Não | Inclusão de `ControladorAssinatura`, coleções (`CadastroAssinantes`, `CatalogoPlanos`, `Cardapio`, `RegistroAssinaturas`) e boundaries externas. |
| Cada classe nova possui responsabilidade definida e justificativa no cenário. | ☑ **Sim** ☐ Parcial ☐ Não | Justificativas detalhadas na documentação das [Classes de Projeto](Diagrama-de-Classes-de-Projeto). |
| As classes de projeto não foram confundidas com atores ou telas do protótipo. | ☑ **Sim** ☐ Parcial ☐ Não | `Assinante` (ator) é representado pela entidade no domínio; as 8 telas estão consolidadas na boundary `TelaAssinatura`. |

**Pontuação estimada do critério:** `1,0 / 1,0`

---

### 6. Rastreabilidade das operações (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| Cada operação relevante enviada a um objeto tem correspondência na classe receptora. | ☑ **Sim** ☐ Parcial ☐ Não | Verificação 1:1 comprovada na [Matriz de Rastreabilidade](Entrega-4-Implementacao#matriz-de-rastreabilidade-rigorosa). |
| Nomes, parâmetros, tipos e retornos dos métodos são consistentes nos dois diagramas. | ☑ **Sim** ☐ Parcial ☐ Não | Padronização idêntica entre o DSE, DCD e código Java. |
| Não há métodos alocados na classe errada. | ☑ **Sim** ☐ Parcial ☐ Não | `conferir` em `CodigoConfirmacao`, `verificarLimite` em `Assinatura`, `solicitarAutorizacao` em `OperadoraCartao`. |

**Pontuação estimada do critério:** `1,0 / 1,0`

---

### 7. Relacionamentos e tipos de relacionamento (1,0 ponto)

| Verificação | Autoavaliação | Evidência na Wiki e no Código |
| :--- | :---: | :--- |
| As relações entre classes derivam das interações e responsabilidades observadas. | ☑ **Sim** ☐ Parcial ☐ Não | [Classes de Projeto](Diagrama-de-Classes-de-Projeto): dependências e associações derivadas dos fluxos dinâmicos. |
| Associação, dependência, agregação, composição ou generalização são usados somente quando justificados. | ☑ **Sim** ☐ Parcial ☐ Não | Composição `Assinatura *-- Pedido` justificada; agregação `Cardapio o-- ItemCardapio` justificada; `ItemPedido` como classe associativa. |
| Multiplicidades e navegabilidade são coerentes quando aplicáveis; a notação UML está correta. | ☑ **Sim** ☐ Parcial ☐ Não | Notação UML 2.0 padrão aplicada. |

**Pontuação estimada do critério:** `1,0 / 1,0`

---

### 🔍 Conferência Específica do Cenário "Assinar Plano de Refeições"

* [x] **Validação de celular e código SMS**, inclusive código inválido e limite de tentativas (Passos 1 a 4 e FA1).
* [x] **Seleção do plano, preferências alimentares e itens do cardápio** (Passos 5 a 9).
* [x] **Verificação da quantidade de refeições permitida pelo plano** (Passos 10 a 18 e FA2).
* [x] **Registro do endereço e transição para Aguardando Pagamento** (Passos 20 a 24).
* [x] **Autorização com operadora de cartão e tratamento de pagamento não autorizado** (Passos 25 a 28 e FA3).
* [x] **Após aprovação:** pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação (Passos 29 a 32).

---

### 📦 Conferência da Publicação e Entrega

* [x] Existe uma seção da Wiki para cada entrega/cenário.
* [x] Cada seção contém cenário, protótipo, diagrama de sequência e diagrama de classes de projeto correspondente.
* [x] Os diagramas estão legíveis, identificados e atualizados na versão v2.
* [x] As classes, métodos e relacionamentos são consistentes entre os diagramas e o código Java.
* [x] Meio de persistência funcional em arquivos CSV.
* [x] O link da Wiki está acessível e organizado com barra lateral de navegação.

**Pontuação Total Estimada:** `10,0 / 10,0` 🎯
