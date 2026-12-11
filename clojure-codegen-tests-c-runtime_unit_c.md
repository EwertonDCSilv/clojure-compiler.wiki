# `src/compiler/clojure-codegen/tests/c/runtime_unit.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_unit.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c) · **Language:** C · **Lines:** 1555 · **Functions:** 75 (58 documented)

## Overview

*This file has no file-level documentation comment.*

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L13) | macro | `CHECK` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L22) | c function | `test_tagged_values_and_truthiness` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L41) | c function | `test_shadow_stack_frames` | *undocumented* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L63) | c function | `test_allocator_reuses_swept_small_objects` | *undocumented* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L86) | c function | `http_test_response` | Build a rooted {:status s :headers h :body b} response in frame slot `slot`. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L98) | c function | `http_test_render` | Render `resp` and compare it with `expected`; the size is exact (#476). |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L112) | c function | `test_http_response_render_has_exact_size` | *undocumented* |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L139) | c function | `test_http_serialize_allocates_only_its_result` | Serializing allocates only the result string, no lookup keywords (#476). |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L152) | c function | `test_string_buffer_appends_blocks` | SB appends whole blocks and reserves capacity once (#475). |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L175) | c function | `test_gc_budget_is_spent_by_objects_or_bytes` | Either budget alone triggers a collection; neither does below its limit (#474). |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L184) | c function | `test_large_garbage_triggers_collection_by_bytes` | Few large unrooted strings exhaust the byte budget long before the object budget, so the collector must run and reclaim some of them (#474). |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L198) | c function | `test_gc_marks_cycles_and_reclaims_them` | *undocumented* |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L218) | c function | `test_vector_trie_boundaries_and_persistence` | *undocumented* |
| [266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L266) | c function | `test_vec_of_fills_one_tail` | A short literal is one wrapper, root and tail (#654); it behaves as the vector built by conj, at the 0, 1, 3 and 32 boundaries and when extended. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L300) | c function | `test_hamt_promotion_update_and_demotion` | *undocumented* |
| [340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L340) | c function | `llrb_black_height` | *undocumented* |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L357) | c function | `test_sorted_map_llrb_invariants` | *undocumented* |
| [393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L393) | c function | `throwing_body` | *undocumented* |
| [400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L400) | c function | `catching_handler` | *undocumented* |
| [406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L406) | c function | `finally_handler` | *undocumented* |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L414) | c function | `test_exception_unwind_restores_runtime_state` | *undocumented* |
| [439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L439) | c function | `test_string_utf16_units` | UTF-16 unit indexing over WTF-8 strings (#216, #322): "aλé" is 1 + 2 + 2 bytes and "a😀b" is 1 + 4 + 1 bytes, the emoji counting two units (D83D DE00). |
| [487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L487) | c function | `test_to_str_reuses_an_existing_string` | `str` of a string is that string, as `String.toString` on the JVM (#653); other values still format into a new string. |
| [505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L505) | c function | `test_str_concat_joins_surrogates_at_the_seam` | Concatenating canonical strings joins a high surrogate ending the left operand with a low surrogate starting the right one, and leaves every other byte, embedd… |
| [526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L526) | c function | `drain_accept_queue` | Count connections accepted from `fd` (non-blocking) until `want` or ~300 ms. |
| [539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L539) | c function | `test_listener_queues_more_than_sixteen_handshakes` | 344: handshakes that arrive while the single-threaded server is busy must wait in the accept queue. |
| [566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L566) | c function | `http_test_client` | Connect a blocking client to `server` and send one complete GET request. |
| [580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L580) | c function | `http_test_send` | Send `text` on the connected client `fd`; returns 0 when every byte left. |
| [588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L588) | c function | `http_test_recv_response` | Receive one response on `fd` into `out` (NUL-terminated) until its header block and `content-length` body have arrived or the peer closed. |
| [602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L602) | c function | `http_test_answer` | Answer the current request of `server` with 200 "ok" from frame slot `slot`. |
| [610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L610) | c function | `test_http_keep_alive_rules` | ADR-0025 §3: the persistence rules read the request line and Connection. |
| [627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L627) | c function | `test_server_keeps_connections_open` | ADR-0025: one connection serves several requests, keeping its own buffer; a keep-alive response omits `connection: close` and `Connection: close` ends it. |
| [662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L662) | c function | `test_server_open_collects_startup_garbage` | 577: opening the server collects the garbage left by program startup, so it does not share the first collection cycle with the first requests; rooted values su… |
| [687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L687) | c function | `test_const_cache_keeps_sparse_registered_constants` | 480: compile-time slot ids are sparse, so most slots below the highest registered one stay empty. |
| [706](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L706) | c function | `http_test_truncated_client` | Connect a client to `server` that sends only a request line and then closes its write side, so the server reads a truncated request. |
| [722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L722) | c function | `http_test_accept_error` | Run http-server-accept under a test handler; returns the thrown value, or NIL when accept returned normally. |
| [739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L739) | c function | `test_server_drops_truncated_and_skips_idle_clients` | ADR-0025 §4: a client that closes mid-request is dropped without an error, and an idle client does not delay a ready one. |
| [769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L769) | c function | `http_test_bound_address` | Bound IPv4 address of `server`, in host byte order. |
| [779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L779) | c function | `http_test_open_host_error` | Run http-server-open with `host` under a test handler; returns the thrown value, or NIL after closing the server when the open succeeded. |
| [796](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L796) | c function | `http_test_error_kind` | Kind keyword text of the categorized error `err`, or "" when it has none. |
| [804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L804) | c function | `test_server_open_host_binds_the_requested_address` | 645: http-server-open with a host binds that IPv4 address; an invalid or non-string host throws :invalid-host before any socket is created. |
| [833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L833) | c function | `http_test_serialize_error` | Run serialize-http-response on `resp` under a test handler; returns the thrown value, or NIL when serializing succeeded. |
| [850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L850) | c function | `http_test_header_throws` | True when serializing {:status 200 :headers {name value}} throws `kind`. |
| [862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L862) | c function | `http_test_cookie_vector` | Vector of `n` strings "c<i>", built inside the caller's no-GC region. |
| [874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L874) | c function | `test_http_response_multi_value_headers` | 646: a vector header value emits one `name: value` line per element, in vector order and at the name's lexical position; the size stays exact. |
| [907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L907) | c function | `test_http_response_rejects_invalid_multi_value_headers` | 646: an empty vector, a non-string element or an element with CR, LF or NUL throws :invalid-header; a reserved name stays reserved with a vector value. |
| [931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L931) | c function | `process_test_clear_stop` | Clear a stop request left by a test so later server tests can accept: reset the flag and drain the non-blocking self-pipe. |
| [940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L940) | c function | `test_process_stop_handler_records_signals` | 647: after process-stop-handler!, SIGTERM and SIGINT set the stop request instead of terminating the process; installing twice is harmless. |
| [957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L957) | c function | `test_collected_keywords_release_their_text` | Collected keywords release their text buffer, like strings and symbols (#223). |
| [974](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L974) | c function | `test_keywords_are_interned_weakly` | Keywords are interned (#478): one object per text, found again without allocating, and dropped from the weak table once collected. |
| [994](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L994) | c function | `test_keyword_table_reuses_collected_slots` | The intern table grows with live keywords and reuses the slots of collected ones, so names that churn through it do not grow it without bound (#478). |
| [1024](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1024) | c function | `test_short_text_is_stored_inline` | Short text lives inside the object (#479): up to STR_INLINE_MAX bytes need no separate buffer, longer text keeps one, and the sweep reclaims both. |
| [1054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1054) | c function | `test_sweep_finalizes_only_owning_types` | The sweep runs a finalizer only for types that own an external resource (#479). |
| [1065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1065) | c function | `test_string_builder_appends_and_grows` | java.lang.StringBuilder (#324): UTF-16 length, the JVM capacity rule, a surrogate pair joined across appends, str/toString copies, and buffers freed by the swe… |
| [1112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1112) | c function | `rethrowing_handler` | *undocumented* |
| [1118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1118) | c function | `returning_handler` | *undocumented* |
| [1125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1125) | c function | `test_throwing_catch_runs_finally` | A throwing catch still runs finally before the new exception leaves (#325). |
| [1155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1155) | c function | `host_object_from` | A host object built from symbol class `name` and the strings `fields`. |
| [1168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1168) | c function | `printed_as` | The text of `v` in print mode `mode` (enum print_mode), compared with `expected`. |
| [1182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1182) | c function | `test_host_objects_keep_slots_and_print` | Host objects (#325): slots survive collection; class, type key and the Throwable and StackTraceElement print forms. |
| [1215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1215) | c function | `test_print_modes_quote_strings_and_name_chars` | Readable printing (#350): strings quoted with JVM escapes and characters by name under PRINT_READABLE; raw under PRINT_RAW; under PRINT_STR raw at the top leve… |
| [1237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1237) | c function | `test_infinite_repeat_is_its_own_rest` | Infinite repeat (#415): first is the value, rest is the sequence itself and it is a seq; other host objects are not repeats. |
| [1256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1256) | c function | `test_class_hierarchy_isa_and_codes` | Class hierarchy (#417): isa? |
| [1297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1297) | c function | `test_embedded_resource_slurps_its_content` | Embedded resources (#409): only a java.net.URL host object is a resource, and `slurp` returns its content slot, the same string, without I/O. |
| [1314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1314) | c function | `test_atomic_long_slot_writes` | AtomicLong (#326): a slot write replaces the value, which survives collection and prints as str or #object. |
| [1335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1335) | c function | `test_identity_of_values` | identical? |
| [1360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1360) | c function | `test_thread_prints_as_object` | Thread (#358): str gives its toString text, print the #object form. |
| [1373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1373) | c function | `test_persistent_queue_conj_and_seq` | PersistentQueue (#363): conj appends without changing the original queue; the sequence primitives read the item vector, which survives collection. |
| [1397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1397) | c function | `test_var_prints_its_qualified_name` | Var (#366): str and print both give #'ns/name from the name symbol slot. |
| [1409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1409) | c function | `test_special_doubles_print_like_the_jvm` | NaN and the infinities print as the JVM printer does (#471). |
| [1427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1427) | c function | `test_reader_separators_decode_utf8` | The runtime EDN reader shares the compiler reader's trivia domain (#621). |
| [1463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1463) | c function | `read_string_error` | Reads `text` with the runtime EDN reader under a test handler; returns the thrown value, or NIL with the form in `*form` when the read succeeded. |
| [1480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1480) | c function | `test_reader_integer_range_is_checked` | 89: integers outside the fixnum range are catchable invalid input, never a wrapped value; the fixnum limits themselves still read exactly. |
| [1495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1495) | c function | `test_empty_names_compare_equal` | 89: an empty keyword or string compares without passing NULL to memcmp. |
| [1503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1503) | c function | `main` | *undocumented* |

## Items

### `CHECK`

**macro** · [lines 13–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L13-L20)

```c
#define CHECK(condition)                                                        \
    do {                                                                        \
        if (!(condition)) {                                                     \
            fprintf(stderr, "CHECK falhou em %s:%d: %s\n", __FILE__, __LINE__, \
                    #condition);                                                \
            return 1;                                                           \
        }                                                                       \
    } while (0)
```

*undocumented.*

### `test_tagged_values_and_truthiness`

**c function** · `static` · [lines 22–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L22-L39)

```c
static int test_tagged_values_and_truthiness(void)
```

*undocumented.*

### `test_shadow_stack_frames`

**c function** · `static` · [lines 41–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L41-L61)

```c
static int test_shadow_stack_frames(void)
```

*undocumented.*

### `test_allocator_reuses_swept_small_objects`

**c function** · `static` · [lines 63–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L63-L83)

```c
static int test_allocator_reuses_swept_small_objects(void)
```

*undocumented.*

### `http_test_response`

**c function** · `static` · [lines 86–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L86-L95)

```c
static Value http_test_response(Value frame, int64_t slot, int64_t status, Value headers, Value body)
```

Build a rooted {:status s :headers h :body b} response in frame slot `slot`.

### `http_test_render`

**c function** · `static` · [lines 98–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L98-L110)

```c
static int http_test_render(Value resp, const char *expected, size_t expected_len)
```

Render `resp` and compare it with `expected`; the size is exact (#476).

### `test_http_response_render_has_exact_size`

**c function** · `static` · [lines 112–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L112-L136)

```c
static int test_http_response_render_has_exact_size(void)
```

*undocumented.*

### `test_http_serialize_allocates_only_its_result`

**c function** · `static` · [lines 139–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L139-L149)

```c
static int test_http_serialize_allocates_only_its_result(void)
```

Serializing allocates only the result string, no lookup keywords (#476).

### `test_string_buffer_appends_blocks`

**c function** · `static` · [lines 152–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L152-L172)

```c
static int test_string_buffer_appends_blocks(void)
```

SB appends whole blocks and reserves capacity once (#475).

### `test_gc_budget_is_spent_by_objects_or_bytes`

**c function** · `static` · [lines 175–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L175-L180)

```c
static int test_gc_budget_is_spent_by_objects_or_bytes(void)
```

Either budget alone triggers a collection; neither does below its limit (#474).

### `test_large_garbage_triggers_collection_by_bytes`

**c function** · `static` · [lines 184–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L184-L196)

```c
static int test_large_garbage_triggers_collection_by_bytes(void)
```

Few large unrooted strings exhaust the byte budget long before the object
budget, so the collector must run and reclaim some of them (#474).

### `test_gc_marks_cycles_and_reclaims_them`

**c function** · `static` · [lines 198–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L198-L216)

```c
static int test_gc_marks_cycles_and_reclaims_them(void)
```

*undocumented.*

### `test_vector_trie_boundaries_and_persistence`

**c function** · `static` · [lines 218–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L218-L262)

```c
static int test_vector_trie_boundaries_and_persistence(void)
```

*undocumented.*

### `test_vec_of_fills_one_tail`

**c function** · `static` · [lines 266–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L266-L298)

```c
static int test_vec_of_fills_one_tail(void)
```

A short literal is one wrapper, root and tail (#654); it behaves as the
vector built by conj, at the 0, 1, 3 and 32 boundaries and when extended.

### `test_hamt_promotion_update_and_demotion`

**c function** · `static` · [lines 300–338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L300-L338)

```c
static int test_hamt_promotion_update_and_demotion(void)
```

*undocumented.*

### `llrb_black_height`

**c function** · `static` · [lines 340–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L340-L355)

```c
static int llrb_black_height(Value node, Value *previous, int *seen)
```

*undocumented.*

### `test_sorted_map_llrb_invariants`

**c function** · `static` · [lines 357–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L357-L389)

```c
static int test_sorted_map_llrb_invariants(void)
```

*undocumented.*

### `throwing_body`

**c function** · `static` · [lines 393–398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L393-L398)

```c
static Value throwing_body(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `catching_handler`

**c function** · `static` · [lines 400–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L400-L404)

```c
static Value catching_handler(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `finally_handler`

**c function** · `static` · [lines 406–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L406-L412)

```c
static Value finally_handler(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `test_exception_unwind_restores_runtime_state`

**c function** · `static` · [lines 414–435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L414-L435)

```c
static int test_exception_unwind_restores_runtime_state(void)
```

*undocumented.*

### `test_string_utf16_units`

**c function** · `static` · [lines 439–483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L439-L483)

```c
static int test_string_utf16_units(void)
```

UTF-16 unit indexing over WTF-8 strings (#216, #322): "aλé" is 1 + 2 + 2 bytes and
"a😀b" is 1 + 4 + 1 bytes, the emoji counting two units (D83D DE00).

### `test_to_str_reuses_an_existing_string`

**c function** · `static` · [lines 487–500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L487-L500)

```c
static int test_to_str_reuses_an_existing_string(void)
```

`str` of a string is that string, as `String.toString` on the JVM (#653);
other values still format into a new string.

### `test_str_concat_joins_surrogates_at_the_seam`

**c function** · `static` · [lines 505–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L505-L523)

```c
static int test_str_concat_joins_surrogates_at_the_seam(void)
```

Concatenating canonical strings joins a high surrogate ending the left operand
with a low surrogate starting the right one, and leaves every other byte,
embedded NUL included, unchanged (#322, #653).

### `drain_accept_queue`

**c function** · `static` · [lines 526–534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L526-L534)

```c
static int drain_accept_queue(int fd, int want)
```

Count connections accepted from `fd` (non-blocking) until `want` or ~300 ms.

### `test_listener_queues_more_than_sixteen_handshakes`

**c function** · `static` · [lines 539–563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L539-L563)

```c
static int test_listener_queues_more_than_sixteen_handshakes(void)
```

#344: handshakes that arrive while the single-threaded server is busy must wait
in the accept queue. With `listen(fd, 16)` Linux dropped the final ACK of the
18th and later clients, which then stalled for a TCP retransmission.

### `http_test_client`

**c function** · `static` · [lines 566–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L566-L577)

```c
static int http_test_client(Value server)
```

Connect a blocking client to `server` and send one complete GET request.

### `http_test_send`

**c function** · `static` · [lines 580–583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L580-L583)

```c
static int http_test_send(int fd, const char *text)
```

Send `text` on the connected client `fd`; returns 0 when every byte left.

### `http_test_recv_response`

**c function** · `static` · [lines 588–599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L588-L599)

```c
static long http_test_recv_response(int fd, char *out, size_t cap)
```

Receive one response on `fd` into `out` (NUL-terminated) until its header
block and `content-length` body have arrived or the peer closed. Returns the
byte count.

### `http_test_answer`

**c function** · `static` · [lines 602–607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L602-L607)

```c
static void http_test_answer(Value server, Value frame, int64_t slot)
```

Answer the current request of `server` with 200 "ok" from frame slot `slot`.

### `test_http_keep_alive_rules`

**c function** · `static` · [lines 610–623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L610-L623)

```c
static int test_http_keep_alive_rules(void)
```

ADR-0025 §3: the persistence rules read the request line and Connection.

### `test_server_keeps_connections_open`

**c function** · `static` · [lines 627–657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L627-L657)

```c
static int test_server_keeps_connections_open(void)
```

ADR-0025: one connection serves several requests, keeping its own buffer; a
keep-alive response omits `connection: close` and `Connection: close` ends it.

### `test_server_open_collects_startup_garbage`

**c function** · `static` · [lines 662–682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L662-L682)

```c
static int test_server_open_collects_startup_garbage(void)
```

#577: opening the server collects the garbage left by program startup, so it
does not share the first collection cycle with the first requests; rooted
values survive. GC stress is paused so the budget counters are observable.

### `test_const_cache_keeps_sparse_registered_constants`

**c function** · `static` · [lines 687–702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L687-L702)

```c
static int test_const_cache_keeps_sparse_registered_constants(void)
```

#480: compile-time slot ids are sparse, so most slots below the highest
registered one stay empty. A collection skips the empty slots and keeps every
registered value, including one registered again.

### `http_test_truncated_client`

**c function** · `static` · [lines 706–718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L706-L718)

```c
static int http_test_truncated_client(Value server)
```

Connect a client to `server` that sends only a request line and then closes its
write side, so the server reads a truncated request.

### `http_test_accept_error`

**c function** · `static` · [lines 722–735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L722-L735)

```c
static Value http_test_accept_error(Value server)
```

Run http-server-accept under a test handler; returns the thrown value, or NIL
when accept returned normally.

### `test_server_drops_truncated_and_skips_idle_clients`

**c function** · `static` · [lines 739–766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L739-L766)

```c
static int test_server_drops_truncated_and_skips_idle_clients(void)
```

ADR-0025 §4: a client that closes mid-request is dropped without an error, and
an idle client does not delay a ready one.

### `http_test_bound_address`

**c function** · `static` · [lines 769–775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L769-L775)

```c
static uint32_t http_test_bound_address(Value server)
```

Bound IPv4 address of `server`, in host byte order.

### `http_test_open_host_error`

**c function** · `static` · [lines 779–793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L779-L793)

```c
static Value http_test_open_host_error(Value host)
```

Run http-server-open with `host` under a test handler; returns the thrown value,
or NIL after closing the server when the open succeeded.

### `http_test_error_kind`

**c function** · `static` · [lines 796–800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L796-L800)

```c
static const char *http_test_error_kind(Value err)
```

Kind keyword text of the categorized error `err`, or "" when it has none.

### `test_server_open_host_binds_the_requested_address`

**c function** · `static` · [lines 804–829](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L804-L829)

```c
static int test_server_open_host_binds_the_requested_address(void)
```

#645: http-server-open with a host binds that IPv4 address; an invalid or
non-string host throws :invalid-host before any socket is created.

### `http_test_serialize_error`

**c function** · `static` · [lines 833–846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L833-L846)

```c
static Value http_test_serialize_error(Value resp)
```

Run serialize-http-response on `resp` under a test handler; returns the thrown
value, or NIL when serializing succeeded.

### `http_test_header_throws`

**c function** · `static` · [lines 850–859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L850-L859)

```c
static int http_test_header_throws(Value frame, const char *name, Value value, const char *kind)
```

True when serializing {:status 200 :headers {name value}} throws `kind`.
Runs inside the caller's no-GC region.

### `http_test_cookie_vector`

**c function** · `static` · [lines 862–870](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L862-L870)

```c
static Value http_test_cookie_vector(int n)
```

Vector of `n` strings "c<i>", built inside the caller's no-GC region.

### `test_http_response_multi_value_headers`

**c function** · `static` · [lines 874–903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L874-L903)

```c
static int test_http_response_multi_value_headers(void)
```

#646: a vector header value emits one `name: value` line per element, in
vector order and at the name's lexical position; the size stays exact.

### `test_http_response_rejects_invalid_multi_value_headers`

**c function** · `static` · [lines 907–927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L907-L927)

```c
static int test_http_response_rejects_invalid_multi_value_headers(void)
```

#646: an empty vector, a non-string element or an element with CR, LF or NUL
throws :invalid-header; a reserved name stays reserved with a vector value.

### `process_test_clear_stop`

**c function** · `static` · [lines 931–936](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L931-L936)

```c
static void process_test_clear_stop(void)
```

Clear a stop request left by a test so later server tests can accept: reset
the flag and drain the non-blocking self-pipe.

### `test_process_stop_handler_records_signals`

**c function** · `static` · [lines 940–953](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L940-L953)

```c
static int test_process_stop_handler_records_signals(void)
```

#647: after process-stop-handler!, SIGTERM and SIGINT set the stop request
instead of terminating the process; installing twice is harmless.

### `test_collected_keywords_release_their_text`

**c function** · `static` · [lines 957–970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L957-L970)

```c
static int test_collected_keywords_release_their_text(void)
```

Collected keywords release their text buffer, like strings and symbols (#223).
Measured through glibc's allocator statistics; other libcs skip the check.

### `test_keywords_are_interned_weakly`

**c function** · `static` · [lines 974–990](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L974-L990)

```c
static int test_keywords_are_interned_weakly(void)
```

Keywords are interned (#478): one object per text, found again without
allocating, and dropped from the weak table once collected.

### `test_keyword_table_reuses_collected_slots`

**c function** · `static` · [lines 994–1020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L994-L1020)

```c
static int test_keyword_table_reuses_collected_slots(void)
```

The intern table grows with live keywords and reuses the slots of collected
ones, so names that churn through it do not grow it without bound (#478).

### `test_short_text_is_stored_inline`

**c function** · `static` · [lines 1024–1051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1024-L1051)

```c
static int test_short_text_is_stored_inline(void)
```

Short text lives inside the object (#479): up to STR_INLINE_MAX bytes need no
separate buffer, longer text keeps one, and the sweep reclaims both.

### `test_sweep_finalizes_only_owning_types`

**c function** · `static` · [lines 1054–1061](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1054-L1061)

```c
static int test_sweep_finalizes_only_owning_types(void)
```

The sweep runs a finalizer only for types that own an external resource (#479).

### `test_string_builder_appends_and_grows`

**c function** · `static` · [lines 1065–1110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1065-L1110)

```c
static int test_string_builder_appends_and_grows(void)
```

java.lang.StringBuilder (#324): UTF-16 length, the JVM capacity rule, a surrogate
pair joined across appends, str/toString copies, and buffers freed by the sweep.

### `rethrowing_handler`

**c function** · `static` · [lines 1112–1116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1112-L1116)

```c
static Value rethrowing_handler(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `returning_handler`

**c function** · `static` · [lines 1118–1122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1118-L1122)

```c
static Value returning_handler(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `test_throwing_catch_runs_finally`

**c function** · `static` · [lines 1125–1152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1125-L1152)

```c
static int test_throwing_catch_runs_finally(void)
```

A throwing catch still runs finally before the new exception leaves (#325).

### `host_object_from`

**c function** · `static` · [lines 1155–1164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1155-L1164)

```c
static Value host_object_from(Value base, const char *name, const char **fields, int n)
```

A host object built from symbol class `name` and the strings `fields`.

### `printed_as`

**c function** · `static` · [lines 1168–1178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1168-L1178)

```c
static int printed_as(Value v, int mode, const char *expected)
```

The text of `v` in print mode `mode` (enum print_mode), compared with
`expected`.

### `test_host_objects_keep_slots_and_print`

**c function** · `static` · [lines 1182–1210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1182-L1210)

```c
static int test_host_objects_keep_slots_and_print(void)
```

Host objects (#325): slots survive collection; class, type key and the
Throwable and StackTraceElement print forms.

### `test_print_modes_quote_strings_and_name_chars`

**c function** · `static` · [lines 1215–1233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1215-L1233)

```c
static int test_print_modes_quote_strings_and_name_chars(void)
```

Readable printing (#350): strings quoted with JVM escapes and characters by
name under PRINT_READABLE; raw under PRINT_RAW; under PRINT_STR raw at the top
level and readable for collection elements, nil included.

### `test_infinite_repeat_is_its_own_rest`

**c function** · `static` · [lines 1237–1251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1237-L1251)

```c
static int test_infinite_repeat_is_its_own_rest(void)
```

Infinite repeat (#415): first is the value, rest is the sequence itself and it
is a seq; other host objects are not repeats.

### `test_class_hierarchy_isa_and_codes`

**c function** · `static` · [lines 1256–1293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1256-L1293)

```c
static int test_class_hierarchy_isa_and_codes(void)
```

Class hierarchy (#417): isa? over class names follows the generated parent
table transitively, every name descends from java.lang.Object, and the class
code separates array, hash and sorted maps and names the byte streams.

### `test_embedded_resource_slurps_its_content`

**c function** · `static` · [lines 1297–1310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1297-L1310)

```c
static int test_embedded_resource_slurps_its_content(void)
```

Embedded resources (#409): only a java.net.URL host object is a resource, and
`slurp` returns its content slot, the same string, without I/O.

### `test_atomic_long_slot_writes`

**c function** · `static` · [lines 1314–1331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1314-L1331)

```c
static int test_atomic_long_slot_writes(void)
```

AtomicLong (#326): a slot write replaces the value, which survives collection
and prints as str or #object.

### `test_identity_of_values`

**c function** · `static` · [lines 1335–1357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1335-L1357)

```c
static int test_identity_of_values(void)
```

identical? (#349): immediates and equal keywords are identical, the keywords
as one interned object (#478); distinct objects with equal contents are not.

### `test_thread_prints_as_object`

**c function** · `static` · [lines 1360–1369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1360-L1369)

```c
static int test_thread_prints_as_object(void)
```

Thread (#358): str gives its toString text, print the #object form.

### `test_persistent_queue_conj_and_seq`

**c function** · `static` · [lines 1373–1394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1373-L1394)

```c
static int test_persistent_queue_conj_and_seq(void)
```

PersistentQueue (#363): conj appends without changing the original queue; the
sequence primitives read the item vector, which survives collection.

### `test_var_prints_its_qualified_name`

**c function** · `static` · [lines 1397–1406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1397-L1406)

```c
static int test_var_prints_its_qualified_name(void)
```

Var (#366): str and print both give #'ns/name from the name symbol slot.

### `test_special_doubles_print_like_the_jvm`

**c function** · `static` · [lines 1409–1424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1409-L1424)

```c
static int test_special_doubles_print_like_the_jvm(void)
```

NaN and the infinities print as the JVM printer does (#471).

### `test_reader_separators_decode_utf8`

**c function** · `static` · [lines 1427–1459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1427-L1459)

```c
static int test_reader_separators_decode_utf8(void)
```

The runtime EDN reader shares the compiler reader's trivia domain (#621).

### `read_string_error`

**c function** · `static` · [lines 1463–1476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1463-L1476)

```c
static Value read_string_error(const char *text, Value *form)
```

Reads `text` with the runtime EDN reader under a test handler; returns the
thrown value, or NIL with the form in `*form` when the read succeeded.

### `test_reader_integer_range_is_checked`

**c function** · `static` · [lines 1480–1492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1480-L1492)

```c
static int test_reader_integer_range_is_checked(void)
```

#89: integers outside the fixnum range are catchable invalid input, never a
wrapped value; the fixnum limits themselves still read exactly.

### `test_empty_names_compare_equal`

**c function** · `static` · [lines 1495–1501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1495-L1501)

```c
static int test_empty_names_compare_equal(void)
```

#89: an empty keyword or string compares without passing NULL to memcmp.

### `main`

**c function** · `extern` · [lines 1503–1554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1503-L1554)

```c
int main(void)
```

*undocumented.*
