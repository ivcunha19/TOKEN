# Release 3 — Lab05S01: Especificação de Funcionalidades, Padrões GRASP/GoF e Integração Arquitetural

**Projeto:** TOKEN — Sistema de Moeda Estudantil  
**Disciplina:** Laboratório de Desenvolvimento de Software / Projeto de Software (PUC Minas)  
**Professora:** Milena Menezes Adão  
**Entrega:** Release 3 — Sprint 1 (`Lab05S01`)  

---

## 1. Funcionalidades Selecionadas

Dentre as opções propostas no enunciado do Laboratório 5 (Release 3), foram selecionadas as duas funcionalidades abaixo por atacarem diretamente limitações estruturais identificadas na arquitetura atual (Release 2) do sistema TOKEN:

| # | Funcionalidade | Padrão GoF Principal | Padrões GRASP Principais |
|---|---|---|---|
| **2.1** | **Gerenciamento centralizado das configurações do sistema** | **Singleton** (Criacional) | Especialista na Informação (*Information Expert*), Controlador (*Controller*), Invenção Pura (*Pure Fabrication*), Indireção (*Indirection*), Variações Protegidas (*Protected Variations*), Alta Coesão e Baixo Acoplamento |
| **2.6** | **Histórico e reversão de operações** | **Command** (Comportamental) | Polimorfismo (*Polymorphism*), Controlador (*Controller*), Criador (*Creator*), Especialista na Informação (*Information Expert*), Invenção Pura (*Pure Fabrication*), Indireção (*Indirection*), Variações Protegidas (*Protected Variations*), Alta Coesão e Baixo Acoplamento |

> **Nota metodológica:** Os padrões **GRASP** (*General Responsibility Assignment Software Patterns*) orientam a atribuição de responsabilidades (**Fazer** e **Saber/Conhecer**) às classes do domínio e da aplicação, enquanto os padrões **GoF** (*Gang of Four*) estruturam a solução técnica para os desafios específicos de unicidade global (2.1) e encapsulamento/reversão de operações (2.6).

---

## 2. Funcionalidade 2.1 — Gerenciamento Centralizado das Configurações do Sistema

### 2.1.1 Problema Identificado

Na implementação atual (Release 2) do TOKEN, os parâmetros operacionais do sistema estão dispersos e fixados diretamente no código-fonte ou replicados por registro de entidade:

1. **Cota semestral de moedas dos professores replicada e hardcoded:** Em `Professor.java`, o valor de 1.000 moedas está fixado na constante `VALORMENSAL_PADRAO = 1000` e copiado para o campo `valorMensal` de cada professor persistido no banco (`PROFESSOR.VALOR_MENSAL`). Caso a instituição decida alterar a cota semestral para 1.200 moedas, professores já cadastrados continuariam recebendo 1.000 moedas enquanto novos professores ou rotinas futuras poderiam usar outro valor, gerando **inconsistência entre módulos e registros**.
2. **Ausência de prazo de validade configurável para cupons:** Em `ResgateVantagem.java`, os cupons emitidos não possuem data de validade nem parâmetro central que defina por quantos dias permanecem válidos após o resgate.
3. **Ausência de limites/percentuais gerais de benefícios:** Em `Vantagem.java` e `VantagemService.java`, há apenas validação mínima (`@Min(1)` para custo), sem teto configurável de custo ou percentual máximo de benefício permitido pelo sistema.
4. **Regras de utilização das moedas fixas no código:** Em `Professor.enviarMoedas()`, regras como valor mínimo/máximo por transferência e obrigatoriedade de mesma instituição estão fixas em condicionais estáticas, sem possibilidade de ajuste administrativo em tempo de execução.

**Desafio de projeto (GoF):** Como garantir que diferentes módulos (`AgendamentoConfig`, `AutenticacaoService`, `ProfessorService`, `TransacaoMoedaService`, `VantagemService`, `VantagemResgateService`) compartilhem **uma única instância** responsável pelas configurações globais, evitando inconsistências decorrentes da existência de diferentes instâncias com valores distintos?

