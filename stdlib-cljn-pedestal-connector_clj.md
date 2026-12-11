# `src/stdlib/cljn/pedestal/connector.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/pedestal](stdlib-cljn-pedestal) · **Source:** [connector.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj) · **Language:** Clojure · **Lines:** 51 · **Functions:** 5 (5 documented)

## Overview

cljn.pedestal.connector — conector síncrono P0/P1 (ADR-0013).

Módulo built-in de propriedade do compilador. Preserva um subconjunto
documentado de conceitos do Pedestal, mas NÃO compila o Pedestal upstream nem
implementa o protocolo PedestalConnector (ADR-0013 §1). Um conector guarda uma
cadeia de interceptors; test-request e o caminho de rede a executam pelo MESMO
caminho (ADR-0013 §2, aceitação #3), validando a requisição na entrada e a
resposta na saída (§10). Sem sockets, threads ou async neste subconjunto P1.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L15) | defn- | `handler-interceptor` | Envolve um handler (fn requisição->resposta) como interceptor terminal cujo :enter fixa a resposta no contexto. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L22) | defn | `create-connector` | Conector a partir de um `handler` único (fn requisição->resposta). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L32) | defn | `with-interceptors` | Conector a partir de uma cadeia explícita de `interceptors` (vetor). |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L37) | defn | `create-router-connector` | Conector cuja cadeia é o interceptor de roteamento para `routes` (ADR-0013 §10). |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L43) | defn | `test-request` | Despacha a `request` pela cadeia de interceptors do conector — o mesmo caminho que a rede usaria. |

## Items

### `handler-interceptor`

**defn-** · `private` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L15-L20)

```clojure
(defn- handler-interceptor [handler])
```

Envolve um handler (fn requisição->resposta) como interceptor terminal cujo
:enter fixa a resposta no contexto.

### `create-connector`

**defn** · `public` · [lines 22–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L22-L30)

```clojure
(defn create-connector [handler])
```

Conector a partir de um `handler` único (fn requisição->resposta). Lança um mapa
de erro categorizado se `handler` for nil (ADR-0013 §7). Não abre rede.

### `with-interceptors`

**defn** · `public` · [lines 32–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L32-L35)

```clojure
(defn with-interceptors [interceptors])
```

Conector a partir de uma cadeia explícita de `interceptors` (vetor).

### `create-router-connector`

**defn** · `public` · [lines 37–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L37-L41)

```clojure
(defn create-router-connector [routes])
```

Conector cuja cadeia é o interceptor de roteamento para `routes` (ADR-0013 §10).
Rotas ambíguas são rejeitadas na criação (via route/router).

### `test-request`

**defn** · `public` · [lines 43–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/pedestal/connector.clj#L43-L50)

```clojure
(defn test-request [connector request])
```

Despacha a `request` pela cadeia de interceptors do conector — o mesmo caminho
que a rede usaria. Valida a requisição na entrada e a resposta na saída, lançando
mapas de erro categorizados em caso de forma inválida. Não abre sockets.
