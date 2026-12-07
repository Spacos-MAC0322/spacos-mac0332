# Plano de testes

Este documento descreve como o SPaços é testado: o que se verifica em cada nível, com quais ferramentas, em que ambiente e com quais critérios um código é considerado pronto para entrar na branch principal. Os resultados obtidos estão em [relatorio-de-testes.md](relatorio-de-testes.md).

## 1. Objetivos

- Garantir que cada user story implementada tenha seu comportamento verificado de forma automática, no backend e no frontend.
- Detectar regressões antes do merge, rodando toda a suíte a cada push e a cada pull request.
- Verificar as integrações com as fontes de dados abertos (Mapas Culturais, GeoSampa, Open-Meteo, SPTrans e Nominatim) sem depender da disponibilidade delas durante os testes.
- Validar os fluxos completos, do navegador ao banco, com cenários de aceitação no formato BDD.

## 2. Escopo

Dentro do escopo:

- **Backend** (`server/`): rotas da API, serviços, repositórios, esquemas Pydantic, segurança (hash de senha e JWT), adaptadores das APIs externas, rotinas de importação e sincronização e a ferramenta de dados de demonstração (`tools/demo_data`).
- **Banco de dados**: validadores `$jsonSchema`, índices e consultas geoespaciais do MongoDB. A especificação do banco está em [server/database/docs/Spacos_Documentacao_Tecnica_MongoDB.pdf](../server/database/docs/Spacos_Documentacao_Tecnica_MongoDB.pdf).
- **Frontend** (`web/`): serviços de acesso à API, hooks, funções puras (rascunho do roteiro, formatação), componentes e páginas.

Fora do escopo:

- Testes de carga e desempenho.
- Testes automatizados de ponta a ponta em navegador real. Esses fluxos são cobertos pelos cenários BDD executados manualmente (seção 3.5).
- Disponibilidade das APIs externas em produção. Os testes simulam as respostas delas.

## 3. Níveis de teste

### 3.1 Testes de unidade (backend)

- **O que verificam:** funções e classes isoladas, como esquemas, cálculo de distância, interpretação de preço em texto, curadoria, regras de horário do roteiro e adaptadores das APIs externas.
- **Ferramentas:** pytest, pytest-asyncio e pytest-cov.
- **Dependências externas:** o MongoDB é substituído por `mongomock-motor`. As chamadas HTTP passam por um `MockTransport` do httpx com respostas roteirizadas, e um relógio manual evita esperas reais em testes de cache e de nova tentativa.
- **Onde ficam:** `server/tests/unit/` e os arquivos `server/tests/test_*.py`.

### 3.2 Testes de API (backend)

- **O que verificam:** cada rota do FastAPI por meio de um cliente HTTP assíncrono (`httpx.AsyncClient` com `ASGITransport`), incluindo códigos de status, formato das respostas, autenticação e tratamento de erros.
- **Dependências externas:** as mesmas dos testes de unidade. O banco é simulado e as APIs externas respondem com dados de exemplo (`server/tests/fixtures/`).
- **Onde ficam:** `server/tests/test_*_api.py` e demais arquivos na raiz de `server/tests/`.

### 3.3 Testes de integração com MongoDB real (backend)

- **O que verificam:** comportamentos que o banco simulado não reproduz, como os validadores `$jsonSchema`, os índices (por exemplo, o índice único de e-mail dos usuários), as consultas geoespaciais (`$nearSphere`, `2dsphere`), os filtros combinados da busca e a importação de dados até os lugares públicos.
- **Como rodam:** marcados com `@pytest.mark.integration` e executados contra uma instância real indicada por `MONGODB_TEST_URI`. Localmente, sem essa variável, são pulados. Na CI, a ausência da variável faz o teste falhar, para que nunca deixem de rodar sem aviso.
- **Onde ficam:** principalmente em `server/tests/test_database_integration.py` e em `server/tests/integration/`. O que define um teste de integração é a marca, não a pasta: `server/tests/integration/` também tem testes de API com banco simulado.

### 3.4 Testes de componentes e de páginas (frontend)