**Desafio de atribuição de responsabilidades (GRASP):** Como distribuir as responsabilidades de recepção da requisição, validação de permissão, validação dos parâmetros, persistência em banco e fornecimento de leitura aos demais módulos sem violar a separação de interesses (domínio × persistência) nem acoplar todos os módulos ao banco de dados?

---

### 2.1.2 Responsabilidades Envolvidas

Seguindo a classificação de responsabilidades (**Fazer** e **Conhecer/Saber**):

| Participante / Classe | Responsabilidades de **Fazer** | Responsabilidades de **Conhecer (Saber)** |
|---|---|---|
| **`ConfiguracaoController`** *(Controller REST)* | Receber requisições HTTP (`GET` e `PUT /api/configuracoes`); acionar validação sintática (`@Valid`); delegar leitura e atualização ao `ConfiguracaoService`; retornar DTOs e códigos HTTP adequados (`200`, `400`, `403`, `409`, `422`). | Conhecer o contrato dos endpoints `/api/configuracoes`, o `ConfiguracaoService` e os DTOs de entrada/saída. |
| **`AutenticacaoInterceptor`** *(Auth — já existente)* | Interceptar chamadas à API; validar sessão ativa (`401`); verificar `@PerfilPermitido(ADMINISTRADOR)` na atualização (`403`). | Conhecer o `UsuarioLogado` na sessão HTTP e as anotações `@Publico` / `@PerfilPermitido`. |
| **`ConfiguracaoService`** *(Service transacional)* | Orquestrar o carregamento inicial (`boot`), a atualização transacional (`@Transactional`), a persistência no banco e a atualização atômica da instância única em memória **somente após sucesso da validação e persistência**. | Conhecer `ConfiguracaoRepository` e a referência única de `ConfiguracaoSistema`. |
| **`ConfiguracaoSistema`** *(Singleton — Domínio/Config)* | Fornecer acesso global à instância única (`getInstancia()`); validar invariantes de negócio entre parâmetros (ex.: `moedasSemestrais > 0`, `prazoValidadeCupomDias >= 1`, `percentualMaximoBeneficio` entre 1 e 100, `valorMinimoEnvio <= valorMaximoEnvio`); aplicar atualização atômica de snapshot; derivar informações como data de expiração de cupom. | Conhecer os valores globais vigentes: `moedasSemestraisProfessor`, `prazoValidadeCupomDias`, `percentualMaximoBeneficio`, `limiteMaximoCustoVantagem`, `valorMinimoEnvioMoedas`, `valorMaximoEnvioMoedas`, `exigirMesmaInstituicao`, além do controle de versão e metadados da última atualização. |
| **`ConfiguracaoRepository`** *(Repository/DAO)* | Consultar e persistir o registro único (`id = 1L`) na tabela `CONFIGURACAO_SISTEMA` com controle de concorrência otimista (`@Version`). | Conhecer o mapeamento JPA de `ConfiguracaoSistemaEntity`. |
| **Módulos Consumidores** (`ProfessorService`, `AgendamentoConfig`, `VantagemService`, `VantagemResgateService`, `TransacaoMoedaService`) | Consultar os parâmetros vigentes antes de executar suas regras de negócio (crédito semestral, validação de benefício, cálculo de validade do cupom e envio de moedas). | Conhecer apenas a interface estável de leitura (`ProvedorConfiguracoes` / `ConfiguracaoSistema`), sem conhecer banco de dados ou lógica de persistência. |

---

### 2.1.3 Justificativa da Escolha dos Padrões (GRASP + GoF)

#### Padrão GoF: **Singleton**
- **Problema que resolve:** Garante que exista **exatamente uma única instância** de `ConfiguracaoSistema` em memória compartilhada por todos os módulos do sistema, com ponto global e controlado de acesso.
- **Justificativa técnica:** Se cada serviço instanciar sua própria configuração (ou carregar valores independentes), uma alteração feita pelo administrador pode refletir em um módulo e não em outro (ex.: o login do professor credita 1.200 moedas enquanto o agendador semestral ainda credita 1.000). Com o Singleton sincronizado com o registro único (`id = 1L`) em banco de dados e atualizado atomicamente via *snapshot* imutável/sincronizado após o commit (`@Transactional`), todos os módulos enxergam exatamente os mesmos valores sem risco de leituras parciais em cenários concorrentes.

