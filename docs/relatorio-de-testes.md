# Relatório de testes

Este documento registra os resultados dos testes do SPaços, seguindo o [plano de testes](plano-de-testes.md).

- **Data da medição:** 1º de dezembro de 2026.
- **Versão medida:** `server` no commit `6cd7d6a` e `web` no commit `db39b9d` (branches `master`), as mesmas versões apontadas pelo repositório principal.

## 1. Resumo

| Parte | Testes | Resultado | Cobertura |
|---|---|---|---|
| Backend: unidade e API | 862 | todos passaram | 96,16% do pacote `app/` |
| Backend: integração com MongoDB real | 36 | todos passaram | somada à anterior na CI |
| Backend: ferramenta de dados de demonstração | 49 | todos passaram | não medida |
| **Backend, total** | **947** | | |
| Frontend | 433, em 46 arquivos | todos passaram | 88,0% das instruções |
| **Total** | **1.380** | | |

Lint sem erros nos dois repositórios (Ruff no backend; ESLint sem avisos no frontend) e build de produção do frontend concluído.

## 2. Testes automatizados do backend

### 2.1 Execução

A CI roda em cada push e em cada pull request, em duas versões do Python (3.12 e 3.13), com um serviço MongoDB 8.0. As etapas são:

1. `ruff check .`
2. `pytest -m 'not integration'`: testes de unidade e de API, com banco simulado.
3. `pytest -m integration --cov-append`: testes de integração contra o MongoDB real, somando a cobertura à etapa anterior.
4. `pytest tools/demo_data/tests`: testes da ferramenta de dados de demonstração.

### 2.2 Cobertura

A cobertura de 96,16% foi medida na etapa de unidade e API, com cobertura de ramos ligada. O mínimo exigido é 80% (`--cov-fail-under=80`). A arquitetura inicial (ASR07) pedia ao menos 70% nos serviços, valor superado.

### 2.3 O que os testes de integração verificam

Os 36 testes com MongoDB real cobrem o que o banco simulado não reproduz:

- criação das coleções, dos validadores `$jsonSchema` e dos índices, inclusive sobre coleções que já tinham dados, sem perdê-los;
- índice único de e-mail dos usuários, que interrompe a inicialização se houver e-mails duplicados, sem apagar nada;
- documentos de lugares, roteiros e visitados aceitos pelos validadores, e valores fora dos limites rejeitados;
- consultas geoespaciais por raio (`$nearSphere`) e por área visível, com a ordem dos resultados;
- combinações de filtros da busca: categoria, zona, gratuidade, preço máximo e texto sem acentos;
- importação de uma captura do Mapas Culturais até os lugares públicos, e sincronização parcial quando o validador rejeita um documento;
- página do lugar disponível com a agenda fora do ar, com e sem cache;
- exclusão dos lugares já visitados na consulta ao banco.

## 3. Testes automatizados do frontend

### 3.1 Execução

A CI roda em cada push e em cada pull request, com Node.js 24:

1. `npm run lint -- --max-warnings=0`
2. `npm run test:ci` (Vitest com cobertura)
3. `npm run build`

### 3.2 Cobertura

| Métrica | Cobertura |
|---|---|
| Instruções | 87,99% (1.715 de 1.949) |
| Ramos | 87,51% (1.339 de 1.530) |
| Funções | 88,49% (554 de 626) |
| Linhas | 88,10% (1.496 de 1.698) |

### 3.3 Distribuição dos 46 arquivos de teste

| Camada | Arquivos | Exemplos |
|---|---|---|
| Serviços | 7 | `services/places.test.js`, `services/itineraries.test.js` |
| Hooks | 9 | `hooks/useItineraryEditor.test.js`, `hooks/useVisited.test.jsx` |
| Componentes | 20 | `components/ItineraryTimeline.test.jsx`, `components/Map.test.jsx` |
| Páginas e funções das páginas | 10 | `pages/Rotas.test.jsx`, `pages/itineraryDraft.test.js` |

