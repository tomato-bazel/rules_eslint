<!-- Generated with Stardoc: http://skydoc.bazel.build -->

eslint_test — lint sources with a workspace's own @npm eslint.

eslint is a Node tool whose binary + plugin/config closure live in the
consumer's `pnpm-lock.yaml`, so this ruleset deliberately does NOT fetch
eslint: the consumer passes its own aspect_rules_js-linked eslint binary,
the same way `rules_storybook` takes a `storybook_bin`. The macro emits a
`lint`-tagged `sh_test` that runs that binary over `srcs` against `config`.

    load("@npm//:eslint/package_json.bzl", eslint_bin = "bin")
    load("@rules_eslint//eslint:defs.bzl", "eslint_test")

    eslint_bin.eslint_binary(name = "eslint")

    eslint_test(
        name = "lint",
        srcs = glob(["**/*.ts", "**/*.tsx"]),
        eslint_bin = ":eslint",
        config = "//:eslint.config.mjs",
    )

CI runs every such target via `bazel test //... --test_tag_filters=lint`.

<a id="eslint_test"></a>

## eslint_test

<pre>
load("@rules_eslint//eslint:defs.bzl", "eslint_test")

eslint_test(<a href="#eslint_test-name">name</a>, <a href="#eslint_test-srcs">srcs</a>, <a href="#eslint_test-eslint_bin">eslint_bin</a>, <a href="#eslint_test-config">config</a>, <a href="#eslint_test-tags">tags</a>, <a href="#eslint_test-kwargs">**kwargs</a>)
</pre>

Lint `srcs` with the consumer-supplied @npm eslint binary.

**PARAMETERS**


| Name  | Description | Default Value |
| :------------- | :------------- | :------------- |
| <a id="eslint_test-name"></a>name |  target name.   |  none |
| <a id="eslint_test-srcs"></a>srcs |  source files to lint (`.ts`/`.tsx`/`.js`/...).   |  none |
| <a id="eslint_test-eslint_bin"></a>eslint_bin |  an executable eslint target — typically the `eslint_binary` produced by `@npm//:eslint/package_json.bzl`'s `bin` factory.   |  none |
| <a id="eslint_test-config"></a>config |  the flat eslint config file (e.g. `//:eslint.config.mjs`), passed to eslint via `--config`.   |  none |
| <a id="eslint_test-tags"></a>tags |  extra tags; `lint` is always added so test filters can select it.   |  `None` |
| <a id="eslint_test-kwargs"></a>kwargs |  forwarded to the underlying `sh_test` (visibility, size, …).   |  none |