#### Padrões GRASP Aplicados:
1. **Especialista na Informação (*Information Expert*):**
   - *Justificativa:* `ConfiguracaoSistema` é quem detém todos os parâmetros globais e suas restrições. Logo, é ela quem deve validar consistência cruzada (por exemplo, garantir que `valorMinimoEnvioMoedas <= valorMaximoEnvioMoedas`) e calcular valores derivados (como `calcularDataExpiracao(LocalDateTime emissao)`).
2. **Controlador (*Controller*):**
   - *Justificativa:* `ConfiguracaoController` atua como controlador de caso de uso (*use-case controller*), isolando a camada de interface (React) da camada de domínio/serviço e apenas delegando o processamento ao `ConfiguracaoService`.
3. **Invenção Pura (*Pure Fabrication*):**
   - *Justificativa:* `ConfiguracaoRepository` e `ConfiguracaoService` são classes artificiais que não representam conceitos do domínio escolar, mas evitam que `ConfiguracaoSistema` precise conhecer SQL/JPA ou controle de transações HTTP — respeitando a contraindicação do padrão Especialista (separação entre regra de negócio e persistência).
4. **Indireção (*Indirection*) e Variações Protegidas (*Protected Variations*):**
   - *Justificativa:* Expor a leitura por meio da interface `ProvedorConfiguracoes` (implementada pelo componente central de configurações) protege os serviços de domínio contra variações na forma de armazenamento (H2 local, PostgreSQL no Render, cache distribuído futuro) e contra mudanças frequentes nos parâmetros do negócio.
5. **Alta Coesão (*High Cohesion*) e Baixo Acoplamento (*Low Coupling*):**
   - *Justificativa:* A responsabilidade de gerenciar parâmetros globais sai de dentro de `Professor`, `VantagemService` e `ResgateVantagem` e fica concentrada em um componente altamente coeso, enquanto os consumidores dependem apenas de uma interface enxuta de leitura.

---

### 2.1.4 Integração com a Arquitetura Existente (TOKEN)

A arquitetura atual do TOKEN segue MVC em camadas (`controller → service → model → repository`) com `auth/` para controle de sessão/perfis e `config/` para inicialização e agendamentos. A funcionalidade 2.1 se integra sem quebrar nenhum componente da Release 2:

1. **Novo perfil `ADMINISTRADOR` (pré-requisito arquitetural):**
   - Atualmente `ETipoUsuario.java` possui apenas `ALUNO`, `PROFESSOR` e `EMPRESA`.
   - Será adicionado o valor `ADMINISTRADOR` em `ETipoUsuario`, a entidade `Administrador extends Usuario` (ou suporte na hierarquia `JOINED` de `Usuario`) e um administrador padrão no `DataSeeder.java`.
   - O `AutenticacaoInterceptor.java` já suporta `@PerfilPermitido(...)`, exigindo apenas anotar o endpoint de escrita com `@PerfilPermitido(ETipoUsuario.ADMINISTRADOR)`.
2. **Novas classes por pacote (`com.management`):**
   - `model/ConfiguracaoSistemaEntity.java` (tabela `CONFIGURACAO_SISTEMA`, `id = 1L`, `@Version` para evitar sobrescrita concorrente).
   - `config/ConfiguracaoSistema.java` (**Singleton** thread-safe + implementação de `ProvedorConfiguracoes`).
   - `repository/ConfiguracaoRepository.java` (interface Spring Data JPA).
   - `service/ConfiguracaoService.java` (inicialização no boot via `ApplicationReadyEvent`/`@PostConstruct`, consulta e atualização transacional).
   - `controller/ConfiguracaoController.java`:
     - `GET /api/configuracoes` — acesso autenticado (qualquer perfil: aluno, professor, empresa, admin).
     - `PUT /api/configuracoes` — restrito a `@PerfilPermitido(ETipoUsuario.ADMINISTRADOR)`.
   - `dto/ConfiguracaoRequestDTO.java` e `dto/ConfiguracaoResponseDTO.java`.
