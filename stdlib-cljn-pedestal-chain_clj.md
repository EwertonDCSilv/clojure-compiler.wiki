# `src/stdlib/cljn/pedestal/chain.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn/pedestal](stdlib-cljn-pedestal) · **Source:** [chain.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj) · **Language:** Clojure · **Lines:** 65 · **Functions:** 3 (3 documented)

## Overview

cljn.pedestal.chain — execução síncrona de cadeia de interceptors (ADR-0013).

Módulo built-in de propriedade do compilador. Um interceptor é um mapa
{:name k :enter fn :leave fn :error fn}; cada estágio é opcional. Um contexto
(mapa com :request/:response) é encadeado pela fase :enter em ordem e pela fase
:leave em ordem inversa. Um :response presente após um :enter termina a fase de
entrada (ADR-0013 §3/§10). Uma exceção em :enter/:leave vira o erro do contexto,
e os handlers :error dos interceptors já entrados rodam em ordem inversa; um
handler pode recuperar produzindo um contexto (tipicamente com :response). Não
há preguiça, threads ou async neste subconjunto P1.

## At a glance

- **Defines:** 1 defn, 2 defn-
- **Entry points** (public or exported): `execute`
- **Used by:** [connector.clj](stdlib-cljn-pedestal-connector_clj) (1), [service.clj](stdlib-cljn-pedestal-service_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L13) | defn- | `enter-all` | Fase :enter: encadeia `ctx` pelos :enter de `interceptors` a partir do índice `i`, empilhando cada interceptor entrado em `stack` (ordem inversa). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L32) | defn- | `leave-all` | Fase :leave/:error: consome a `stack` (já em ordem inversa). |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L55) | defn | `execute` | Executa a `interceptors` (vetor) sobre o `context` (mapa). |

## Items

### `enter-all`

**defn-** · `private` · [lines 13–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L13-L30)

```clojure
(defn- enter-all [ctx interceptors i n stack])
```

Fase :enter: encadeia `ctx` pelos :enter de `interceptors` a partir do índice
`i`, empilhando cada interceptor entrado em `stack` (ordem inversa). Para quando
um :response está presente, quando um :enter lança (captura o erro no contexto) ou
ao fim. Devolve {:ctx ... :stack ...}.

**Used by** (1): `execute` in [chain.clj](stdlib-cljn-pedestal-chain_clj) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L60))  

### `leave-all`

**defn-** · `private` · [lines 32–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L32-L53)

```clojure
(defn- leave-all [ctx stack])
```

Fase :leave/:error: consome a `stack` (já em ordem inversa). Sem erro no
contexto, roda o :leave de cada interceptor; com erro, roda o :error (que recebe
[contexto erro] e pode recuperar devolvendo um contexto sem erro). Exceções em
:leave/:error viram o erro do contexto.

**Used by** (1): `execute` in [chain.clj](stdlib-cljn-pedestal-chain_clj) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L61))  

### `execute`

**defn** · `public` · [lines 55–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/chain.clj#L55-L64)

```clojure
(defn execute [context interceptors])
```

Executa a `interceptors` (vetor) sobre o `context` (mapa). Devolve o contexto
final. Se um erro permanecer não-recuperado ao fim, ele é relançado.

**Used by** (2): `test-request` in [connector.clj](stdlib-cljn-pedestal-connector_clj) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/connector.clj#L48)), `dispatch` in [service.clj](stdlib-cljn-pedestal-service_clj) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/pedestal/service.clj#L19))  
**Calls** (2): [`enter-all`](stdlib-cljn-pedestal-chain_clj), [`leave-all`](stdlib-cljn-pedestal-chain_clj)
