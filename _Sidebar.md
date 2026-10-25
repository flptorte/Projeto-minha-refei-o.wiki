# 🏛️ Modelo de Domínio — Diagrama de Classes Dicionário  

---

## Dicionário de Classes do Domínio

Aplicação do método de extração conceitual sobre o caso de uso:

| Classe | Descrição Conceitual no Domínio |
| :--- | :--- |
| **`Assinante`** | Ator principal do sistema; representa o cliente que realiza o cadastro, escolhe as preferências, contrata o plano e recebe as entregas[cite: 1]. |
| **`ValidacaoSMS`** | Entidade de controle de autenticação em duas etapas (OTP); armazena o token numérico temporário, prazo de expiração e contagem de tentativas enviadas ao celular (suporte ao FA1)[cite: 1, 3]. |
| **`Endereco`** | Entidade composta estruturada que armazena os dados físicos de entrega (logradouro, número, CEP, bairro, cidade, complemento) validados para o envio das marmitas[cite: 1]. |
| **`PreferenciaAlimentar`** | Entidade conceitual que especifica os tipos de dietas e restrições alimentares do cliente (ex.: Tradicional, Vegetariana, Sem Lactose) para a filtragem dinâmica do cardápio[cite: 1]. |
| **`PlanoAssinatura`** | Catálogo dos pacotes de contratação disponibilizados pelo sistema, especificando a periodicidade de entrega, a cota de refeições permitida e o valor correspondente[cite: 1]. |
| **`CardapioSemanal`** | Entidade agregadora que delimita o conjunto rotativo de pratos, guarnições e sobremesas ofertados para uma determinada semana de atendimento[cite: 1, 6]. |
| **`ItemRefeicao`** | Representa cada produto culinário individual disponível no cardápio, categorizado como Prato Principal, Acompanhamento ou Sobremesa, associado à sua respectiva linha de dieta[cite: 1]. |
| **`Assinatura`** | Representa o contrato ativo entre o Assinante e o Plano; gerencia o ciclo de vida do serviço, registrando data de contratação, status da assinatura e número de protocolo formal[cite: 1]. |
| **`Pedido`** | Lote periódico de refeições gerado a partir de uma assinatura contratada, contendo a data prevista de entrega, valor acumulado e status operacional de atendimento[cite: 1]. |
| **`ItemPedido`** | **Classe associativa** resultante da relação N:M entre `Pedido` e `ItemRefeicao`; quantifica as porções de cada prato selecionado para compor o pedido específico do assinante[cite: 1, 6]. |
| **`Pagamento`** | Registro do evento de cobrança financeira vinculado à assinatura/pedido, contendo os dados mascarados do cartão, valor liquidado, data/hora e status da transação[cite: 1]. |
| **`OperadoraCartaoCredito`** | Entidade que modela a fronteira com o ator secundário (gateway externo); responsável por processar, aprovar ou recusar a transação financeira e emitir o código de autorização (suporte ao FA3)[cite: 1, 3]. |

---