3. **Adaptação dos módulos existentes para consumir o Singleton:**
   - **`Professor.java` / `ProfessorService.java` / `AgendamentoConfig.java`:** `receberMoedasSemestrais(String semestre, int moedasSemestrais)` passa a receber o valor retornado por `configuracao.getMoedasSemestraisProfessor()`, eliminando a dependência do campo estático `VALORMENSAL_PADRAO = 1000`.
   - **`ResgateVantagem.java` / `VantagemResgateService.java`:** Ao criar o resgate, calcula `dataExpiracao = dataHora.plusDays(configuracao.getPrazoValidadeCupomDias())` e valida em `conferirCupom()` / `registrarUtilizacao()` se o cupom não expirou.
   - **`VantagemService.java`:** Ao criar ou atualizar uma vantagem, valida o custo e/ou percentual de benefício contra `getLimiteMaximoCustoVantagem()` e `getPercentualMaximoBeneficio()`.
   - **`TransacaoMoedaService.java` / `Professor.java`:** Valida os parâmetros de uso das moedas (`getValorMinimoEnvioMoedas()`, `getValorMaximoEnvioMoedas()`, `isExigirMesmaInstituicao()`).
4. **Front-end (React — `frontend/src`):**
   - Inclusão da rota `/admin/configuracoes` protegida por `RotaProtegida` para o perfil `ADMINISTRADOR`.
   - Consulta de `GET /api/configuracoes` nas telas de envio de moedas e catálogo/cupons para exibir limites vigentes e validade dos cupons ao usuário.

### 2.1.5 Diagramas da Funcionalidade 2.1

- **Diagrama de Estados (`DE01`):** [`Diagramas/Release3/Estados/DE01_CicloVidaConfiguracaoSistema.png`](Estados/DE01_CicloVidaConfiguracaoSistema.png) ([fonte `.puml`](Estados/DE01_CicloVidaConfiguracaoSistema.puml))
- **Diagrama de Visão Geral (`DVG01`):** [`Diagramas/Release3/VisaoGeral/DVG01_GerenciamentoConfiguracoes.png`](VisaoGeral/DVG01_GerenciamentoConfiguracoes.png) ([fonte `.puml`](VisaoGeral/DVG01_GerenciamentoConfiguracoes.puml))

---

## 3. Funcionalidade 2.6 — Histórico e Reversão de Operações

### 3.1.1 Problema Identificado

Na implementação atual (Release 2) do TOKEN, as operações financeiras de moedas apresentam limitações importantes de rastreabilidade, desacoplamento e governança:

1. **Acoplamento direto entre solicitante e execução:** `TransacaoController` chama diretamente `TransacaoMoedaService.enviarMoedas(...)` e `ResgateController` chama diretamente `VantagemResgateService.resgatar(...)`. As operações não existem como objetos independentes que possam ser armazenados, inspecionados, enfileirados ou executados posteriormente.
2. **Ausência de ciclo de vida intermediário (`PENDENTE` / `CANCELADA` / `FALHA`):** Toda operação tenta efetivar-se imediatamente; não há mecanismo para registrar uma solicitação ainda não efetivada e permitir seu cancelamento antes da consolidação.
3. **Ausência de histórico unificado de auditoria:** Envios (`Transacao`) e resgates (`ResgateVantagem`) ficam em tabelas isoladas, sem registro de tentativas que falharam, cancelamentos ou metadados unificados do solicitante e do executor.
4. **Inexistência de estorno administrativo com preservação do histórico:** Caso ocorra um envio indevido ou um resgate que precise ser revertido administrativamente (com cupom ainda não utilizado), o sistema não dispõe de mecanismo de estorno. Excluir a linha original do banco violaria a integridade contábil e a trilha de auditoria — é obrigatório gerar uma **operação compensatória** que preserve a transação original e permita rastrear o vínculo entre original e reversão.

