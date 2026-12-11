# `src/stdlib/cljn/pedestal/route.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/pedestal](stdlib-cljn-pedestal) · **Source:** [route.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj) · **Language:** Clojure · **Lines:** 98 · **Functions:** 6 (6 documented)

## Overview

cljn.pedestal.route — roteador linear determinístico (ADR-0013 §10).

Módulo built-in de propriedade do compilador. Uma rota é um mapa
{:segments [seg...] :method :get :name :n :handler fn}, onde cada `seg` é uma
string literal ou uma keyword de captura de um segmento (:param). O roteamento é
um interceptor normal: seu :enter casa o path/método da requisição e produz a
resposta do handler, ou 404 (sem casamento de path) / 405 (path casa, método
não). Casamento linear O(rotas × segmentos); uma trie fica para depois de o
benchmark de rotas justificar (ADR-0013). Rotas duplicadas (mesmos segmentos e
método) são rejeitadas na criação.

## At a glance

- **Defines:** 1 defn, 5 defn-
- **Entry points** (public or exported): `router`
- **Used by:** [connector.clj](stdlib-cljn-pedestal-connector_clj) (1)
- **Depends on:** [request.clj](stdlib-cljn-http-request_clj) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L14) | defn- | `path-segments` | Segmentos não-vazios de um path absoluto: "/a/b" -> ["a" "b"], "/" -> []. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L22) | defn- | `match-segs` | Casa os `route-segs` contra os `req-segs`, acumulando parâmetros capturados em `params`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L40) | defn- | `find-route` | Varredura linear das `routes` contra os `segs` e o `method` da requisição a partir do índice `i`. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L55) | defn- | `dup?` | Verdadeiro se `routes` contém duas rotas com mesmos :segments e :method. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L65) | defn- | `dup-from?` | Verdadeiro se alguma rota de `routes` a partir de `j` casa segmentos+método com `ref`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L77) | defn | `router` | Constrói o interceptor de roteamento para `routes` (vetor de rotas). |

## Items

### `path-segments`

**defn-** · `private` · [lines 14–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L14-L20)

```clojure
(defn- path-segments [path])
```

Segmentos não-vazios de um path absoluto: "/a/b" -> ["a" "b"], "/" -> [].
Descarta as strings vazias produzidas pelas barras de borda/adjacentes.

### `match-segs`

**defn-** · `private` · [lines 22–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L22-L38)

```clojure
(defn- match-segs [route-segs req-segs params])
```

Casa os `route-segs` contra os `req-segs`, acumulando parâmetros capturados em
`params`. Devolve o mapa de parâmetros no casamento, ou nil se não casar. Uma
keyword em `route-segs` captura o segmento correspondente; uma string casa
literalmente.

**Used by** (1): `find-route` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L48))  

### `find-route`

**defn-** · `private` · [lines 40–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L40-L53)

```clojure
(defn- find-route [routes segs method i n path-match])
```

Varredura linear das `routes` contra os `segs` e o `method` da requisição a
partir do índice `i`. Devolve {:route r :params p} no casamento; senão {:status
405} se algum path casou com método divergente, ou {:status 404}.

**Used by** (1): `router` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L91))  
**Calls** (2): [`method`](stdlib-cljn-http-request_clj), [`match-segs`](stdlib-cljn-pedestal-route_clj)  

### `dup?`

**defn-** · `private` · [lines 55–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L55-L63)

```clojure
(defn- dup? [routes i n])
```

Verdadeiro se `routes` contém duas rotas com mesmos :segments e :method.

**Used by** (1): `router` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L83))  
**Calls** (1): [`dup-from?`](stdlib-cljn-pedestal-route_clj)  

### `dup-from?`

**defn-** · `private` · [lines 65–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L65-L75)

```clojure
(defn- dup-from? [routes ref j n])
```

Verdadeiro se alguma rota de `routes` a partir de `j` casa segmentos+método com
`ref`.

**Used by** (1): `dup?` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L61))  
**Calls** (1): [`method`](stdlib-cljn-http-request_clj)  

### `router`

**defn** · `public` · [lines 77–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L77-L97)

```clojure
(defn router [routes])
```

Constrói o interceptor de roteamento para `routes` (vetor de rotas). Lança um
mapa de erro categorizado se houver rotas ambíguas (mesmos segmentos e método).
O :enter casa a requisição e produz a resposta do handler, ou 404/405. Construção
pura; sem preguiça.

**Used by** (1): `create-router-connector` in [connector.clj](stdlib-cljn-pedestal-connector_clj) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/connector.clj#L39))  
**Calls** (4): [`method`](stdlib-cljn-http-request_clj), [`request`](stdlib-cljn-http-request_clj), [`dup?`](stdlib-cljn-pedestal-route_clj), [`find-route`](stdlib-cljn-pedestal-route_clj)
