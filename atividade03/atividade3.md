# Atividade 3 — Estratégia e Projeto de Testes do LocalEats

## 1. Identificação

**Unidade Curricular:** Qualidade de Software

**Metodologia:** Problem-Based Learning (PBL)

**Projeto:** LocalEats

**Elemento de Competência avaliado:** EC4 — Planejar e projetar testes selecionando técnicas adequadas.

**Modalidade:** Individual

**Integrante:** Marco Aurélio

---

# Tarefa 1 — Planejamento dos testes

## 1.1 Objetivo dos testes

Verificar se a funcionalidade de realização de pedidos do LocalEats funciona corretamente, garantindo que os usuários consigam realizar pedidos e que o sistema valide as condições necessárias para concluir a operação.

Também serão analisadas possíveis falhas, como permitir pedidos sem autenticação e registrar pedidos duplicados.

## 1.2 Escopo

| Integrante | Funcionalidade incluída | O que será verificado |
|---|---|---|
| Marco Aurélio | Fazer pedido | Verificar se o usuário consegue realizar pedidos corretamente e se o sistema impede operações inválidas e registros duplicados. |

### Funcionalidades não incluídas

| Funcionalidade não incluída | Justificativa |
|---|---|
| Explorar restaurantes | Não faz parte diretamente do fluxo de realização de pedidos selecionado para os testes. |
| Consultar pedidos | Não será analisada nesta atividade, pois o foco está no processo de realização de novos pedidos. |

## 1.3 Abordagem

| Item | Decisão da equipe | Justificativa |
|---|---|---|
| Níveis de teste | Teste de sistema | Verificar o funcionamento da realização de pedidos por meio da interface da aplicação. |
| Tipos de teste | Funcional | Avaliar se a funcionalidade atende às regras e aos comportamentos esperados. |
| Perspectiva caixa-preta ou caixa-branca | Caixa-preta | Analisar as entradas e os resultados apresentados pelo sistema, sem acesso ao código-fonte. |
| Técnicas de teste | Tabela de decisão e particionamento de equivalência | Permitem analisar diferentes condições para a realização de pedidos e identificar situações válidas e inválidas. |

## 1.4 Ambiente e responsabilidades

| Item | Definição |
|---|---|
| Ambiente necessário | Aplicação LocalEats disponível em https://local-eats-unisenac.vercel.app/ |
| Navegador | Google Chrome atualizado. |
| Dispositivo | Computador ou notebook. |
| Conexão | Acesso estável à internet. |
| Contas necessárias | Conta de usuário cadastrada para os testes que exigem autenticação. |
| Dados necessários | Usuário cadastrado e restaurantes disponíveis na aplicação. |
| Responsável pelo planejamento | Marco Aurélio. |
| Responsável pela especificação dos casos | Marco Aurélio. |
| Responsável pela futura execução | Marco Aurélio. |

## 1.5 Critérios

| Critério | Definição |
|---|---|
| Entrada | Aplicação disponível, usuário cadastrado, conexão com a internet e restaurantes disponíveis para os testes. |
| Saída | Todos os casos de teste planejados executados futuramente e resultados registrados, sem falhas críticas na funcionalidade analisada. |
| Suspensão | Aplicação indisponível, impossibilidade de autenticação ou ausência de restaurantes necessários para os testes. |

---

# Tarefa 2 — Riscos e técnicas de teste

## 2.1 Análise dos riscos

**Integrante:** Marco Aurélio

**Funcionalidade:** Fazer pedido.

### Risco R01 — Permitir pedidos sem autenticação

| Campo | Descrição |
|---|---|
| **ID** | R01 |
| **Integrante** | Marco Aurélio |
| **Funcionalidade** | Fazer pedido |
| **Risco** | O sistema permitir que usuários não autenticados realizem pedidos. |
| **Consequência** | Pessoas sem identificação poderiam realizar solicitações indevidas, comprometendo a segurança e o controle dos pedidos. |
| **Probabilidade** | Média |
| **Impacto** | Alto |
| **Prioridade** | Alta |
| **Justificativa** | A autenticação é necessária para identificar os usuários e associar corretamente os pedidos às suas contas. |

### Risco R02 — Registro de pedidos duplicados

| Campo | Descrição |
|---|---|
| **ID** | R02 |
| **Integrante** | Marco Aurélio |
| **Funcionalidade** | Fazer pedido |
| **Risco** | O sistema registrar mais de um pedido quando o usuário repetir a confirmação de uma mesma solicitação. |
| **Consequência** | O restaurante poderá receber pedidos duplicados, causando problemas no atendimento e possíveis prejuízos ao usuário e ao estabelecimento. |
| **Probabilidade** | Média |
| **Impacto** | Alto |
| **Prioridade** | Alta |
| **Justificativa** | A duplicidade pode ocorrer por demora na resposta do sistema, falhas de conexão ou repetição de ações pelo usuário. |

## 2.2 Aplicação das técnicas

**Integrante responsável:** Marco Aurélio

**Funcionalidade:** Fazer pedido

**Riscos relacionados:** R01 e R02.

### Técnica 1 — Tabela de decisão

**Por que a técnica foi escolhida?**