**Desafio de projeto (GoF):** Como encapsular as operações de negócio (envio de moedas, resgate de vantagem e estorno) de maneira que possam ser registradas, executadas, consultadas, canceladas e revertidas independentemente de quem as solicita?

**Desafio de atribuição de responsabilidades (GRASP):** Como estruturar a criação, execução polimórfica e compensação de diferentes tipos de operação sem sobrecarregar os serviços existentes, sem multiplicar estruturas condicionais baseadas em tipo (`if/else`) e preservando alta coesão e baixo acoplamento?

---

### 3.1.2 Responsabilidades Envolvidas

| Participante / Classe | Responsabilidades de **Fazer** | Responsabilidades de **Conhecer (Saber)** |
|---|---|---|
| **`OperacaoController`** *(Controller REST)* | Receber requisições de solicitação, execução de pendentes, consulta de histórico, cancelamento e estorno administrativo (`/api/operacoes/**`); delegar ao `GerenciadorOperacoes`; retornar status HTTP (`200`, `201`, `403`, `404`, `409`, `422`). | Conhecer os contratos REST de operações, `GerenciadorOperacoes` e DTOs de operação. |
| **`AutenticacaoInterceptor`** *(Auth — já existente)* | Garantir usuário autenticado (`401`) e validar perfis permitidos (`PROFESSOR`, `ALUNO`, `ADMINISTRADOR` — `403`). | Conhecer o `UsuarioLogado` da sessão e `@PerfilPermitido`. |
| **`GerenciadorOperacoes`** *(Invoker / Service transacional)* | Registrar novas operações em estado `PENDENTE`; coordenar execução imediata ou posterior (`executarOperacao`); consultar histórico filtrado por perfil; processar cancelamento de operações `PENDENTE`; orquestrar estorno administrativo criando e executando a operação compensatória de forma atômica (`@Transactional`). | Conhecer `OperacaoRepository`, `OperacaoFactory` e a interface `OperacaoCommand` (sem depender de detalhes internos de cada tipo de operação). |
| **`OperacaoCommand`** *(Interface Command)* | Definir o contrato polimórfico comum: `executar()`, `validarEstorno()` e `criarComandoEstorno(RegistroOperacao original, Usuario admin, String motivo)`. | Conhecer o contrato abstrato de uma operação de negócio reversível. |
| **`EnviarMoedasCommand`** *(Concrete Command)* | Encapsular os dados e a execução do envio de moedas delegando ao receiver (`TransacaoMoedaService` / `Professor`); validar elegibilidade de estorno (saldo suficiente do aluno) e criar o `EstornarOperacaoCommand` correspondente. | Conhecer `professorId`, `alunoId`, `valor`, `motivo` e o receiver `TransacaoMoedaService`. |
| **`ResgatarVantagemCommand`** *(Concrete Command)* | Encapsular os dados e a execução do resgate de vantagem delegando ao receiver (`VantagemResgateService` / `Aluno`); validar elegibilidade de estorno (cupom ainda não utilizado) e criar o `EstornarOperacaoCommand` correspondente (que invalida cupom, devolve moedas ao aluno e repõe estoque). | Conhecer `alunoId`, `vantagemId` e o receiver `VantagemResgateService`. |
| **`EstornarOperacaoCommand`** *(Concrete Command — Operação Compensatória)* | Executar a compensação financeira/de estoque inversa à operação original sem apagá-la; vincular o registro compensatório ao registro original; publicar `OperacaoEstornadaEvent`. | Conhecer a `operacaoOriginal`, o administrador solicitante, o motivo do estorno e os receivers necessários. |
| **`OperacaoFactory`** *(Creator auxiliar)* | Instanciar o `OperacaoCommand` concreto adequado a partir da requisição ou do `RegistroOperacao` persistido. | Conhecer o mapeamento entre `ETipoOperacao` e suas classes concretas de comando. |
| **`RegistroOperacao`** *(Entidade JPA — Histórico)* | Validar e aplicar transições de estado (`PENDENTE → EFETIVADA / CANCELADA / FALHA`; `EFETIVADA → ESTORNADA`); impedir transições ilegais (ex.: cancelar operação já efetivada ou estornar operação que já é `ESTORNO`). | Conhecer `id`, `tipo` (`ENVIO_MOEDAS`, `RESGATE_VANTAGEM`, `ESTORNO`), `status`, `solicitanteId`, `valor`, `motivo`, `dadosReferencia` (`transacaoId`/`resgateId`), `operacaoOriginal` (auto-relacionamento FK), `motivoCancelamentoOuFalha`, timestamps e `@Version`. |
| **`OperacaoRepository`** *(Repository/DAO)* | Persistir e consultar `RegistroOperacao` por usuário, status, tipo, período ou vínculo de estorno. | Conhecer o mapeamento relacional da tabela `REGISTRO_OPERACAO`. |
| **Receivers existentes** (`TransacaoMoedaService`, `VantagemResgateService`, `Professor`, `Aluno`, `Vantagem`, `ResgateVantagem`, `NotificacaoEmailService`) | Executar a lógica de domínio concreta (debitar/creditar saldos, reduzir/repor estoque, gerar/invalidar cupom, enviar notificações assíncronas pós-commit). | Conhecer suas respectivas regras de domínio e invariantes financeiras. |

