# Relatório de refatorações

Este documento lista as refatorações feitas no SPaços: mudanças na estrutura do código que não alteram o comportamento para o usuário. Para cada uma, registra o problema, a mudança e como o comportamento foi preservado. No fim, lista as refatorações identificadas e ainda não feitas.

Em todas as refatorações, a garantia de que nada mudou para o usuário veio da suíte automatizada: os testes existentes continuaram passando sem alteração na CI, e testes novos foram adicionados para o código extraído.

## 1. Refatorações realizadas

### 1.1 Cálculo de distância extraído para `app/core/geo` (backend)

- **Commit:** `ee74549`, de 18/11/2026, por Rafael Sales.
- **Problema:** a função `distance_m`, que calcula a distância entre duas coordenadas pela fórmula de haversine, ficava dentro do adaptador do GTFS da SPTrans (`app/integrations/sptrans_gtfs.py`). O planejador de roteiros (`app/services/itinerary_planner.py`) importava essa função do adaptador, criando uma dependência de um serviço em uma integração externa só para um cálculo geográfico. A busca por proximidade, então em desenvolvimento, também precisaria dela.
- **Mudança:** a função foi movida para um módulo novo, `app/core/geo.py`, com o raio da Terra como constante nomeada (`EARTH_RADIUS_M`). O adaptador e o planejador passaram a importá-la de lá.
- **Técnica:** mover função; substituir número mágico por constante.
- **Verificação:** testes do adaptador da SPTrans e do planejador sem alteração; testes próprios em `server/tests/unit/test_geo.py`.

### 1.2 Hook de consulta e mensagem de erro reutilizáveis (frontend)

- **Commit:** `ab9e818`, de 17/11/2026, por Rafael Sales.
- **Problema:** a lógica de fazer uma requisição, cancelar a anterior e acompanhar o estado (carregando, sucesso, erro) estava escrita dentro de `usePlacesInBounds`, e a mensagem de erro com o botão "Tentar de novo" estava dentro de `MapStatus`. As próximas telas (detalhes do lugar, seção "Fora do óbvio", filtros) precisariam repetir as duas coisas.
- **Mudança:**
  - novo hook `useApiRequest` (`web/src/hooks/useApiRequest.js`), que faz a consulta, cancela a requisição anterior e expõe o estado com os valores de `RequestStatus`;
  - novo componente `RequestError` (`web/src/components/RequestError.jsx`), que mostra a mensagem da API ou uma mensagem padrão e oferece "Tentar de novo" quando o erro permite;
  - `usePlacesInBounds` passou a usar `RequestStatus`, e `MapStatus` passou a usar `RequestError`.
- **Técnica:** extrair função (hook); extrair componente.
- **Resultado:** hoje 22 arquivos do frontend usam `useApiRequest`, `RequestStatus` ou `RequestError`, entre eles a página do lugar, os roteiros, o clima, o transporte e os filtros.
- **Verificação:** testes de `MapStatus` e `usePlacesInBounds` sem alteração; testes novos em `web/src/hooks/useApiRequest.test.js`.

### 1.3 Conversão de coordenadas centralizada em `services/geo.js` (frontend)

- **Commit:** `ec9febc`, de 28/11/2026, por Gabriela Victor, feito junto com a issue #94 (transporte entre as paradas do roteiro).
- **Problema:** o backend devolve coordenadas em GeoJSON, na ordem `[longitude, latitude]`, e o Leaflet usa `[latitude, longitude]`. Essa inversão estava escrita dentro de `toPin`, em `services/places.js`. Para calcular o trajeto entre as paradas, o roteiro precisava da mesma conversão a partir do detalhe do lugar, dos favoritos e da busca, o que repetiria o código em vários lugares.
- **Mudança:** as funções `positionFromLocation` e `toPosition` foram criadas em `web/src/services/geo.js`, com a validação de que as coordenadas são números finitos. `services/places.js`, `services/favorites.js`, o rascunho do roteiro e o botão "Adicionar ao roteiro" passaram a usá-las.
- **Técnica:** extrair função.
- **Verificação:** testes de `services/places.test.js` sem alteração nos resultados esperados; testes novos em `web/src/services/geo.test.js`.

## 2. Refatorações pendentes

### 2.1 Estado compartilhado de favoritos e visitados

- **Onde:** `web/src/hooks/useFavorites.js` (183 linhas) e `web/src/hooks/useVisited.js` (137 linhas).
- **Problema:** os dois hooks seguem o mesmo desenho. Cada um busca uma lista do usuário logado, guarda o resultado junto com o usuário e a tentativa que o produziram, controla quais itens estão com uma requisição pendente, oferece um valor padrão para quando não há provedor e expõe funções para marcar, desmarcar e tentar de novo. Eles diferem apenas nas funções de serviço chamadas e nos nomes dos campos. Uma correção em um precisa ser repetida no outro.
- **Proposta:** extrair uma fábrica genérica de estado de lista do usuário, que receba as funções de buscar, adicionar e remover, e fazer `useFavorites` e `useVisited` serem instâncias dela, mantendo os nomes públicos atuais para não alterar os componentes.
- **Por que não foi feita:** `useVisited` foi escrito na reta final da entrega, e a extração mexeria em código de outra integrante já revisado e em uso. O time preferiu entregar a funcionalidade e registrar a duplicação.

### 2.2 Teste instável da página Explorar

- **Onde:** `web/src/pages/pages.test.jsx`.
- **Problema:** um teste da página Explorar falha de vez em quando e passa ao ser executado de novo. A causa ainda não foi investigada.
- **Proposta:** encontrar a causa e tornar o teste determinístico, para que uma falha na CI sempre indique um problema real.