A tabela de decisão permite analisar diferentes combinações de condições necessárias para realizar um pedido, como a autenticação do usuário e a existência de uma seleção válida.

**Aplicação da técnica:**

| Regra | Usuário autenticado? | Seleção válida? | Resultado esperado |
|---|---|---|---|
| R1 | Sim | Sim | Permitir a realização do pedido. |
| R2 | Sim | Não | Impedir a realização do pedido. |
| R3 | Não | Sim | Solicitar autenticação. |
| R4 | Não | Não | Solicitar autenticação e impedir o pedido. |

**Casos derivados:** CT01 e CT02.

### Técnica 2 — Particionamento de equivalência

**Por que a técnica foi escolhida?**

O particionamento de equivalência permite dividir as situações de realização de pedidos em classes válidas e inválidas, facilitando a identificação de possíveis falhas sem precisar testar todas as combinações possíveis.

**Aplicação da técnica:**

| Classe | Situação | Resultado esperado |
|---|---|---|
| Válida | Usuário autenticado e pedido preenchido corretamente. | Pedido registrado com sucesso. |
| Inválida | Usuário não autenticado tentando realizar um pedido. | Sistema impede a operação. |
| Inválida | Usuário tenta registrar novamente um pedido já confirmado. | Sistema impede a duplicidade. |

**Casos derivados:** CT01, CT02 e CT03.

---

# Tarefa 3 — Casos de teste e rastreabilidade

## 3.1 Especificação dos casos de teste

### CT01 — Realizar pedido com usuário autenticado

| Campo | Descrição |
|---|---|
| **Integrante responsável** | Marco Aurélio |
| **Funcionalidade** | Fazer pedido |
| **Risco relacionado** | R01 — Validação da autenticação. |
| **Técnica utilizada** | Tabela de decisão e particionamento de equivalência. |

**Pré-condição:**
- Aplicação disponível.
- Usuário cadastrado e autenticado.
- Restaurante disponível para seleção.

**Dados de entrada:**
- Usuário autenticado.
- Restaurante disponível.
- Seleção válida para realização do pedido.

**Passos:**
1. Acessar a aplicação LocalEats.
2. Realizar login com uma conta cadastrada.
3. Acessar a área de restaurantes.
4. Selecionar um restaurante disponível.
5. Iniciar o processo de realização do pedido.
6. Confirmar a solicitação.

**Resultado esperado:**

O sistema deverá aceitar a solicitação, registrar o pedido e apresentar uma confirmação ao usuário.

### CT02 — Impedir pedido sem autenticação

| Campo | Descrição |
|---|---|
| **Integrante responsável** | Marco Aurélio |
| **Funcionalidade** | Fazer pedido |
| **Risco relacionado** | R01 — Realização de pedido sem autenticação. |
| **Técnica utilizada** | Tabela de decisão e particionamento de equivalência. |

**Pré-condição:**
- Aplicação disponível.
- Usuário não autenticado.
- Restaurante disponível para seleção.

**Dados de entrada:**
- Usuário sem autenticação.
- Restaurante disponível.
- Tentativa de realização de um pedido.

**Passos:**
1. Acessar a aplicação LocalEats.
2. Garantir que não exista uma sessão autenticada.
3. Acessar a área de restaurantes.
4. Selecionar um restaurante disponível.
5. Tentar iniciar ou confirmar a realização do pedido.

**Resultado esperado:**

O sistema deverá impedir a realização do pedido e solicitar que o usuário faça login antes de continuar.

### CT03 — Impedir registro de pedidos duplicados

| Campo | Descrição |
|---|---|
| **Integrante responsável** | Marco Aurélio |
| **Funcionalidade** | Fazer pedido |
| **Risco relacionado** | R02 — Registro de pedidos duplicados. |
| **Técnica utilizada** | Particionamento de equivalência. |

**Pré-condição:**
- Aplicação disponível.
- Usuário autenticado.
- Restaurante disponível.
- Pedido preparado para confirmação.

**Dados de entrada:**
- Usuário autenticado.
- Restaurante selecionado.
- Mesma solicitação enviada mais de uma vez.

**Passos:**
1. Acessar a aplicação LocalEats.
2. Realizar login com uma conta cadastrada.
3. Selecionar um restaurante disponível.
4. Preparar um pedido.
5. Confirmar a realização do pedido.
6. Tentar enviar novamente a mesma solicitação.

**Resultado esperado:**

O sistema deverá registrar apenas um pedido referente à mesma solicitação, impedindo a criação de registros duplicados.

## 3.2 Matriz de rastreabilidade

| Integrante | Funcionalidade | Risco ou requisito | Técnica utilizada | Casos de teste |
|---|---|---|---|---|
| Marco Aurélio | Fazer pedido | R01 — Pedido sem autenticação | Tabela de decisão e particionamento de equivalência | CT01 e CT02 |
| Marco Aurélio | Fazer pedido | R02 — Pedidos duplicados | Particionamento de equivalência | CT03 |

### Verificação da rastreabilidade

- R01 possui dois casos de teste relacionados: CT01 e CT02.
- R02 possui um caso de teste relacionado: CT03.
- Todos os riscos identificados possuem casos de teste.
- Foram utilizadas duas técnicas diferentes.
- Todos os casos estão relacionados à funcionalidade selecionada.