---

### 3.1.3 Justificativa da Escolha dos Padrões (GRASP + GoF)

#### Padrão GoF: **Command**
- **Problema que resolve:** Encapsula cada operação de negócio (`EnviarMoedasCommand`, `ResgatarVantagemCommand`, `EstornarOperacaoCommand`) como um objeto independente contendo seus parâmetros e a referência ao receiver responsável por executá-la.
- **Justificativa técnica:** Ao reificar operações como objetos que implementam `OperacaoCommand`:
  1. O solicitante (`OperacaoController` / `GerenciadorOperacoes`) fica desacoplado de *como* o envio, o resgate ou o estorno alteram saldos, estoques e cupons;
  2. Toda operação pode ser persistida em `RegistroOperacao` antes da efetivação (`PENDENTE`), permitindo **auditoria completa**, **cancelamento antes da execução** e **consulta unificada**;
  3. O estorno administrativo não apaga o registro original: o comando original sabe produzir um `EstornarOperacaoCommand` que gera um **novo registro compensatório** (`tipo = ESTORNO`, `operacaoOriginalId = original.id`), marcando a operação original como `ESTORNADA` e preservando a trilha financeira imutável.

#### Padrões GRASP Aplicados:
1. **Polimorfismo (*Polymorphism*):**
   - *Justificativa:* Em vez de `GerenciadorOperacoes` manter condicionais extensas (`if (op.getTipo() == ENVIO_MOEDAS) ... else if (op.getTipo() == RESGATE_VANTAGEM) ...`), cada tipo de operação implementa `OperacaoCommand`. O gerenciador invoca `comando.executar()` e `comando.criarComandoEstorno(...)` polimorficamente. Novos tipos de operação passam a ser suportados sem modificar o fluxo central.
2. **Controlador (*Controller*):**
   - *Justificativa:* `OperacaoController` centraliza a recepção dos eventos da camada de interface para gestão de operações (solicitar, executar, consultar, cancelar, estornar), delegando integralmente a coordenação ao `GerenciadorOperacoes`.
3. **Criador (*Creator*):**
   - *Justificativa:* `GerenciadorOperacoes` registra e controla o ciclo de vida de `RegistroOperacao` e dispõe de todos os dados iniciais da solicitação — atendendo aos critérios do padrão Criador (*registra*, *contém dados iniciais*, *usa de maneira próxima*). Para a instanciação complexa de comandos concretos conforme o tipo, a criação é delegada à classe auxiliar `OperacaoFactory` (seguindo exatamente a contraindicação do Criador apresentada na Unidade 4).
4. **Especialista na Informação (*Information Expert*):**
   - *Justificativa:* `RegistroOperacao` detém seu estado atual, tipo, solicitante e referência de estorno; portanto, é especialista em decidir se uma transição de estado é permitida (`podeCancelar()`, `podeEstornar()`, `marcarComoEfetivada()`, `marcarComoEstornada()`). Analogamente, `Aluno`, `Professor`, `Vantagem` e `ResgateVantagem` permanecem especialistas em validar saldo, estoque e utilização do cupom.
