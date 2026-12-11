# `src/stdlib/cljn/http/request.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/http](stdlib-cljn-http) · **Source:** [request.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj) · **Language:** Clojure · **Lines:** 47 · **Functions:** 5 (5 documented)

## Overview

cljn.http.request — construtores e acessores de requisição HTTP (conector P1).

Módulo built-in de propriedade do compilador (ADR-0013). Uma requisição é um
mapa imutável {:method keyword :path string :headers mapa :body nil|string}.
A mesma forma é usada por test-request e pelo caminho de rede (ADR-0013 §10).

## At a glance

- **Defines:** 5 defn
- **Entry points** (public or exported): `request`, `method`, `path`, `valid?`, `validate`
- **Used by:** [route.clj](stdlib-cljn-pedestal-route_clj) (4), [connector.clj](stdlib-cljn-pedestal-connector_clj) (2), [service.clj](stdlib-cljn-pedestal-service_clj) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L8) | defn | `request` | Constrói uma requisição com `method` (keyword, ex.: :get) e `path` (string), com `body` opcional (nil por padrão) e `:headers` vazio. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L15) | defn | `method` | Método da requisição (keyword). |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L20) | defn | `path` | Caminho da requisição (string). |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L25) | defn | `valid?` | Verdadeiro se `x` é um mapa de requisição bem-formado: `:method` keyword, `:path` string, `:headers` mapa, `:body` nil/string/Bytes. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L35) | defn | `validate` | Devolve `x` se for uma requisição válida; senão lança um mapa de erro categorizado (ADR-0013 §7): {:cljn.error/domain :http :kind :invalid-request :operation :… |

## Items

### `request`

**defn** · `public` · [lines 8–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L8-L13)

```clojure
(defn request [method path])
(defn request [method path body])
```

Constrói uma requisição com `method` (keyword, ex.: :get) e `path` (string),
com `body` opcional (nil por padrão) e `:headers` vazio. Construção pura,
não-preguiçosa; sem validação semântica ainda (Planned: ADR-0013 §10).

**Used by** (5): `handler-interceptor` in [connector.clj](stdlib-cljn-pedestal-connector_clj) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/connector.clj#L20)), `test-request` in [connector.clj](stdlib-cljn-pedestal-connector_clj) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/connector.clj#L44)), `router` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L89)), `dispatch` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/service.clj#L16)), `serve-one!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/service.clj#L30))  
**Calls** (1): [`method`](stdlib-cljn-http-request_clj)  

### `method`

**defn** · `public` · [lines 15–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L15-L18)

```clojure
(defn method [req])
```

Método da requisição (keyword).

**Used by** (5): `request` in [request.clj](stdlib-cljn-http-request_clj) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L9)), `valid?` in [request.clj](stdlib-cljn-http-request_clj) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L26)), `find-route` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L41)), `dup-from?` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L73)), `router` in [route.clj](stdlib-cljn-pedestal-route_clj) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/route.clj#L91))  

### `path`

**defn** · `public` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L20-L23)

```clojure
(defn path [req])
```

Caminho da requisição (string).

### `valid?`

**defn** · `public` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L25-L33)

```clojure
(defn valid? [x])
```

Verdadeiro se `x` é um mapa de requisição bem-formado: `:method` keyword,
`:path` string, `:headers` mapa, `:body` nil/string/Bytes. Predicado puro.

**Calls** (1): [`method`](stdlib-cljn-http-request_clj)  

### `validate`

**defn** · `public` · [lines 35–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/request.clj#L35-L46)

```clojure
(defn validate [x])
```

Devolve `x` se for uma requisição válida; senão lança um mapa de erro
categorizado (ADR-0013 §7): {:cljn.error/domain :http :kind :invalid-request
:operation :validate-request :value x}. A saída do parser nativo não é confiada
só por vir do C (ADR-0013 §10). Não muta.
