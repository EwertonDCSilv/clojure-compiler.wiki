# `tests/scripts/container_publish.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [container_publish.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py) · **Language:** Python · **Lines:** 205 · **Functions:** 2 (2 documented)

## Overview

Publication policy and tag preservation with a fake registry and Docker CLI.

## At a glance

- **Defines:** 2 py function, 14 test
- **Entry points** (public or exported): `run_publish`, `tag_revision`
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L44) | test | `ContainerPublication` | Untrusted runs cannot authenticate; SHA collisions cannot change releases. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L47) | test | `setUp` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L71) | py function | `run_publish` | Run the real publisher against the fake CLI and return its effects. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L80) | test | `test_untrusted_events_never_touch_docker` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L90) | test | `test_trusted_events_verify_before_promoting_edge` | *test; its name states the checked behavior* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L102) | test | `test_identical_sha_is_idempotent` | *test; its name states the checked behavior* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L107) | test | `test_collision_and_registry_failure_do_not_push` | *test; its name states the checked behavior* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L115) | test | `test_wrong_revision_never_authenticates` | *test; its name states the checked behavior* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L120) | test | `test_wrong_pulled_image_cannot_promote_edge` | *test; its name states the checked behavior* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L125) | test | `test_failed_registry_smoke_cannot_promote_edge` | *test; its name states the checked behavior* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L130) | py function | `tag_revision` | Create an isolated commit graph with an origin/master reference. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L146) | test | `test_pushed_git_tag_publishes_matching_image_without_moving_edge` | *test; its name states the checked behavior* |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L157) | test | `test_git_hook_environment_cannot_redirect_fixture_or_publisher` | Hook-local Git variables cannot redirect commits or ancestry checks. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L179) | test | `test_unmerged_tag_cannot_authenticate` | *test; its name states the checked behavior* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L187) | test | `test_reserved_and_incompatible_git_tags_cannot_authenticate` | *test; its name states the checked behavior* |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L194) | test | `test_git_tag_collision_never_replaces_an_image` | *test; its name states the checked behavior* |

## Items

### `ContainerPublication`

**test** · `public` · [lines 44–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L44-L200)

```python
class ContainerPublication(unittest.TestCase):
```

Untrusted runs cannot authenticate; SHA collisions cannot change releases.

### `setUp`

**test** · `public` · [lines 47–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L47-L69)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `run_publish`

**py function** · `public` · [lines 71–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L71-L78)

```python
def run_publish(self, **env):
```

Run the real publisher against the fake CLI and return its effects.

### `test_untrusted_events_never_touch_docker`

**test** · `public` · [lines 80–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L80-L88)

```python
def test_untrusted_events_never_touch_docker(self):
```

*test; its name states the checked behavior.*

### `test_trusted_events_verify_before_promoting_edge`

**test** · `public` · [lines 90–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L90-L100)

```python
def test_trusted_events_verify_before_promoting_edge(self):
```

*test; its name states the checked behavior.*

### `test_identical_sha_is_idempotent`

**test** · `public` · [lines 102–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L102-L105)

```python
def test_identical_sha_is_idempotent(self):
```

*test; its name states the checked behavior.*

### `test_collision_and_registry_failure_do_not_push`

**test** · `public` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L107-L113)

```python
def test_collision_and_registry_failure_do_not_push(self):
```

*test; its name states the checked behavior.*

### `test_wrong_revision_never_authenticates`

**test** · `public` · [lines 115–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L115-L118)

```python
def test_wrong_revision_never_authenticates(self):
```

*test; its name states the checked behavior.*

### `test_wrong_pulled_image_cannot_promote_edge`

**test** · `public` · [lines 120–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L120-L123)

```python
def test_wrong_pulled_image_cannot_promote_edge(self):
```

*test; its name states the checked behavior.*

### `test_failed_registry_smoke_cannot_promote_edge`

**test** · `public` · [lines 125–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L125-L128)

```python
def test_failed_registry_smoke_cannot_promote_edge(self):
```

*test; its name states the checked behavior.*

### `tag_revision`

**py function** · `public` · [lines 130–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L130-L144)

```python
def tag_revision(self, merged=True):
```

Create an isolated commit graph with an origin/master reference.

**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `test_pushed_git_tag_publishes_matching_image_without_moving_edge`

**test** · `public` · [lines 146–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L146-L155)

```python
def test_pushed_git_tag_publishes_matching_image_without_moving_edge(self):
```

*test; its name states the checked behavior.*

### `test_git_hook_environment_cannot_redirect_fixture_or_publisher`

**test** · `public` · [lines 157–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L157-L177)

```python
def test_git_hook_environment_cannot_redirect_fixture_or_publisher(self):
```

Hook-local Git variables cannot redirect commits or ancestry checks.

**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `test_unmerged_tag_cannot_authenticate`

**test** · `public` · [lines 179–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L179-L185)

```python
def test_unmerged_tag_cannot_authenticate(self):
```

*test; its name states the checked behavior.*

### `test_reserved_and_incompatible_git_tags_cannot_authenticate`

**test** · `public` · [lines 187–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L187-L192)

```python
def test_reserved_and_incompatible_git_tags_cannot_authenticate(self):
```

*test; its name states the checked behavior.*

### `test_git_tag_collision_never_replaces_an_image`

**test** · `public` · [lines 194–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L194-L200)

```python
def test_git_tag_collision_never_replaces_an_image(self):
```

*test; its name states the checked behavior.*