5. **Invenção Pura (*Pure Fabrication*) e Indireção (*Indirection*):**
   - *Justificativa:* `GerenciadorOperacoes` (Invoker), `OperacaoFactory` e `OperacaoRepository` são classes artificiais que funcionam como camada de indireção entre os controllers REST, o histórico de auditoria e os serviços/entidades de domínio, evitando que `Aluno` ou `Professor` assumam responsabilidades de orquestração de comandos e reversão administrativa.
6. **Variações Protegidas (*Protected Variations*), Alta Coesão e Baixo Acoplamento:**
   - *Justificativa:* A interface `OperacaoCommand` cria uma interface estável em torno do ponto de variação (tipos de operações de negócio e suas regras de compensação). Alterações na regra de estorno de um resgate não impactam o estorno de envio de moedas nem o `GerenciadorOperacoes`.

---

### 3.1.4 Integração com a Arquitetura Existente (TOKEN)

A funcionalidade 2.6 integra-se à arquitetura MVC em camadas do TOKEN reaproveitando as entidades e mecanismos transacionais já construídos na Release 2:

1. **Novas classes por pacote (`com.management`):**
   - `model/ETipoOperacao.java` (`ENVIO_MOEDAS`, `RESGATE_VANTAGEM`, `ESTORNO`).
   - `model/EStatusOperacao.java` (`PENDENTE`, `EFETIVADA`, `CANCELADA`, `FALHA`, `ESTORNADA`).
   - `model/RegistroOperacao.java` (tabela `REGISTRO_OPERACAO` com `@Version`, FK opcional para `TRANSACAO`, FK opcional para `RESGATE_VANTAGEM` e auto-relacionamento `OPERACAO_ORIGINAL_ID` para vincular estorno à operação original).
   - `command/OperacaoCommand.java`, `command/EnviarMoedasCommand.java`, `command/ResgatarVantagemCommand.java`, `command/EstornarOperacaoCommand.java`, `command/OperacaoFactory.java`.
   - `repository/OperacaoRepository.java`.
   - `service/GerenciadorOperacoes.java` (Invoker transacional).
   - `controller/OperacaoController.java`:
     - `POST /api/operacoes/envio` (`@PerfilPermitido(PROFESSOR)`) — cria operação (execução imediata por padrão ou `PENDENTE` quando solicitada como agendada/confirmação pendente).
     - `POST /api/operacoes/resgate` (`@PerfilPermitido(ALUNO)`) — cria operação de resgate (imediata ou `PENDENTE`).
     - `POST /api/operacoes/{id}/executar` (`DONO` ou `ADMINISTRADOR`) — efetiva operação em estado `PENDENTE`.
     - `POST /api/operacoes/{id}/cancelar` (`DONO` ou `ADMINISTRADOR`) — cancela operação ainda em estado `PENDENTE`.
     - `GET /api/operacoes` (`ALUNO`, `PROFESSOR`, `ADMINISTRADOR`) — consulta histórico de operações (filtrado pelo usuário logado; global para `ADMINISTRADOR`).
     - `POST /api/operacoes/{id}/estornar` (`@PerfilPermitido(ADMINISTRADOR)`) — executa estorno administrativo gerando operação compensatória.
   - `event/OperacaoEstornadaEvent.java` — escutado por `NotificacaoEmailService` (`@TransactionalEventListener(AFTER_COMMIT)` + `@Async`) para notificar os envolvidos sobre a reversão.
