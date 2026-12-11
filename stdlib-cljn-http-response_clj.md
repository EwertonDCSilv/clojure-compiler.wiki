# `src/stdlib/cljn/http/response.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/http](stdlib-cljn-http) · **Source:** [response.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj) · **Language:** Clojure · **Lines:** 63 · **Functions:** 7 (7 documented)

## Overview

cljn.http.response — construtores de resposta HTTP para o conector nativo P1.

Módulo built-in de propriedade do compilador (ADR-0013). Uma resposta é um mapa
imutável {:status inteiro :headers mapa :body nil|string}. Este subconjunto P0/P1
não implementa o PedestalConnector upstream; ver ADR-0013 §1.

## At a glance

- **Defines:** 7 defn
- **Entry points** (public or exported): `respond`, `ok`, `not-found`, `with-header`, `valid?`, `content-length`, `validate`
- **Used by:** [native_http_server.clj](examples-native_http_server_clj) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L8) | defn | `respond` | Constrói uma resposta com um `status` inteiro e um `body` opcional (nil por padrão). |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L15) | defn | `ok` | Resposta 200 com `body`. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L20) | defn | `not-found` | Resposta 404 com corpo textual padrão. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L25) | defn | `with-header` | Devolve a resposta com o header `k`->`v` adicionado (persistente; não muta a entrada). |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L31) | defn | `valid?` | Verdadeiro se `x` é um mapa de resposta bem-formado: `:status` inteiro em 100..599, `:headers` mapa, `:body` nil/string/Bytes. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L42) | defn | `content-length` | Comprimento do corpo em bytes: 0 para nil; os bytes UTF-8 de uma string (cujo `count` conta caracteres, #216) ou o `count` de Bytes. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L52) | defn | `validate` | Devolve `x` se for uma resposta válida; senão lança um mapa de erro categorizado (ADR-0013 §7): {:cljn.error/domain :http :kind :invalid-response :operation :v… |

## Items

### `respond`

**defn** · `public` · [lines 8–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L8-L13)

```clojure
(defn respond [status])
(defn respond [status body])
```

Constrói uma resposta com um `status` inteiro e um `body` opcional (nil por
padrão). `:headers` começa vazio. Sem validação semântica ainda (Planned:
ADR-0013 §10); é uma construção pura, não-preguiçosa.

**Used by** (2): `ok` in [response.clj](stdlib-cljn-http-response_clj) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L18)), `not-found` in [response.clj](stdlib-cljn-http-response_clj) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L23))  

### `ok`

**defn** · `public` · [lines 15–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L15-L18)

```clojure
(defn ok [body])
```

Resposta 200 com `body`. Construção pura.

**Calls** (1): [`respond`](stdlib-cljn-http-response_clj)  

### `not-found`

**defn** · `public` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L20-L23)

```clojure
(defn not-found [])
```

Resposta 404 com corpo textual padrão. Construção pura.

**Used by** (1): `handler` in [native_http_server.clj](examples-native_http_server_clj) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native_http_server.clj#L30))  
**Calls** (1): [`respond`](stdlib-cljn-http-response_clj)  

### `with-header`

**defn** · `public` · [lines 25–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L25-L29)

```clojure
(defn with-header [response k v])
```

Devolve a resposta com o header `k`->`v` adicionado (persistente; não muta a
entrada). `k` deve ser uma keyword de nome de header em minúsculas.

**Used by** (1): `handler` in [native_http_server.clj](examples-native_http_server_clj) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native_http_server.clj#L21))  

### `valid?`

**defn** · `public` · [lines 31–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L31-L40)

```clojure
(defn valid? [x])
```

Verdadeiro se `x` é um mapa de resposta bem-formado: `:status` inteiro em
100..599, `:headers` mapa, `:body` nil/string/Bytes. Predicado puro.

### `content-length`

**defn** · `public` · [lines 42–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L42-L50)

```clojure
(defn content-length [response])
```

Comprimento do corpo em bytes: 0 para nil; os bytes UTF-8 de uma string (cujo
`count` conta caracteres, #216) ou o `count` de Bytes. Pura.

### `validate`

**defn** · `public` · [lines 52–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/http/response.clj#L52-L62)

```clojure
(defn validate [x])
```

Devolve `x` se for uma resposta válida; senão lança um mapa de erro
categorizado (ADR-0013 §7): {:cljn.error/domain :http :kind :invalid-response
:operation :validate-response :value x}. Construção pura; não muta.
