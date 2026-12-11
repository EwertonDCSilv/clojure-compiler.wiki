# `src/stdlib/cljn/pedestal/route.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/pedestal](stdlib-cljn-pedestal) · **Source:** [route.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj) · **Language:** Clojure · **Lines:** 98 · **Functions:** 6 (6 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L14) | defn- | `path-segments` | Segmentos não-vazios de um path absoluto: "/a/b" -> ["a" "b"], "/" -> []. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L22) | defn- | `match-segs` | Casa os `route-segs` contra os `req-segs`, acumulando parâmetros capturados em `params`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L40) | defn- | `find-route` | Varredura linear das `routes` contra os `segs` e o `method` da requisição a partir do índice `i`. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L55) | defn- | `dup?` | Verdadeiro se `routes` contém duas rotas com mesmos :segments e :method. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L65) | defn- | `dup-from?` | Verdadeiro se alguma rota de `routes` a partir de `j` casa segmentos+método com `ref`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L77) | defn | `router` | Constrói o interceptor de roteamento para `routes` (vetor de rotas). |

## Items

### `path-segments`

**defn-** · `private` · [lines 14–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L14-L20)

```clojure
(defn- path-segments [path])
```

Segmentos não-vazios de um path absoluto: "/a/b" -> ["a" "b"], "/" -> [].
Descarta as strings vazias produzidas pelas barras de borda/adjacentes.

### `match-segs`

**defn-** · `private` · [lines 22–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L22-L38)

```clojure
(defn- match-segs [route-segs req-segs params])
```

Casa os `route-segs` contra os `req-segs`, acumulando parâmetros capturados em
`params`. Devolve o mapa de parâmetros no casamento, ou nil se não casar. Uma
keyword em `route-segs` captura o segmento correspondente; uma string casa
literalmente.

### `find-route`

**defn-** · `private` · [lines 40–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L40-L53)

```clojure
(defn- find-route [routes segs method i n path-match])
```

Varredura linear das `routes` contra os `segs` e o `method` da requisição a
partir do índice `i`. Devolve {:route r :params p} no casamento; senão {:status
405} se algum path casou com método divergente, ou {:status 404}.

### `dup?`

**defn-** · `private` · [lines 55–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L55-L63)

```clojure
(defn- dup? [routes i n])
```

Verdadeiro se `routes` contém duas rotas com mesmos :segments e :method.

### `dup-from?`

**defn-** · `private` · [lines 65–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L65-L75)

```clojure
(defn- dup-from? [routes ref j n])
```

Verdadeiro se alguma rota de `routes` a partir de `j` casa segmentos+método com
`ref`.

### `router`

**defn** · `public` · [lines 77–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/route.clj#L77-L97)

```clojure
(defn router [routes])
```

Constrói o interceptor de roteamento para `routes` (vetor de rotas). Lança um
mapa de erro categorizado se houver rotas ambíguas (mesmos segmentos e método).
O :enter casa a requisição e produz a resposta do handler, ou 404/405. Construção
pura; sem preguiça.