2. **Integração com os serviços e entidades existentes:**
   - **`TransacaoController` e `ResgateController`:** Podem delegar a criação/execução de envios e resgates ao `GerenciadorOperacoes`, garantindo que **toda** movimentação de moedas fique registrada no histórico unificado sem quebrar os endpoints existentes (`/api/transacoes` e `/api/resgates`).
   - **`TransacaoMoedaService`:** Mantém o envio e ganha o método compensatório `reverterEnvio(Transacao, String motivo)` (debita do aluno se houver saldo, credita ao professor) e inclui entradas do tipo `ESTORNO` em `gerarExtrato(UsuarioLogado)`.
   - **`VantagemResgateService` e `ResgateVantagem`:** `ResgateVantagem` recebe suporte a invalidação/cancelamento de cupom (`cancelado = true` / status do cupom) e `Vantagem` ganha `reporEstoque()` (`quantidade++`). Ao estornar um resgate, o cupom é invalidado (impedindo conferência/uso posterior pela empresa em `SD08`), o saldo é devolvido ao aluno e o estoque é reposto atomicamente.
   - **Concorrência otimista (`@Version`):** Como `Usuario`, `Vantagem` e `RegistroOperacao` possuem `@Version`, tentativas simultâneas de utilizar um cupom pela empresa e estorná-lo pelo administrador (ou duplo estorno) resultam em `ObjectOptimisticLockingFailureException` já tratada pelo `ApiExceptionHandler` com **HTTP 409 Conflict**.
   - **Integração com a 2.1 (Configurações):** Tanto o envio quanto o resgate e as janelas/regras de estorno consultam o Singleton `ConfiguracaoSistema` (ex.: prazo máximo para estorno e regras de uso de moedas).
3. **Front-end (React — `frontend/src`):**
   - Tela de histórico de operações para alunos e professores (com ação de cancelar/executar operações `PENDENTE`) e painel administrativo (`/admin/operacoes`) para auditoria global e execução de estornos com justificativa obrigatória, exibindo o vínculo explícito entre a operação original (`ESTORNADA`) e sua operação compensatória (`ESTORNO`).

### 3.1.5 Diagramas da Funcionalidade 2.6

- **Diagrama de Estados (`DE02`):** [`Diagramas/Release3/Estados/DE02_CicloVidaOperacao.png`](Estados/DE02_CicloVidaOperacao.png) ([fonte `.puml`](Estados/DE02_CicloVidaOperacao.puml))
- **Diagrama de Visão Geral (`DVG02`):** [`Diagramas/Release3/VisaoGeral/DVG02_HistoricoReversaoOperacoes.png`](VisaoGeral/DVG02_HistoricoReversaoOperacoes.png) ([fonte `.puml`](VisaoGeral/DVG02_HistoricoReversaoOperacoes.puml))

---

## 4. Quadro Síntese — Rastreabilidade Requisitos × Padrões × Arquitetura

| Funcionalidade | Padrão GoF | Padrões GRASP | Objeto Principal (Diagrama de Estados) | Fluxo Principal (Diagrama de Visão Geral) | Impacto Principal no TOKEN |
|---|---|---|---|---|---|
| **2.1 Configurações Centralizadas** | **Singleton** | Especialista, Controlador, Invenção Pura, Indireção, Variações Protegidas, Alta Coesão, Baixo Acoplamento | `ConfiguracaoSistema` (`NAO_INICIALIZADA` → `PADRAO_CARREGADA` → `ATIVA` ⇄ `EM_ATUALIZACAO`) | Consulta autenticada, atualização restrita a `ADMINISTRADOR` com validação/rollback e consumo interno pelos módulos | Novo perfil `ADMINISTRADOR`; remoção de constantes fixas (`VALORMENSAL_PADRAO`); prazo de validade em `ResgateVantagem`; limites em `VantagemService` e `TransacaoMoedaService` |
| **2.6 Histórico e Reversão de Operações** | **Command** | Polimorfismo, Controlador, Criador, Especialista, Invenção Pura, Indireção, Variações Protegidas, Alta Coesão, Baixo Acoplamento | `RegistroOperacao` (`PENDENTE` → `EFETIVADA` / `CANCELADA` / `FALHA`; `EFETIVADA` → `ESTORNADA` ou conclusão definitiva) | Solicitação (imediata ou pendente), execução, cancelamento, consulta de histórico e estorno administrativo com operação compensatória | Nova camada `command/` + `GerenciadorOperacoes` + `RegistroOperacao` com auto-relacionamento de estorno; `ExtratoDTO` com `ESTORNO`; invalidação de cupom e reposição de estoque no estorno |
