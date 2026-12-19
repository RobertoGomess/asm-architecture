# ADR-006: Migração da Onion Architecture para Clean Architecture

- **Status:** Aceito
- **Data:** 2026-12-13
- **Decisores:** 
- **Substitui:** [ADR-003](ADR-003-adocao-onion-architecture.md)

## Contexto

Na Fase 1, a aplicação ([FIAP-SOAT28-Tech-Challenge](https://github.com/vinirezend/FIAP-SOAT28-Tech-Challenge), C# / .NET) foi construída seguindo a **Onion Architecture** (ADR-003), com os projetos `Oficina.Domain`, `Oficina.Application`, `Oficina.Infrastructure` e `Oficina.Api`. A regra de dependência para o centro foi respeitada, mas a camada `Application` foi organizada em **services por entidade** (`ClienteService`, `OrdemServicoService`, `OrcamentoService` etc.), e isso trouxe problemas à medida que o sistema cresceu:

- **Services sem limite de tamanho:** cada service acumula todas as operações de uma entidade. O `OrdemServicoService` chegou a quase 400 linhas, misturando consulta, transição de status, orçamento e cálculo de tempo médio.
- **Responsabilidades misturadas:** a `Application` conhece templates HTML, textos de tela, rotas e detalhes do envio de e-mail (`Templates/`, `EnvioLinkAssinadoService`).
- **Regras de negócio fora do domínio:** parte das regras da OS (etapas do fluxo, recusa do orçamento) estava nos services, e não nas entidades.
- **Controllers com muitas dependências:** cada controller recebia o service inteiro no construtor e, em alguns casos, acessava repositórios diretamente (ex.: `UsuarioController` → `IUsuarioRepository`).
- **Intenção pouco visível:** pela estrutura de pastas não era possível ver *o que* o sistema faz, apenas *sobre quais entidades* ele opera.

Além disso, o **Tech Challenge da Fase 2** exige a refatoração do código aplicando **Clean Architecture ou Arquitetura Hexagonal**, com o registro da escolha em ADR (ver [`CheckList-Fase2.md`](../CheckList-Fase2.md), item 1).

O ADR-003 já previa esse caminho: descartou a Clean Architecture apenas pela cerimônia em um MVP e registrou que, por as duas compartilharem a mesma regra de dependência, a migração teria custo baixo.

## Decisão

Migrar a aplicação para **Clean Architecture**, substituindo os services por entidade por **casos de uso (use cases / interactors)**, um por ação do usuário. A migração é **incremental, módulo a módulo**, sem alterar o contrato HTTP.

### Camadas e regra de dependência

Os quatro projetos da solution são mantidos; muda o que cada camada contém e como a `Application` é organizada.

```
Oficina.Api / Oficina.Infrastructure  →  Oficina.Application  →  Oficina.Domain
```

| Camada | Papel na Clean Architecture | O que fica aqui | O que **não** fica aqui |
|--------|-----------------------------|-----------------|-------------------------|
| `Oficina.Domain` | Entities | Entidades, value objects e regras de negócio válidas para qualquer aplicação (ex.: `OrdemServico.ObterEtapas`, `OrcamentoFoiRecusado`); interfaces de repositório | Acesso a dados, HTTP, textos de tela |
| `Oficina.Application` | Use Cases | Use cases (interactors), seus contratos (input boundary), Inputs/Outputs e portas para serviços técnicos (ex.: `INotificadorCliente`) | SQL, HTML, templates, rotas, textos exibidos ao usuário |
| `Oficina.Api` | Interface Adapters | Controllers, Requests/Responses e **presenters** (Output → Response) | Regra de negócio, acesso a repositório |
| `Oficina.Infrastructure` | Frameworks & Drivers | Repositórios (Dapper/PostgreSQL), SMTP (MailKit/Brevo), JWT, links assinados, implementação das portas | Regra de negócio |

### Organização dos use cases

```
Oficina.Application/UseCases/<Feature>/
  Interfaces/I<Acao><Entidade>UseCase.cs   ← input boundary
  Dtos/<Acao><Entidade>Input.cs            ← entrada (sealed record)
  Dtos/<Entidade>Output.cs                 ← saída (sealed record, só dados)
  <Acao><Entidade>UseCase.cs               ← interactor, método ExecutarAsync

Oficina.Api/Presenters/<Entidade>Presenter.cs
```

### Regras adotadas

1. **Um use case por ação do usuário**, com uma interface própria e método único `ExecutarAsync`.
2. **Input e Output são `sealed record` imutáveis**, sem atributos de framework. Validação de HTTP fica no Request; validação de negócio, no Domain.
3. **O Output carrega só dados** (ex.: `StatusOs`), nunca textos de exibição; o presenter decide como exibir.
4. **O use case retorna o Output e o controller chama o presenter.** É uma variação pragmática do *output boundary* do livro, que combina melhor com `TypedResults` do ASP.NET Core.
5. **Use case não chama outro use case.** Lógica compartilhada vira um componente da própria feature (ex.: `MontadorAcompanhamentoOrdemServico`).
6. **Serviços técnicos viram portas:** a `Application` define a interface e a `Infrastructure` implementa (ex.: `INotificadorCliente` concentra template, assunto e link assinado).
7. **Regra que pertence à entidade fica na entidade**, testável sem mocks.
8. **Controllers sem dependências no construtor:** cada action recebe só o use case que executa, via `[FromServices]`.
9. **O contrato HTTP não muda:** mesmas rotas, status, corpos e mensagens. Os testes BDD (`Oficina.IntegrationTests`) são a rede de segurança da migração.

O passo a passo, o checklist de PR e as convenções de nomes ficam no guia do repositório da aplicação: [`docs/clean-architecture-use-cases.md`](https://github.com/vinirezend/FIAP-SOAT28-Tech-Challenge/blob/main/docs/clean-architecture-use-cases.md).

### Estratégia e situação da migração (em 2026-12-13)

| Módulo | Situação |
|--------|----------|
| Cliente (molde para CRUDs) | ✅ Migrado (PR #72) |
| Acompanhamento da OS (molde para orquestração) | ✅ Migrado (PR #72) |
| Veículo | ✅ Migrado (PR #76) |
| Insumo | ✅ Migrado (PR #78) |
| Colaborador | 🔄 Em revisão (PR #77) |
| Serviço, Status | ⏳ Pendente (seguem o molde de Cliente) |
| Orçamento + `EnvioLinkAssinadoService` | ⏳ Pendente (migrar juntos; leva `Templates` para fora da `Application`) |
| Ordem de Serviço | ⏳ Pendente (o maior; migrar por último) |
| Autenticação e `UsuarioController` | ⏳ Pendente (`AutenticarUsuarioUseCase`; remover acesso direto ao repositório) |

## Alternativas consideradas

### Manter a Onion Architecture (ADR-003)
A regra de dependência já estava correta, mas manter os services por entidade não resolve o crescimento das classes nem a mistura de responsabilidades. Também não atende de forma explícita ao requisito da Fase 2. **Descartada.**

### Arquitetura Hexagonal (Ports & Adapters)
Também aceita pelo Tech Challenge e compatível com o que foi feito (portas como `INotificadorCliente` são um conceito hexagonal). Porém, a Hexagonal não prescreve como organizar o núcleo da aplicação, e o problema principal do projeto está justamente aí (services grandes). A Clean Architecture dá uma resposta direta com use cases, boundaries e presenters, e o time já tinha a referência (Martin, 2017) e a Onion como ponto de partida. **Descartada**, mas a ideia de portas e adaptadores foi incorporada.

### Reescrever a aplicação de uma vez (big bang)
Migrar todos os services em um único PR reduziria o período de convivência entre os dois estilos, mas aumentaria muito o risco de regressão e de conflitos entre os membros do time, com o prazo da Fase 2 correndo. **Descartada** em favor da migração incremental por módulo.

## Consequências

**Positivas**
- (+) Classes pequenas e coesas, cada uma com uma única responsabilidade; a pasta `UseCases/` mostra o que o sistema faz.
- (+) Use cases testáveis isoladamente com mocks de repositórios e portas; regras do domínio testáveis sem mocks.
- (+) Detalhes técnicos (HTML, templates, rotas, SMTP) saem da `Application`, o que facilita trocar provedor de e-mail (ADR-005) ou banco (ADR-004).
- (+) Controllers finos, sem regra de negócio e sem acesso a repositório.
- (+) Atende ao requisito de refatoração da Fase 2 do Tech Challenge.
- (+) Fronteiras por feature ajudam numa futura extração para microsserviços.

**Negativas / trade-offs**
- (–) Mais arquivos e tipos: interface, Input, Output, use case e presenter para cada ação.
- (–) Mais mapeamentos (Request → Input → Entidade → Output → Response).
- (–) Durante a migração, os dois estilos convivem (services e use cases), assim como três convenções de DTO (`Api/DTO`, `Application/DTOs` e `UseCases/*/Dtos`), o que exige atenção de quem entra no projeto.
- (–) Exige disciplina para respeitar as regras; o checklist de PR do guia ajuda, e testes de arquitetura (ex.: NetArchTest) podem reforçar.
- (–) Pendências já conhecidas a resolver ao longo da migração: exceções genéricas mapeadas para 400 (criar `DomainException`/`NaoEncontradoException`), rota escrita à mão no `NotificadorCliente` e padronização de namespaces de teste.
- (–) As interfaces de repositório continuam no `Domain` (no livro, o gateway pertence à camada de use cases). A dependência continua apontando para dentro, então a mudança foi considerada opcional.

## Referências
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Pearson, 2017.
- Martin, Robert C. *The Clean Architecture* (2012). https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- Cockburn, Alistair. *Hexagonal Architecture* (2005).
- Guia de migração do projeto: [`docs/clean-architecture-use-cases.md`](https://github.com/vinirezend/FIAP-SOAT28-Tech-Challenge/blob/main/docs/clean-architecture-use-cases.md)
- [ADR-003: Adoção da Onion Architecture](ADR-003-adocao-onion-architecture.md)