A ligação entre esses arquivos e as user stories está na [matriz de rastreabilidade](plano-de-testes.md#7-matriz-de-rastreabilidade).

## 4. Testes de aceitação (BDD)

Os cenários foram escritos em Gherkin (Dado / Quando / Então) e executados manualmente sobre a aplicação completa em Docker Compose.

### 4.1 Cenários executados

Executados pelo time e descritos no relatório da entrega (Tabela 4):

| Fluxo | Página | Comportamentos verificados |
|---|---|---|
| Autenticação e contas | `/login` | criação de conta, sessão mantida no navegador, bloqueio de e-mail duplicado e rejeição de credenciais inválidas |
| Descoberta cultural | `/` | seleção "Fora do óbvio" alternando zonas da cidade, com bairro, descrição curta e selos |
| Mapa e área visível | `/explorar` | pinos agrupados conforme o movimento e o zoom, lista lateral sincronizada, sem inferir gratuidade |
| Busca e filtros combinados | `/explorar` | filtragem conjunta por nome, grupos de interesse, zonas e preço ou gratuidade |
| Endereço e proximidade | `/explorar` | busca de endereço, círculo de raio ajustável e lista ordenada por distância |
| Detalhes do lugar | `/lugar/:id` | descrição, endereço, horários, acesso, selos e programação cultural |
| Espaços favoritos | `/salvos` | adicionar e remover favoritos, lista persistida, exigência de login e isolamento entre usuários |

Durante essa execução, o time encontrou uma ambiguidade nos textos de ajuda das duas barras de busca de `/explorar` e ajustou os placeholders.

### 4.2 Cenários das funcionalidades novas

As funcionalidades abaixo foram integradas depois da execução da seção 4.1. Os cenários já estão escritos, mas **ainda não foram executados manualmente**. O comportamento descrito neles é coberto pelos testes automatizados indicados na matriz de rastreabilidade.

| Fluxo | Página | Cenário | Situação |
|---|---|---|---|
| Criar roteiro | `/rotas` | Dado um usuário logado, quando ele cria um roteiro com título, data e paradas e salva, então o roteiro aparece na lista de roteiros | a executar |
| Reordenar paradas | `/rotas/:id` | Dado um roteiro com três paradas, quando o usuário arrasta a última para o início e salva, então a nova ordem é mantida ao reabrir | a executar |
| Adicionar pela página do lugar | `/lugar/:id` | Dado um usuário logado na página de um espaço, quando ele usa "Adicionar ao roteiro", então o espaço vira a última parada do roteiro escolhido | a executar |
| Conflito de horário | `/rotas/:id` | Dada uma parada marcada para um horário em que o espaço está fechado, quando o roteiro é verificado, então a parada mostra um aviso, sem impedir o salvamento | a executar |
| Paradas no mapa | `/rotas/:id` | Dado um roteiro com paradas, quando a página abre, então o mapa mostra os pinos numerados na ordem do roteiro, ligados por uma linha | a executar |
| Clima do dia | `/rotas/:id` | Dado um roteiro com data nos próximos dias, quando a página abre, então aparece a previsão do tempo para esse dia | a executar |
| Transporte entre paradas | `/rotas/:id` | Dadas duas paradas com horário, quando a página abre, então aparece entre elas a sugestão de transporte público ou a estimativa de caminhada | a executar |
| Marcar como visitado | `/lugar/:id` e cards | Dado um usuário logado, quando ele marca "Já visitei" em um espaço, então o espaço aparece na aba "Destinos visitados" de `/salvos` | a executar |
| Ocultar visitados | `/explorar` e `/` | Dado um usuário com espaços visitados, quando ele liga "Ocultar locais já visitados", então esses espaços somem do mapa, da lista e da seleção "Fora do óbvio" | a executar |
| Sem login, sem chave | `/explorar` | Dado um visitante sem sessão, quando ele abre um link com `?ineditos=1`, então a chave não aparece e nenhum espaço é ocultado | a executar |
| Páginas institucionais | rodapé | Dado qualquer visitante, quando ele segue os links do rodapé, então abrem as páginas Sobre, Termos, Privacidade e Acessibilidade, e um endereço inexistente mostra a página "não encontrada" | a executar |

Quando um cenário for executado, a coluna "Situação" deve registrar a data, quem executou e o resultado.

## 5. Limitações conhecidas

- **Teste instável:** um teste de `web/src/pages/pages.test.jsx` (página Explorar) falha de vez em quando e passa ao ser executado de novo. A falha já existia antes das funcionalidades desta entrega e ainda não foi investigada.
- **Arrastar e soltar:** o jsdom não simula o arraste com ponteiro. Os testes automáticos cobrem os botões de mover para cima e para baixo, a presença de uma alça de arrastar acessível pelo teclado e a função que calcula a nova ordem (`dragMove`). O arraste com mouse foi conferido manualmente no navegador.
- **APIs externas:** os testes usam respostas simuladas. Uma mudança no formato das APIs reais só seria percebida na execução da aplicação.
- **Olho Vivo (SPTrans):** a consulta em tempo real não pôde ser testada com a API real, porque o token de acesso foi recusado. O transporte entre paradas usa o GTFS, que é testado.
- **Tela de login:** não há arquivo de teste dedicado à tela de login no frontend. O fluxo é coberto pelos testes de API do backend e pelo cenário BDD de autenticação.