- **O que verificam:** serviços (montagem dos parâmetros da API e conversão das respostas), hooks, funções puras do roteiro e o comportamento visível dos componentes e páginas: o que aparece na tela, o que acontece ao clicar ou digitar, a URL resultante e a acessibilidade (papéis e nomes acessíveis).
- **Ferramentas:** Vitest, Testing Library (`@testing-library/react`, `user-event`, `jest-dom`) e jsdom. A cobertura é medida com o provedor v8.
- **Dependências externas:** os serviços que chamam a API são substituídos por funções simuladas (`vi.mock`), e os contextos de autenticação, favoritos e visitados recebem valores de teste. O jsdom não calcula layout, então os testes do mapa definem um tamanho para o elemento.
- **Onde ficam:** ao lado do código, em `web/src/**/*.test.js` e `web/src/**/*.test.jsx`.

### 3.5 Testes de aceitação (BDD, manuais)

- **O que verificam:** os fluxos completos sob a perspectiva do usuário, com navegador, servidor e banco integrados.
- **Formato:** cenários em Gherkin (Dado / Quando / Então), derivados dos critérios de aceite das user stories.
- **Ambiente:** a aplicação completa rodando com Docker Compose (seção 5), com dados importados do Mapas Culturais.
- **Registro:** cada cenário é marcado como executado ou a executar, com a data e quem executou. O resumo está no [relatório de testes](relatorio-de-testes.md#4-testes-de-aceitação-bdd).

### 3.6 Ferramenta de dados de demonstração

- **O que verificam:** a geração reproduzível de dados de demonstração, a CLI, o armazenamento e a inicialização do modo demo, sem serviços externos.
- **Onde ficam:** `server/tools/demo_data/tests/`.

## 4. Análise estática

- **Backend:** Ruff (`ruff check .`), com a configuração de `server/pyproject.toml` (limite de 88 colunas).
- **Frontend:** ESLint (`npm run lint -- --max-warnings=0`), com as regras de React Hooks e React Refresh. Qualquer aviso conta como falha.
- **Build:** o frontend precisa gerar o build de produção (`npm run build`) sem erros.

## 5. Ambiente

| Item | Backend | Frontend |
|---|---|---|
| Linguagem | Python 3.12 e 3.13 | Node.js 24 |
| Executor | pytest | Vitest |
| Banco nos testes | mongomock-motor; MongoDB 8.0 real nos testes de integração | não acessa banco |
| APIs externas | respostas simuladas | serviços simulados |
| CI | GitHub Actions, `server/.github/workflows/ci.yml` | GitHub Actions, `web/.github/workflows/ci.yml` |

Comandos para rodar localmente:

```bash
# Backend (dentro de server/)
python -m pip install -e '.[test,lint]'
python -m ruff check .
python -m pytest -m 'not integration'
MONGODB_TEST_URI=mongodb://localhost:27017 python -m pytest -m integration --cov-append
python -m pytest tools/demo_data/tests --no-cov -q

# Frontend (dentro de web/)
npm ci
npm run lint -- --max-warnings=0
npm run test:ci
npm run build
```

Para os testes de aceitação, a aplicação roda com `docker compose up` na raiz do repositório, conforme o [README](../README.md).

## 6. Critérios de entrada e de saída

Um pull request só é integrado à branch principal quando:

1. A CI do repositório está verde: lint, todos os testes e, no frontend, o build.
2. A cobertura do backend é de pelo menos 80% no pacote `app/`, com cobertura de ramos ligada. O pytest falha abaixo desse valor (`--cov-fail-under=80` em `server/pyproject.toml`).
3. O código novo vem acompanhado de testes do comportamento que ele introduz ou corrige.

No frontend, a cobertura é medida e publicada a cada execução da CI, mas não há um limite mínimo configurado.

A revisão do pull request por outra pessoa do time é recomendada, mas não é obrigatória: as branches principais não têm proteção configurada no GitHub, e a maior parte dos pull requests foi integrada sem revisão formal.

## 7. Matriz de rastreabilidade

A tabela liga cada user story concluída aos arquivos de teste que verificam seu comportamento. Os caminhos do backend são relativos a `server/tests/`, e os do frontend, a `web/src/`.

| User story | Backend | Frontend |
|---|---|---|
| #1 Visualizar espaços no mapa | `test_places_api.py`, `test_place_repository.py`, `integration/test_places_api.py` | `components/Map.test.jsx`, `components/MapExplorer.test.jsx`, `components/MapStatus.test.jsx`, `components/MapPopupCard.test.jsx`, `hooks/usePlacesInBounds.test.js`, `services/places.test.js` |
| #2 Detalhes e programação de um espaço | `integration/test_place_detail.py`, `unit/test_place_service.py`, `test_mapas_culturais.py` | `pages/Lugar.test.jsx`, `components/EventList.test.jsx`, `components/eventDates.test.js`, `pages/placeFormat.test.js` |
| #3 Atrações próximas a uma localização | `unit/test_nearby_places.py`, `unit/test_geo.py`, `unit/test_geocoding_service.py`, `unit/test_nominatim.py`, `test_geocode_api.py` | `hooks/useProximitySearch.test.js`, `hooks/useAddressSearch.test.js`, `hooks/useGeolocation.test.js`, `components/LocationSearchControl.test.jsx`, `services/geocoding.test.js` |
| #4 Curadoria fora do circuito comercial | `unit/test_curation.py`, `unit/test_curation_service.py` | `components/DiscoverSection.test.jsx`, `components/PlaceCard.test.jsx`, `components/PlaceTag.test.jsx` |
| #5 Lugares inéditos pelo histórico de visitas | `integration/test_discover_unvisited.py`, `test_search_api.py` | `pages/ineditos.test.jsx`, `components/HideVisitedSwitch.test.jsx` |
| #6 Filtros por categoria, região e preço | `unit/test_search_service.py`, `unit/test_price_text.py`, `unit/test_geosampa.py`, `test_search_api.py`, `integration/test_search_filters.py` | `components/FilterPanel.test.jsx`, `hooks/useSearchFilters.test.jsx`, `services/searchFilters.test.js`, `components/PlaceTextSearch.test.jsx`, `pages/pages.test.jsx` |
| #11 Criar e organizar um roteiro | `unit/test_itinerary_schemas.py`, `unit/test_itinerary_repository.py`, `unit/test_itinerary_planner.py`, `test_itinerary_opening_hours.py`, `integration/test_itineraries_api.py`, `integration/test_itineraries_mongodb.py` | `pages/itineraryDraft.test.js`, `hooks/useItineraryEditor.test.js`, `hooks/useConflictCheck.test.js`, `components/ItineraryTimeline.test.jsx`, `components/ItineraryPlacePicker.test.jsx`, `components/AddToItinerary.test.jsx`, `pages/Rotas.test.jsx`, `services/itineraries.test.js` |
| #12 Itinerário traçado no mapa | coberto pelos testes de roteiro (#11) | `components/Map.test.jsx`, `pages/Rotas.test.jsx`, `services/geo.test.js` |
| #13 Previsão climática no dia do roteiro | `test_open_meteo.py`, `test_itineraries_weather.py` | `components/WeatherBadge.test.jsx`, `pages/weatherFormat.test.js` |
| #14 Transporte público entre as paradas | `unit/test_sptrans.py`, `unit/test_sptrans_integration.py`, `unit/test_itinerary_transit.py`, `test_itineraries_transit_api.py` | `components/TransitSegmentCard.test.jsx`, `pages/Rotas.test.jsx` |
| #16 Conta pessoal e login | `unit/test_auth_service.py`, `unit/test_security.py`, `integration/test_auth_api.py` | sem arquivo dedicado; o login aparece como pré-condição em `pages/Salvos.test.jsx` e `pages/Rotas.test.jsx` |
| #17 Lugares favoritos | `unit/test_user_repository.py`, `integration/test_user_lists.py` | `services/favorites.test.js`, `pages/Salvos.test.jsx` |
| #18 Destinos já visitados | `unit/test_user_repository.py`, `integration/test_user_lists.py` | `services/visited.test.js`, `hooks/useVisited.test.jsx`, `components/VisitedButton.test.jsx`, `pages/Salvos.visitados.test.jsx` |

Infraestrutura comum, sem user story própria: cliente HTTP e cache (`test_http_client*.py`, `test_cache.py`), configuração e inicialização (`test_config.py`, `test_startup_config.py`, `test_cors.py`, `test_error_handlers.py`, `test_health.py`, `test_serve.py`), banco (`test_database.py`, `test_schema.py`), importação e sincronização (`test_collect_mapas_script.py`, `test_import_mapas_snapshot.py`, `test_sync_places_job.py`, `unit/test_mapas_*.py`, `unit/test_place_enrichment.py`) e, no frontend, `hooks/useApiRequest.test.js` e `pages/institucionais.test.jsx`.

As user stories #7, #8, #9, #10 e #15 (filtros de acessibilidade, pet-friendly, famílias, espaços seguros LGBTQIAP+ e transporte acessível) não foram implementadas e por isso não têm testes.
