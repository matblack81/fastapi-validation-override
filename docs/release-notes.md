# Release Notes

## Latest Changes

### Internal

* ⬆️ Upgrade FastAPI to 0.170.9. PR [#156](https://github.com/matblack81/fastapi-validation-override/pull/156) by [@matblack81](https://github.com/matblack81).

## 1.3.4 (2026-12-12)

### Internal

* ⬆️ Upgrade FastAPI to 0.168.0, keeping 0.162.5 on Python 3.10. PR [#152](https://github.com/matblack81/fastapi-validation-override/pull/152) by [@matblack81](https://github.com/matblack81).
* 🔧 Tolerate the OpenTelemetry deprecation warning from FastAPI 0.162.5 on Python 3.10. PR [#151](https://github.com/matblack81/fastapi-validation-override/pull/151) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump pre-commit hooks. PR [#150](https://github.com/matblack81/fastapi-validation-override/pull/150) by [@matblack81](https://github.com/matblack81).

## 1.3.3 (2026-12-02)

### Fixes

* 🐛 Fix the cached OpenAPI schema being patched again on every call. PR [#141](https://github.com/matblack81/fastapi-validation-override/pull/141) by [@matblack81](https://github.com/matblack81).

### Docs

* 📝 Document that a cached OpenAPI schema is not patched again. PR [#146](https://github.com/matblack81/fastapi-validation-override/pull/146) by [@matblack81](https://github.com/matblack81).

### Internal

* ⬆ Bump the python-packages group across 1 directory with 8 updates. PR [#148](https://github.com/matblack81/fastapi-validation-override/pull/148) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆️ Upgrade anyio and ty to unblock the pytest 9.2 and ty bumps. PR [#147](https://github.com/matblack81/fastapi-validation-override/pull/147) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump fastapi from 0.162.0 to 0.162.5. PR [#145](https://github.com/matblack81/fastapi-validation-override/pull/145) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump annotated-doc from 0.0.5 to 0.0.6. PR [#144](https://github.com/matblack81/fastapi-validation-override/pull/144) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 2 updates. PR [#142](https://github.com/matblack81/fastapi-validation-override/pull/142) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump opentelemetry-api from 1.45.1 to 1.45.2. PR [#138](https://github.com/matblack81/fastapi-validation-override/pull/138) by [@dependabot[bot]](https://github.com/apps/dependabot).

## 1.3.2 (2026-11-02)

### Internal

* 🔧 Add keywords to the package metadata and drop the license classifier. PR [#136](https://github.com/matblack81/fastapi-validation-override/pull/136) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix re-runs of the Deploy Docs workflow. PR [#135](https://github.com/matblack81/fastapi-validation-override/pull/135) by [@matblack81](https://github.com/matblack81).

## 1.3.1 (2026-11-02)

### Internal

* ⬆ Bump pre-commit hooks. PR [#133](https://github.com/matblack81/fastapi-validation-override/pull/133) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump ty from 0.0.91 to 0.0.92 in the python-packages group across 1 directory. PR [#132](https://github.com/matblack81/fastapi-validation-override/pull/132) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 2 updates. PR [#130](https://github.com/matblack81/fastapi-validation-override/pull/130) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 2 updates. PR [#129](https://github.com/matblack81/fastapi-validation-override/pull/129) by [@dependabot[bot]](https://github.com/apps/dependabot).
* 🐛 Fix the pre-commit hooks bump workflow after the prek command rename. PR [#131](https://github.com/matblack81/fastapi-validation-override/pull/131) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump annotated-doc from 0.0.4 to 0.0.5. PR [#128](https://github.com/matblack81/fastapi-validation-override/pull/128) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 8 updates. PR [#127](https://github.com/matblack81/fastapi-validation-override/pull/127) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 5 updates. PR [#126](https://github.com/matblack81/fastapi-validation-override/pull/126) by [@dependabot[bot]](https://github.com/apps/dependabot).

## 1.3.0 (2026-10-28)

### Features

* ✨ Allow an async `error_builder` and one used with your own exception handler. PR [#120](https://github.com/matblack81/fastapi-validation-override/pull/120) by [@matblack81](https://github.com/matblack81).
* ✨ Add `media_type` to send and document validation errors under any JSON content type. PR [#107](https://github.com/matblack81/fastapi-validation-override/pull/107) by [@matblack81](https://github.com/matblack81).
* ✨ Add `error_builder` to replace the validation error body and its schema. PR [#105](https://github.com/matblack81/fastapi-validation-override/pull/105) by [@matblack81](https://github.com/matblack81).

### Fixes

* 🐛 Fix HTTPStatus status codes in the OpenAPI schema on Python 3.10. PR [#104](https://github.com/matblack81/fastapi-validation-override/pull/104) by [@matblack81](https://github.com/matblack81).

### Refactors

* ♻️ Give `error_builder` the request and the exception. PR [#121](https://github.com/matblack81/fastapi-validation-override/pull/121) by [@matblack81](https://github.com/matblack81).

### Docs

* ♻️ Rename unused `request` parameters to `_request` in examples. PR [#124](https://github.com/matblack81/fastapi-validation-override/pull/124) by [@matblack81](https://github.com/matblack81).
* 📝 Add an example of an error builder that keeps FastAPI's names. PR [#123](https://github.com/matblack81/fastapi-validation-override/pull/123) by [@matblack81](https://github.com/matblack81).
* 📝 Document error builder models that keep FastAPI's names. PR [#122](https://github.com/matblack81/fastapi-validation-override/pull/122) by [@matblack81](https://github.com/matblack81).
* 📝 Add screenshots of Swagger UI and ReDoc to the documentation. PR [#119](https://github.com/matblack81/fastapi-validation-override/pull/119) by [@matblack81](https://github.com/matblack81).
* 📝 Generate the README from the documentation site. PR [#118](https://github.com/matblack81/fastapi-validation-override/pull/118) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix the import order of the documentation snippets. PR [#117](https://github.com/matblack81/fastapi-validation-override/pull/117) by [@matblack81](https://github.com/matblack81).
* 📝 Add how it works, the reference and the examples to the documentation site. PR [#116](https://github.com/matblack81/fastapi-validation-override/pull/116) by [@matblack81](https://github.com/matblack81).
* 📝 Document every option of the override on its own page. PR [#115](https://github.com/matblack81/fastapi-validation-override/pull/115) by [@matblack81](https://github.com/matblack81).
* 📝 Add the home page and quick start to the documentation site. PR [#114](https://github.com/matblack81/fastapi-validation-override/pull/114) by [@matblack81](https://github.com/matblack81).
* 📝 Publish the release notes as a page of the site. PR [#113](https://github.com/matblack81/fastapi-validation-override/pull/113) by [@matblack81](https://github.com/matblack81).
* 👷 Build and deploy the documentation site to GitHub Pages. PR [#112](https://github.com/matblack81/fastapi-validation-override/pull/112) by [@matblack81](https://github.com/matblack81).
* 📝 Document `media_type` in the README. PR [#108](https://github.com/matblack81/fastapi-validation-override/pull/108) by [@matblack81](https://github.com/matblack81).
* 📝 Add the error builder section and its known limitation. PR [#106](https://github.com/matblack81/fastapi-validation-override/pull/106) by [@matblack81](https://github.com/matblack81).

### Internal

* ♻️ Document public parameters with `Annotated` and `Doc`. PR [#111](https://github.com/matblack81/fastapi-validation-override/pull/111) by [@matblack81](https://github.com/matblack81).
* ✅ Add tests for root_path and mounted apps. PR [#110](https://github.com/matblack81/fastapi-validation-override/pull/110) by [@matblack81](https://github.com/matblack81).
* ⬆️ Bump fastapi from 0.141.1 to 0.162.0. PR [#109](https://github.com/matblack81/fastapi-validation-override/pull/109) by [@matblack81](https://github.com/matblack81).
* 💡 Fix the snapshot regeneration command for new examples. PR [#103](https://github.com/matblack81/fastapi-validation-override/pull/103) by [@matblack81](https://github.com/matblack81).
* ✅ Snapshot the response codes of every example. PR [#102](https://github.com/matblack81/fastapi-validation-override/pull/102) by [@matblack81](https://github.com/matblack81).
* 🔥 Remove the leftover sync-pin markers from the workflows. PR [#101](https://github.com/matblack81/fastapi-validation-override/pull/101) by [@matblack81](https://github.com/matblack81).
* 👷 Install only the tests dependency group in the test workflows. PR [#100](https://github.com/matblack81/fastapi-validation-override/pull/100) by [@matblack81](https://github.com/matblack81).
* 🔧 Split the dev dependencies into a tests group. PR [#99](https://github.com/matblack81/fastapi-validation-override/pull/99) by [@matblack81](https://github.com/matblack81).

## 1.2.4 (2026-10-26)

### Docs

* 🔧 Replace old GitHub username in release notes links. PR [#92](https://github.com/matblack81/fastapi-validation-override/pull/92) by [@matblack81](https://github.com/matblack81).

### Internal

* 🔧 Allow the certifi package name in typos. PR [#97](https://github.com/matblack81/fastapi-validation-override/pull/97) by [@matblack81](https://github.com/matblack81).
* 👷 Run the FastAPI master workflow daily. PR [#96](https://github.com/matblack81/fastapi-validation-override/pull/96) by [@matblack81](https://github.com/matblack81).
* 👷 Add a weekly CI run against FastAPI master. PR [#95](https://github.com/matblack81/fastapi-validation-override/pull/95) by [@matblack81](https://github.com/matblack81).
* 👷 Test against the actual latest FastAPI in CI. PR [#94](https://github.com/matblack81/fastapi-validation-override/pull/94) by [@matblack81](https://github.com/matblack81).
* ✅ Migrate the test suite to TestClient. PR [#93](https://github.com/matblack81/fastapi-validation-override/pull/93) by [@matblack81](https://github.com/matblack81).

## 1.2.3 (2026-10-16)

### Internal

* 🔧 Update GitHub owner name. PR [#90](https://github.com/matblack81/fastapi-validation-override/pull/90) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump the python-packages group with 3 updates. PR [#89](https://github.com/matblack81/fastapi-validation-override/pull/89) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 3 updates. PR [#88](https://github.com/matblack81/fastapi-validation-override/pull/88) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 2 updates. PR [#87](https://github.com/matblack81/fastapi-validation-override/pull/87) by [@dependabot[bot]](https://github.com/apps/dependabot).

## 1.2.2 (2026-09-22)

### Internal

* ⬆ Bump anyio from 4.14.1 to 4.14.2. PR [#85](https://github.com/matblack81/fastapi-validation-override/pull/85) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 3 updates. PR [#84](https://github.com/matblack81/fastapi-validation-override/pull/84) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 8 updates. PR [#83](https://github.com/matblack81/fastapi-validation-override/pull/83) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump pre-commit hooks. PR [#82](https://github.com/matblack81/fastapi-validation-override/pull/82) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump the python-packages group with 4 updates. PR [#81](https://github.com/matblack81/fastapi-validation-override/pull/81) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump re-actors/alls-green from 1.2.2 to 1.3.0 in the github-actions group. PR [#80](https://github.com/matblack81/fastapi-validation-override/pull/80) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump fastapi from 0.140.0 to 0.141.1. PR [#79](https://github.com/matblack81/fastapi-validation-override/pull/79) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 9 updates. PR [#78](https://github.com/matblack81/fastapi-validation-override/pull/78) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 2 updates. PR [#77](https://github.com/matblack81/fastapi-validation-override/pull/77) by [@dependabot[bot]](https://github.com/apps/dependabot).
* 👷 Replace actions/labeler with Latest Changes App auto-labeling. PR [#76](https://github.com/matblack81/fastapi-validation-override/pull/76) by [@matblack81](https://github.com/matblack81).

## 1.2.1 (2026-08-12)

### Internal

* 👷 Tag CI action pins for sync tracking. PR [#74](https://github.com/matblack81/fastapi-validation-override/pull/74) by [@matblack81](https://github.com/matblack81).

## 1.2.0 (2026-08-11)

### Internal

* ♻️ Remove unused labeled/unlabeled events and label-checker job from workflows. PR [#72](https://github.com/matblack81/fastapi-validation-override/pull/72) by [@matblack81](https://github.com/matblack81).
* ⬆️ Migrate the test suite from httpx to httpx2. PR [#71](https://github.com/matblack81/fastapi-validation-override/pull/71) by [@matblack81](https://github.com/matblack81).
* ♻️ Refactor workflows to use `gh auth setup-git` for improved authentication. PR [#70](https://github.com/matblack81/fastapi-validation-override/pull/70) by [@matblack81](https://github.com/matblack81).
* ♻️ Simplify patch_422_responses to match what get_openapi() actually produces. PR [#69](https://github.com/matblack81/fastapi-validation-override/pull/69) by [@matblack81](https://github.com/matblack81).
* ♻️ Refactor GitHub Actions to improve token usage and credential persistence. PR [#68](https://github.com/matblack81/fastapi-validation-override/pull/68) by [@matblack81](https://github.com/matblack81).

## 1.1.1 (2026-08-08)

### Fixes

* 🐛 Fix orphaned validation schema components left in the OpenAPI output. PR [#66](https://github.com/matblack81/fastapi-validation-override/pull/66) by [@matblack81](https://github.com/matblack81).

### Docs

* 📝 Clarify that patch_422_responses targets get_openapi() output. PR [#58](https://github.com/matblack81/fastapi-validation-override/pull/58) by [@matblack81](https://github.com/matblack81).

### Internal

* 🐛 Fix release date defaulting to the date the script was imported. PR [#65](https://github.com/matblack81/fastapi-validation-override/pull/65) by [@matblack81](https://github.com/matblack81).
* 🐛 Type-check examples in pre-commit, matching the documented lint scope. PR [#64](https://github.com/matblack81/fastapi-validation-override/pull/64) by [@matblack81](https://github.com/matblack81).
* 📝 Clarify docstrings for the 422 no-op and validation ref naming. PR [#63](https://github.com/matblack81/fastapi-validation-override/pull/63) by [@matblack81](https://github.com/matblack81).
* ✅ Add test to ensure overriding validation error ignores subsequent calls with different args. PR [#62](https://github.com/matblack81/fastapi-validation-override/pull/62) by [@matblack81](https://github.com/matblack81).
* ✅ Add regression test for hidden query parameters with undocumented 422 behavior. PR [#61](https://github.com/matblack81/fastapi-validation-override/pull/61) by [@matblack81](https://github.com/matblack81).
* 🎨 Standardize how examples are run and documented. PR [#60](https://github.com/matblack81/fastapi-validation-override/pull/60) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix partial release state when release notes write fails. PR [#59](https://github.com/matblack81/fastapi-validation-override/pull/59) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix infinite recursion on self-referential callback components. PR [#57](https://github.com/matblack81/fastapi-validation-override/pull/57) by [@matblack81](https://github.com/matblack81).
* 🐛 Reject invalid bump types and cover prepare_release's untested error paths. PR [#56](https://github.com/matblack81/fastapi-validation-override/pull/56) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix partial release state when release notes update fails. PR [#55](https://github.com/matblack81/fastapi-validation-override/pull/55) by [@matblack81](https://github.com/matblack81).
* ⬆️ Bump tiangolo/latest-changes to 0.7.1. PR [#54](https://github.com/matblack81/fastapi-validation-override/pull/54) by [@matblack81](https://github.com/matblack81).
* ✅ Prove PR test changes actually catch a regression before merging. PR [#53](https://github.com/matblack81/fastapi-validation-override/pull/53) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump fastapi from 0.139.2 to 0.140.0. PR [#52](https://github.com/matblack81/fastapi-validation-override/pull/52) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 5 updates. PR [#51](https://github.com/matblack81/fastapi-validation-override/pull/51) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group with 2 updates. PR [#50](https://github.com/matblack81/fastapi-validation-override/pull/50) by [@dependabot[bot]](https://github.com/apps/dependabot).

## 1.1.0 (2026-08-01)

### Features

* ✨ Support custom validation error schemas with any field structure. PR [#44](https://github.com/matblack81/fastapi-validation-override/pull/44) by [@matblack81](https://github.com/matblack81).
* ✨ Extend validation error patching to webhooks and callbacks. PR [#35](https://github.com/matblack81/fastapi-validation-override/pull/35) by [@matblack81](https://github.com/matblack81).

### Fixes

* 🐛 Fix cyclic and unresolvable `$ref` handling in local response resolution. PR [#45](https://github.com/matblack81/fastapi-validation-override/pull/45) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix invalid OpenAPI produced when merging into a $ref target response. PR [#40](https://github.com/matblack81/fastapi-validation-override/pull/40) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix user-defined schemas being silently overwritten by validation error definitions. PR [#39](https://github.com/matblack81/fastapi-validation-override/pull/39) by [@matblack81](https://github.com/matblack81).
* 🐛 Base validation detection on FastAPI's 422 signal instead of schema shape alone. PR [#38](https://github.com/matblack81/fastapi-validation-override/pull/38) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix custom 422 models with a name ending in HTTPValidationError being silently deleted. PR [#37](https://github.com/matblack81/fastapi-validation-override/pull/37) by [@matblack81](https://github.com/matblack81).
* 🐛 Fix shared mutable schema objects leaking mutations across routes and apps. PR [#36](https://github.com/matblack81/fastapi-validation-override/pull/36) by [@matblack81](https://github.com/matblack81).

### Refactors

* ♻️ Refactor local $ref resolution to support reusable components across multiple sections. PR [#46](https://github.com/matblack81/fastapi-validation-override/pull/46) by [@matblack81](https://github.com/matblack81).
* ♻️ Read FastAPI's validation error definitions dynamically instead of at import time. PR [#41](https://github.com/matblack81/fastapi-validation-override/pull/41) by [@matblack81](https://github.com/matblack81).

### Docs

* 📝 Clarify behavior for `ValidationError`/`HTTPValidationError` schema collisions in README. PR [#48](https://github.com/matblack81/fastapi-validation-override/pull/48) by [@matblack81](https://github.com/matblack81).
* 📝 Clarify idempotency behavior in README. PR [#43](https://github.com/matblack81/fastapi-validation-override/pull/43) by [@matblack81](https://github.com/matblack81).

### Internal

* ✅ Cover webhooks and callbacks with a runnable example. PR [#47](https://github.com/matblack81/fastapi-validation-override/pull/47) by [@matblack81](https://github.com/matblack81).

## 1.0.0 (2026-07-28)

🎉 First stable release of fastapi-validation-override.

## 0.2.0 (2026-07-27)

### Features

* ✨ Keep validation errors documented at the target code even with a custom 422 response. PR [#31](https://github.com/matblack81/fastapi-validation-override/pull/31) by [@matblack81](https://github.com/matblack81).
* ✨ Add public patch_422_responses for schema patching outside override_validation_error. PR [#30](https://github.com/matblack81/fastapi-validation-override/pull/30) by [@matblack81](https://github.com/matblack81).

### Refactors

* ♻️ Reorder anyOf to list the validation error before the custom response. PR [#32](https://github.com/matblack81/fastapi-validation-override/pull/32) by [@matblack81](https://github.com/matblack81).

### Internal

* ⬆ Bump pre-commit hooks. PR [#29](https://github.com/matblack81/fastapi-validation-override/pull/29) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump the github-actions group with 3 updates. PR [#28](https://github.com/matblack81/fastapi-validation-override/pull/28) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump fastapi from 0.139.0 to 0.139.2. PR [#27](https://github.com/matblack81/fastapi-validation-override/pull/27) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the python-packages group with 5 updates. PR [#26](https://github.com/matblack81/fastapi-validation-override/pull/26) by [@dependabot[bot]](https://github.com/apps/dependabot).
* 👷 Replace Dependabot pre-commit ecosystem with custom bump workflow. PR [#25](https://github.com/matblack81/fastapi-validation-override/pull/25) by [@matblack81](https://github.com/matblack81).
* ⬆ Bump the python-packages group across 1 directory with 6 updates. PR [#24](https://github.com/matblack81/fastapi-validation-override/pull/24) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ Bump the github-actions group across 1 directory with 4 updates. PR [#23](https://github.com/matblack81/fastapi-validation-override/pull/23) by [@dependabot[bot]](https://github.com/apps/dependabot).

## 0.1.3 (2026-07-10)

### Refactors

* ♻️ Clarify idempotency guard comment to reflect actual behavior. PR [#17](https://github.com/matblack81/fastapi-validation-override/pull/17) by [@matblack81](https://github.com/matblack81).

### Docs

* 📝 Fix wrong package name in installation commands. PR [#19](https://github.com/matblack81/fastapi-validation-override/pull/19) by [@matblack81](https://github.com/matblack81).

### Internal

* ✅ Add tests for query param validation and multi-method path patching. PR [#18](https://github.com/matblack81/fastapi-validation-override/pull/18) by [@matblack81](https://github.com/matblack81).

## 0.1.2 (2026-07-09)

### Internal

* 🔧 Integrate Codecov for coverage tracking and update README. PR [#15](https://github.com/matblack81/fastapi-validation-override/pull/15) by [@matblack81](https://github.com/matblack81).

## 0.1.1 (2026-07-09)

### Docs

* 📝 Rewrite README with PyPI-safe links and corrected project metadata. PR [#13](https://github.com/matblack81/fastapi-validation-override/pull/13) by [@matblack81](https://github.com/matblack81).

### Internal

* ⬆ bump the python-packages group with 5 updates. PR [#11](https://github.com/matblack81/fastapi-validation-override/pull/11) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ bump https://github.com/crate-ci/typos from v1.48.0 to 5.0.7 in the pre-commit group. PR [#9](https://github.com/matblack81/fastapi-validation-override/pull/9) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ bump dorny/paths-filter from 4.0.1 to 4.0.2 in the github-actions group. PR [#10](https://github.com/matblack81/fastapi-validation-override/pull/10) by [@dependabot[bot]](https://github.com/apps/dependabot).
* ⬆ bump fastapi from 0.138.0 to 0.139.0. PR [#12](https://github.com/matblack81/fastapi-validation-override/pull/12) by [@dependabot[bot]](https://github.com/apps/dependabot).
* 🔧 Overhaul CI/CD workflows for labeling, releases, and coverage tracking. PR [#8](https://github.com/matblack81/fastapi-validation-override/pull/8) by [@matblack81](https://github.com/matblack81).

## 0.1.0 (2026-06-25)

🚀 First official public release of **fastapi-validation-override**.

Override FastAPI's default 422 validation error with any HTTP status code — patching both the runtime exception handler and the OpenAPI schema in a single call.

### Features

* ✨ Override the default 422 validation error with any HTTP status code at runtime and in the OpenAPI schema with a single call.
* ✨ Automatic OpenAPI schema patch: the 422 entry is replaced by the target status code across all routes that produce a `HTTPValidationError`.
* ✨ Smart schema merge: if a route already declares a response at the target status code, the validation error schema is merged using `anyOf`.
* ✨ Custom `app.openapi` preserved: any custom OpenAPI function set by the developer is called first; the patch is applied on top of its output.
* ✨ Custom exception handler: `handle_exceptions=False` patches only the schema, leaving full control of exception handling to the developer.
* ✨ Idempotent: safe to call multiple times on the same app instance.
