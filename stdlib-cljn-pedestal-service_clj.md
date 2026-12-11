# `src/stdlib/cljn/pedestal/service.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/pedestal](stdlib-cljn-pedestal) · **Source:** [service.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj) · **Language:** Clojure · **Lines:** 84 · **Functions:** 7 (7 documented)

## Overview

cljn.pedestal.service — ciclo de vida síncrono do servidor P1 (ADR-0013 §3).

Módulo built-in de propriedade do compilador. O loop de serviço em Clojure
conduz o provider de socket C: aceita uma requisição, despacha pela MESMA cadeia
de interceptors do conector (o mesmo caminho de test-request, aceitação #3) e
responde. `:join? false` NÃO cria execução em segundo plano — o chamador deve
invocar serve!/serve-one! (divergência single-thread deliberada, §3). Um serve!
bloqueante para com SIGINT/SIGTERM, um stop! no caminho de dispatch, ou erro do
provider. Sem threads, async ou preguiça neste subconjunto P1.

## At a glance

- **Defines:** 5 defn, 2 defn-
- **Entry points** (public or exported): `serve-one!`, `serve!`, `start!`, `server-port`, `stop!`
- **Depends on:** [request.clj](stdlib-cljn-http-request_clj) (2), [chain.clj](stdlib-cljn-pedestal-chain_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L15) | defn- | `dispatch` | Despacha `request` pela cadeia de interceptors do `running`, validando entrada e saída. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L23) | defn | `serve-one!` | Aceita e serve uma requisição. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L38) | defn | `serve!` | Serve requisições até um stop (sinal, stop!, ou erro). |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L46) | defn- | `open-listener` | Opens the listener for `opts`: `:port` (0 or absent = ephemeral) and `:host`, an IPv4 literal or "localhost" (§11.1). |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L60) | defn | `start!` | Abre o listener de `opts` (`:port`, 0 = efêmera; `:host`, padrão 127.0.0.1) e devolve o `connector` em execução com o handle do servidor. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L72) | defn | `server-port` | A porta ligada do servidor em execução (útil após `:port` 0). |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L77) | defn | `stop!` | Solicita um shutdown gracioso: acorda um serve! |

## Items

### `dispatch`

**defn-** · `private` · [lines 15–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L15-L21)

```clojure
(defn- dispatch [running request])
```

Despacha `request` pela cadeia de interceptors do `running`, validando entrada e
saída. Devolve a resposta.

**Calls** (2): [`request`](stdlib-cljn-http-request_clj), [`execute`](stdlib-cljn-pedestal-chain_clj)  

### `serve-one!`

**defn** · `public` · [lines 23–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L23-L36)

```clojure
(defn serve-one! [running])
```

Aceita e serve uma requisição. Devolve :stopped se um stop foi solicitado (sinal
ou stop!), senão :served. Requisição malformada ou erro de dispatch viram uma
resposta 400/500 na mesma conexão.

**Used by** (2): `serve!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L42)), `start!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L64))  
**Calls** (2): [`request`](stdlib-cljn-http-request_clj), [`stop!`](stdlib-cljn-pedestal-service_clj)  

### `serve!`

**defn** · `public` · [lines 38–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L38-L44)

```clojure
(defn serve! [running])
```

Serve requisições até um stop (sinal, stop!, ou erro). Fecha o servidor ao sair e
devolve `running`. Bloqueia a thread do chamador (single-thread, §3).

**Calls** (2): [`serve-one!`](stdlib-cljn-pedestal-service_clj), [`stop!`](stdlib-cljn-pedestal-service_clj)  

### `open-listener`

**defn-** · `private` · [lines 46–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L46-L58)

```clojure
(defn- open-listener [opts])
```

Opens the listener for `opts`: `:port` (0 or absent = ephemeral) and `:host`,
an IPv4 literal or "localhost" (§11.1). Without `:host` the listener binds
127.0.0.1; "0.0.0.0" binds every interface, as a container needs (#645). An
invalid host throws `{:kind :invalid-host}`; names are not resolved.

**Used by** (1): `start!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L66))  

### `start!`

**defn** · `public` · [lines 60–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L60-L70)

```clojure
(defn start! [connector opts])
```

Abre o listener de `opts` (`:port`, 0 = efêmera; `:host`, padrão 127.0.0.1) e
devolve o `connector` em execução com o handle do servidor. Com `:join? true`,
entra em serve! e só retorna no shutdown; com `:join? false` (padrão), devolve
imediatamente e o chamador deve invocar serve!/serve-one! (§3).

**Calls** (2): [`open-listener`](stdlib-cljn-pedestal-service_clj), [`serve-one!`](stdlib-cljn-pedestal-service_clj)  

### `server-port`

**defn** · `public` · [lines 72–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L72-L75)

```clojure
(defn server-port [running])
```

A porta ligada do servidor em execução (útil após `:port` 0).

### `stop!`

**defn** · `public` · [lines 77–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L77-L83)

```clojure
(defn stop! [running])
```

Solicita um shutdown gracioso: acorda um serve! bloqueado (via self-pipe) e faz
a próxima iteração sair. Seguro a partir de um caminho de dispatch. Devolve
`running`.

**Used by** (2): `serve-one!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L25)), `serve!` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/service.clj#L39))
