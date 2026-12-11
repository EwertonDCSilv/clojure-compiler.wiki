# `tests/scripts/container_publish.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [container_publish.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py) · **Language:** Python · **Lines:** 205 · **Functions:** 15 (3 documented)

## Overview

Publication policy and tag preservation with a fake registry and Docker CLI.

## At a glance

- **Defines:** 1 class, 15 py function
- **Entry points** (public or exported): `setUp`, `run_publish`, `test_untrusted_events_never_touch_docker`, `test_trusted_events_verify_before_promoting_edge`, `test_identical_sha_is_idempotent`, `test_collision_and_registry_failure_do_not_push`, `test_wrong_revision_never_authenticates`, `test_wrong_pulled_image_cannot_promote_edge`, `test_failed_registry_smoke_cannot_promote_edge`, `tag_revision`, `test_pushed_git_tag_publishes_matching_image_without_moving_edge`, `test_git_hook_environment_cannot_redirect_fixture_or_publisher`, `test_unmerged_tag_cannot_authenticate`, `test_reserved_and_incompatible_git_tags_cannot_authenticate`, `test_git_tag_collision_never_replaces_an_image`
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L44) | class | `ContainerPublication` | Untrusted runs cannot authenticate; SHA collisions cannot change releases. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L47) | py function | `setUp` | *undocumented* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L71) | py function | `run_publish` | Run the real publisher against the fake CLI and return its effects. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L80) | py function | `test_untrusted_events_never_touch_docker` | *undocumented* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L90) | py function | `test_trusted_events_verify_before_promoting_edge` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L102) | py function | `test_identical_sha_is_idempotent` | *undocumented* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L107) | py function | `test_collision_and_registry_failure_do_not_push` | *undocumented* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L115) | py function | `test_wrong_revision_never_authenticates` | *undocumented* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L120) | py function | `test_wrong_pulled_image_cannot_promote_edge` | *undocumented* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L125) | py function | `test_failed_registry_smoke_cannot_promote_edge` | *undocumented* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L130) | py function | `tag_revision` | Create an isolated commit graph with an origin/master reference. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L146) | py function | `test_pushed_git_tag_publishes_matching_image_without_moving_edge` | *undocumented* |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L157) | py function | `test_git_hook_environment_cannot_redirect_fixture_or_publisher` | Hook-local Git variables cannot redirect commits or ancestry checks. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L179) | py function | `test_unmerged_tag_cannot_authenticate` | *undocumented* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L187) | py function | `test_reserved_and_incompatible_git_tags_cannot_authenticate` | *undocumented* |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L194) | py function | `test_git_tag_collision_never_replaces_an_image` | *undocumented* |

## Items

### `ContainerPublication`

**class** · `public` · [lines 44–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L44-L200)

```python
class ContainerPublication(unittest.TestCase):
```

Untrusted runs cannot authenticate; SHA collisions cannot change releases.

**Exercised by tests** (1): `test_git_hook_environment_cannot_redirect_fixture_or_publisher` in [container_publish.py](tests-scripts-container_publish_py) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L166))  

### `setUp`

**py function** · `public` · [lines 47–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L47-L69)

```python
def setUp(self):
```

*undocumented.*

**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `run_publish`

**py function** · `public` · [lines 71–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L71-L78)

```python
def run_publish(self, **env):
```

Run the real publisher against the fake CLI and return its effects.

### `test_untrusted_events_never_touch_docker`

**py function** · `public` · [lines 80–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L80-L88)

```python
def test_untrusted_events_never_touch_docker(self):
```

*undocumented.*

### `test_trusted_events_verify_before_promoting_edge`

**py function** · `public` · [lines 90–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L90-L100)

```python
def test_trusted_events_verify_before_promoting_edge(self):
```

*undocumented.*

### `test_identical_sha_is_idempotent`

**py function** · `public` · [lines 102–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L102-L105)

```python
def test_identical_sha_is_idempotent(self):
```

*undocumented.*

### `test_collision_and_registry_failure_do_not_push`

**py function** · `public` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L107-L113)

```python
def test_collision_and_registry_failure_do_not_push(self):
```

*undocumented.*

### `test_wrong_revision_never_authenticates`

**py function** · `public` · [lines 115–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L115-L118)

```python
def test_wrong_revision_never_authenticates(self):
```

*undocumented.*

### `test_wrong_pulled_image_cannot_promote_edge`

**py function** · `public` · [lines 120–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L120-L123)

```python
def test_wrong_pulled_image_cannot_promote_edge(self):
```

*undocumented.*

### `test_failed_registry_smoke_cannot_promote_edge`

**py function** · `public` · [lines 125–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L125-L128)

```python
def test_failed_registry_smoke_cannot_promote_edge(self):
```

*undocumented.*

### `tag_revision`

**py function** · `public` · [lines 130–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L130-L144)

```python
def tag_revision(self, merged=True):
```

Create an isolated commit graph with an origin/master reference.

**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `test_pushed_git_tag_publishes_matching_image_without_moving_edge`

**py function** · `public` · [lines 146–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L146-L155)

```python
def test_pushed_git_tag_publishes_matching_image_without_moving_edge(self):
```

*undocumented.*

### `test_git_hook_environment_cannot_redirect_fixture_or_publisher`

**py function** · `public` · [lines 157–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L157-L177)

```python
def test_git_hook_environment_cannot_redirect_fixture_or_publisher(self):
```

Hook-local Git variables cannot redirect commits or ancestry checks.

**Calls** (2): [`git`](scripts-pre-release-check_py), [`ContainerPublication`](tests-scripts-container_publish_py)  

### `test_unmerged_tag_cannot_authenticate`

**py function** · `public` · [lines 179–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L179-L185)

```python
def test_unmerged_tag_cannot_authenticate(self):
```

*undocumented.*

### `test_reserved_and_incompatible_git_tags_cannot_authenticate`

**py function** · `public` · [lines 187–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L187-L192)

```python
def test_reserved_and_incompatible_git_tags_cannot_authenticate(self):
```

*undocumented.*

### `test_git_tag_collision_never_replaces_an_image`

**py function** · `public` · [lines 194–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L194-L200)

```python
def test_git_tag_collision_never_replaces_an_image(self):
```

*undocumented.*
