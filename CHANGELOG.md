# Changelog

## [0.8.0](https://github.com/fonta81/diff2test/compare/v0.7.4...v0.8.0) (2026-12-12)


### Features

* **action:** add composite action definition ([2b572eb](https://github.com/fonta81/diff2test/commit/2b572eb9629838db10b22fc8ca1619cda6a9cbd9))
* **action:** implement composite action steps ([1821b3f](https://github.com/fonta81/diff2test/commit/1821b3fd2fad52b1f6d62cf76341e0ff23d29850))
* **cli:** add ci command for github actions ([0f0d680](https://github.com/fonta81/diff2test/commit/0f0d6800fd817c96abb2ce509ddbb5795dfabb34))
* **cli:** add detect command ([eb9c656](https://github.com/fonta81/diff2test/commit/eb9c656bb6a464171af33e0c3c31395720e8bc9c))
* **cli:** add generate command ([aaed9a8](https://github.com/fonta81/diff2test/commit/aaed9a8c03fcc40cb662b6ade923ce2a56694471))
* **cli:** add init command ([ddf2adb](https://github.com/fonta81/diff2test/commit/ddf2adbe3e17630da9d29c6a7f93d9c5a9871f1b))
* **cli:** add pipeline orchestrator ([6306126](https://github.com/fonta81/diff2test/commit/6306126ed2dea8e2b8e15bedc4530a0e0ec35851))
* **cli:** add summary output and exit codes ([90d07f2](https://github.com/fonta81/diff2test/commit/90d07f27032b9d542e330d0ffb22e82992a341a5))
* **config:** add default exclude patterns ([2879a7b](https://github.com/fonta81/diff2test/commit/2879a7b7c2748c9fa4c0b89d87e812daa0681b0d))
* **config:** add test framework auto-detection ([96d0625](https://github.com/fonta81/diff2test/commit/96d0625c4e5694cec07ea3810ad8005310519ab8))
* **config:** auto-detect Vitest and Jest from package.json ([#34](https://github.com/fonta81/diff2test/issues/34)) ([dc9a7a4](https://github.com/fonta81/diff2test/commit/dc9a7a4f2bfd8251b7357e9fd9ba100f8c37462c))
* **config:** load optional .diff2test.yml ([a2ad59d](https://github.com/fonta81/diff2test/commit/a2ad59dce85972cee421f12bd0057e986205f009))
* **config:** merge config layers with precedence ([3f49224](https://github.com/fonta81/diff2test/commit/3f49224003a0071e4fe9972d72abd9fde03afcc4))
* **context:** add prompt templates ([90a5a71](https://github.com/fonta81/diff2test/commit/90a5a7143e87e5ad0c32ee4fbdde0adbdc6eb277))
* **context:** build fix prompt with failure output ([a9dbdc6](https://github.com/fonta81/diff2test/commit/a9dbdc6251f2e4f3fc8ff9d766a658f88c9a76bf))
* **context:** build generation prompt from context ([e96c6c7](https://github.com/fonta81/diff2test/commit/e96c6c70c43f336f01a82c926136ab4444689c66))
* **context:** collect source code context ([3a59a02](https://github.com/fonta81/diff2test/commit/3a59a02f03f0c87c8d7536b5ea07cba4360d5cd9))
* **context:** find relevant example tests for style cloning ([5f6c1c5](https://github.com/fonta81/diff2test/commit/5f6c1c5d3fe10639517a71abe871927ce47fe239))
* **context:** resolve target test file path ([a3a64da](https://github.com/fonta81/diff2test/commit/a3a64daaed2885a52f01f403fa4d86c776105325))
* **git:** add git command wrapper and diff retrieval ([4927bd0](https://github.com/fonta81/diff2test/commit/4927bd0f14f54c801bb2fdc25541246060eb4fa1))
* **git:** add unified diff parser with hunk extraction ([1ca4ef5](https://github.com/fonta81/diff2test/commit/1ca4ef5c05620ea0664c8f3a888f925575353013))
* **git:** detect source language by file extension ([671e122](https://github.com/fonta81/diff2test/commit/671e122c5fba39901904d0cc22d31644386eca3e))
* **git:** enforce max files and diff line limits ([e7bab04](https://github.com/fonta81/diff2test/commit/e7bab04d91a460bcb941cc70e025c7651838ceda))
* **git:** extract changed functions and classes ([c94dbdf](https://github.com/fonta81/diff2test/commit/c94dbdfe4d840448423372dce3ef78f92605efcf))
* **git:** filter ignored and unsupported files ([cd7f29c](https://github.com/fonta81/diff2test/commit/cd7f29cac30329382a5c6b3424728c228da0535a))
* **github:** add minimal rest api client ([903999c](https://github.com/fonta81/diff2test/commit/903999c62625f3d0699503e2f18df2ef93b3f2b8))
* **github:** commit and push passing tests to pr branch ([0c7523c](https://github.com/fonta81/diff2test/commit/0c7523ca0e03c2baeb04eae4f3cc61b4014bb1e9))
* **github:** fall back to comment mode for fork prs ([d315d94](https://github.com/fonta81/diff2test/commit/d315d94bcb57553e7f1a8c7aaac65aa6e8add869))
* **github:** load pull request context from event payload ([15edcf7](https://github.com/fonta81/diff2test/commit/15edcf7fcb20c9774c7c6e8531ae494a206c53dd))
* **github:** upsert pr comment with generation report ([9b0adcd](https://github.com/fonta81/diff2test/commit/9b0adcde876f4d9b197fc1cdfdcd5dbd792e4784))
* **lang:** add Java and Kotlin (JUnit 5 - Maven / Gradle) support ([#65](https://github.com/fonta81/diff2test/issues/65)) ([2a0a2a9](https://github.com/fonta81/diff2test/commit/2a0a2a93a93a7531e296241b4a256786c76c6400))
* **lang:** add PHP (PHPUnit / Pest) support ([#56](https://github.com/fonta81/diff2test/issues/56)) ([db86d99](https://github.com/fonta81/diff2test/commit/db86d99ff1062bbe74f63a2cc13403fd5a417561)), closes [#38](https://github.com/fonta81/diff2test/issues/38)
* **llm:** add client protocol and factory ([ed6c4fb](https://github.com/fonta81/diff2test/commit/ed6c4fbfb19549934e95a1b0a3b9b9779ba1e412))
* **llm:** add fallback_provider and fallback_model on rate limits ([#43](https://github.com/fonta81/diff2test/issues/43)) ([9076172](https://github.com/fonta81/diff2test/commit/90761723cec9f3d2601eb915a9ce75240c0f13d4))
* **llm:** add native anthropic client and openrouter, mistral, lmstudio presets ([#41](https://github.com/fonta81/diff2test/issues/41)) ([e4c9f02](https://github.com/fonta81/diff2test/commit/e4c9f02b48bd0ea8f02e6bcc262135cb48c4b1ae))
* **llm:** add openai-compatible http client ([6c35cec](https://github.com/fonta81/diff2test/commit/6c35cecad58f4429d7b65c2e5e21fa6ac44711eb))
* **llm:** add optional litellm adapter ([23a842f](https://github.com/fonta81/diff2test/commit/23a842f4d24d5328d3396912f0cbade7c1ea3f1b))
* **llm:** add provider presets ([2659256](https://github.com/fonta81/diff2test/commit/265925608f1cdc82bc55fef0105f85dbf877a0b3))
* **llm:** default to github models when token is available ([7bb4b15](https://github.com/fonta81/diff2test/commit/7bb4b1519b60936d9832fc5da9368fef95a482c9))
* **llm:** extract code block from model response ([acb1d16](https://github.com/fonta81/diff2test/commit/acb1d1609299a241d6cc3d638384d65a8ae0769e))
* **llm:** handle github models rate limits gracefully ([7e0488e](https://github.com/fonta81/diff2test/commit/7e0488e585d51cdaebd2a65d64e2484c9fc800ef))
* **models:** add core dataclasses ([46b2359](https://github.com/fonta81/diff2test/commit/46b235994c1f0991b0fb9a46e582c12173eb58d0))
* **profiles:** add built-in typescript-vitest and typescript-jest profiles ([#35](https://github.com/fonta81/diff2test/issues/35)) ([0cf9163](https://github.com/fonta81/diff2test/commit/0cf9163b9626eb5fe70cf1fcf096fd45efc53a6d))
* **profiles:** add dart-flutter profile ([797ddf8](https://github.com/fonta81/diff2test/commit/797ddf831022abc9ea443bfc238132a3d9de2bb7))
* **profiles:** add generic profile ([55964d0](https://github.com/fonta81/diff2test/commit/55964d0a0b7fd1b6385bb43db0a824c0625e9d73))
* **profiles:** add Go testing profile ([#29](https://github.com/fonta81/diff2test/issues/29)) ([6a12800](https://github.com/fonta81/diff2test/commit/6a1280065fe16dc1d9f321ada97cc8e2f8aceffe))
* **profiles:** add profile schema and loader ([87549bc](https://github.com/fonta81/diff2test/commit/87549bc447180438892fa146c7fb3e62d8b21889))
* **profiles:** add python-fastapi profile ([caae0f2](https://github.com/fonta81/diff2test/commit/caae0f2342f8fcca3f75e68817c4e76c5a0799d4))
* **profiles:** add rust-cargo profile ([#46](https://github.com/fonta81/diff2test/issues/46)) ([0b199ac](https://github.com/fonta81/diff2test/commit/0b199ac551498e7d3f72d1c369cacf9e08457445)), closes [#26](https://github.com/fonta81/diff2test/issues/26)
* **quality:** add changed-line coverage, mutation testing, and Python/Flutter benchmark harness ([#51](https://github.com/fonta81/diff2test/issues/51)) ([f9cc6c1](https://github.com/fonta81/diff2test/commit/f9cc6c1fdd2c5fbde3468a2264f26acf433f4940))
* **quality:** add opt-in --quality-check reporting for CLI and PR comments ([#57](https://github.com/fonta81/diff2test/issues/57)) ([6044e38](https://github.com/fonta81/diff2test/commit/6044e38fde894b1992716d56f5f0cb7ad690f48c))
* **quality:** add quality thresholds, surviving-mutant feedback, and PR gate warnings ([#62](https://github.com/fonta81/diff2test/issues/62)) ([8a7fa37](https://github.com/fonta81/diff2test/commit/8a7fa37cffba1b4f090fad7974f03f601da7f0fb))
* **runner:** accept only passing tests ([d89fc92](https://github.com/fonta81/diff2test/commit/d89fc92b04ae6c57922bd6d23e413743ed74e51d))
* **runner:** add guards against hollow tests ([16b2fe0](https://github.com/fonta81/diff2test/commit/16b2fe0e7798ff69fccba62ef1f3dfc78fa82c32))
* **runner:** add self-healing retry loop ([0afcece](https://github.com/fonta81/diff2test/commit/0afcece0ebbca077bfc50c50b505ea939a7c4b18))
* **runner:** add structured run report ([ca9907e](https://github.com/fonta81/diff2test/commit/ca9907e6c44e685216e0000fffc4c1bbaf0cf0c3))
* **runner:** add transactional test file writer ([819eb12](https://github.com/fonta81/diff2test/commit/819eb12c48677d8005e74f1f51710b0fe4e076f7))
* **runner:** optionally verify full test suite ([adc3be0](https://github.com/fonta81/diff2test/commit/adc3be002e63598c4a17705eae3ac076e795d593))
* **runner:** run test command as subprocess ([600de71](https://github.com/fonta81/diff2test/commit/600de71d08df087168f179e2b5bcc507397dba07))
* **summary:** add generation result summary helpers ([89e2be0](https://github.com/fonta81/diff2test/commit/89e2be00ff71dd74d695dd2cdb254d06eac24f1f))
* **symbols:** add optional tree-sitter symbol extraction with regex fallback ([#47](https://github.com/fonta81/diff2test/issues/47)) ([63a958e](https://github.com/fonta81/diff2test/commit/63a958ef190bfe6863de95a8d8b8b76e5a06f48d))


### Bug Fixes

* **action:** isolate venv, preserve config defaults, and fix shallow fetch refspec ([2d8667d](https://github.com/fonta81/diff2test/commit/2d8667d19289a5c79ae72d5cce3a9ddbc3720a4d))
* align pyproject license metadata with pep 639 ([8f10660](https://github.com/fonta81/diff2test/commit/8f10660f0e467c686f2351c5879d2533bf819f57))
* **ci:** configure packages root in release-please-config.json ([#36](https://github.com/fonta81/diff2test/issues/36)) ([96a453b](https://github.com/fonta81/diff2test/commit/96a453b7eeb68c70a9c7700fb93893289a910a40))
* **ci:** fix Action Self-Test on push to main ([#33](https://github.com/fonta81/diff2test/issues/33)) ([bcf71f8](https://github.com/fonta81/diff2test/commit/bcf71f850d84fc64b9620b88151ae6e8f2d490ac))
* **ci:** publish to pypi when release-please completes ([#70](https://github.com/fonta81/diff2test/issues/70)) ([f8911dd](https://github.com/fonta81/diff2test/commit/f8911dd27f0e140a376d814270325bd26a0919c4))
* **ci:** read the loop-guard actor from the event payload ([#69](https://github.com/fonta81/diff2test/issues/69)) ([f3e672f](https://github.com/fonta81/diff2test/commit/f3e672f443bf917058e8a43f20d201a6ca2f225d))
* **ci:** support DEEPSEEK_API_KEY and skip gracefully in Live E2E ([#79](https://github.com/fonta81/diff2test/issues/79)) ([564c08f](https://github.com/fonta81/diff2test/commit/564c08f21aab045ea1e38f9c18b7caa1f1332661))
* **cli:** validate ci mode, avoid empty pr comments, and honor report path ([e670590](https://github.com/fonta81/diff2test/commit/e6705904791ee2dabe57b43e6b1259679ea1380e))
* **config:** respect explicit generic profile selection ([467f23f](https://github.com/fonta81/diff2test/commit/467f23f381399fa16ce5b2ad57e199c90d941a18))
* **context:** apply profile test_dir, test_file_pattern, and example_globs ([#50](https://github.com/fonta81/diff2test/issues/50)) ([52a8665](https://github.com/fonta81/diff2test/commit/52a8665320571250ca34f181ebdf06975ea4b638))
* extract guarded symbols, paginate comments, report empty runs, and accept kotest specs ([#68](https://github.com/fonta81/diff2test/issues/68)) ([da23d32](https://github.com/fonta81/diff2test/commit/da23d32d28c876fd4df148fd7234e4ba67453967))
* **flutter:** count verify() assertions, include Dart test helpers, and ignore empty LCOV ([#63](https://github.com/fonta81/diff2test/issues/63)) ([73e27c7](https://github.com/fonta81/diff2test/commit/73e27c798c98f857a058ac7c83dbac764b60bdfa))
* **flutter:** inject pubspec package import URI into Dart test context ([#55](https://github.com/fonta81/diff2test/issues/55)) ([befcdfa](https://github.com/fonta81/diff2test/commit/befcdfa7a0aafc24451c33abd669124531556ee2))
* **git:** handle shallow clones in ci ([7f6ec9f](https://github.com/fonta81/diff2test/commit/7f6ec9f2c3d9480c8e830fbd6d685d3e88d40cc9))
* **github:** harden detached head push, rate-limit check, and comment rendering ([b3631ba](https://github.com/fonta81/diff2test/commit/b3631ba91befbb2ba4566d75c152a69993166c8a))
* **github:** skip runs triggered by bot actor ([9062d3e](https://github.com/fonta81/diff2test/commit/9062d3e87d136c96cb349ba931f4867865ad172c))
* **github:** skip runs when head commit is generated by diff2test ([88ae756](https://github.com/fonta81/diff2test/commit/88ae756583dcb5ef486375262bed590ffd0527d8))
* **git:** preserve deletion-only diff hunks in filter, symbols, and prompts ([#49](https://github.com/fonta81/diff2test/issues/49)) ([81b92c1](https://github.com/fonta81/diff2test/commit/81b92c1a340f4986f683b556ec7322a38b00e965))
* **git:** support non-ascii and quoted paths in git diff ([2cfca96](https://github.com/fonta81/diff2test/commit/2cfca966959421514c21923c6ca79cc8dc51fb7d))
* harden mutation baseline, command parsing, loop guard, and rust targets ([#66](https://github.com/fonta81/diff2test/issues/66)) ([c035225](https://github.com/fonta81/diff2test/commit/c0352258c88f53650d06922d075d7de00750c7de))
* **llm:** fail fast when the retired github provider is selected ([#75](https://github.com/fonta81/diff2test/issues/75)) ([91d79ab](https://github.com/fonta81/diff2test/commit/91d79ab6970ea7cc0452d54686c470cccc1da08f))
* **llm:** follow HTTP redirects and include response snippet in malformed payload error ([edc30ee](https://github.com/fonta81/diff2test/commit/edc30eee6a1ba40a112c8ef236ecf9eed1b25cb1))
* **llm:** use deepseek-chat as default deepseek model ([bf50d97](https://github.com/fonta81/diff2test/commit/bf50d97ece868ea3b5236b0a4f3e6d713cf80bbb))
* **quality:** use target Python interpreter for coverage and add Go/TS coverage ([#61](https://github.com/fonta81/diff2test/issues/61)) ([66d1439](https://github.com/fonta81/diff2test/commit/66d1439d878ea5cc043547e9a9218e7d95b1ccf6))
* **runner:** harden hollow-test, assertion-weakening, and changed-symbol guards ([#48](https://github.com/fonta81/diff2test/issues/48)) ([bd73c6e](https://github.com/fonta81/diff2test/commit/bd73c6eeb94a99ba0b43a6e2dfa23f00893201d7))
* **runner:** resolve executable via shutil.which and abort on exit 127 ([b56d647](https://github.com/fonta81/diff2test/commit/b56d647adac214bfdf90405ce361881d204ffc76))


### Documentation

* add code of conduct and security policy ([e53eaca](https://github.com/fonta81/diff2test/commit/e53eacaa4f1b813d593978c1ad3bd4aa32c84ac3))
* add configuration reference ([cb3d3cf](https://github.com/fonta81/diff2test/commit/cb3d3cf9fe40a9a6d68cc0ca4b9261e47fcdc0f0))
* add contributing guide ([062230d](https://github.com/fonta81/diff2test/commit/062230d8dc3d60ab113fa4b3948a0e3078d144d9))
* add demo recordings and demo repo link ([f5fb48d](https://github.com/fonta81/diff2test/commit/f5fb48d44e716a3e18df0841a6f3d58f5e4a6391))
* add faq and limitations ([5e3dac4](https://github.com/fonta81/diff2test/commit/5e3dac4f04effcf95da57893fe01c4f1431c2d72))
* add guide for writing profiles ([11d0415](https://github.com/fonta81/diff2test/commit/11d0415ad3ff71b8f19cd9be6502ce18fc939b1d))
* add initial readme skeleton ([cebc317](https://github.com/fonta81/diff2test/commit/cebc31719d486427c88ea7737e96d4d7767184c3))
* add quick start for action and cli ([8ee4dee](https://github.com/fonta81/diff2test/commit/8ee4dee7d3e68ea3586472b1a8ad975ef0998702))
* align profile schema, dart-flutter name, and provider list ([c6ad6b7](https://github.com/fonta81/diff2test/commit/c6ad6b73187e96fdd03781f48ee82375aa9e5a0d))
* **benchmarks:** record live Python and Flutter results on deepseek-chat ([#54](https://github.com/fonta81/diff2test/issues/54)) ([a3a9e5a](https://github.com/fonta81/diff2test/commit/a3a9e5ad1955a73819395e74bc8d2484ac266cf2))
* clarify illustrative gif, demo repo link, and experimental frameworks ([a7f4dda](https://github.com/fonta81/diff2test/commit/a7f4ddadfb9c6b6f4a86d1f9cca5f7e405d9d5d0))
* document required workflow permissions ([14c550b](https://github.com/fonta81/diff2test/commit/14c550b05a9dd5a62e6883604b0a72a68801acc3))
* link live quality-checked demo PR and add DI service benchmark ([#59](https://github.com/fonta81/diff2test/issues/59)) ([a75dd24](https://github.com/fonta81/diff2test/commit/a75dd2435e8709fe66c68a2308055d995efd9d9e))
* **php:** document phpunit/pest profiles and exclude vendor/** ([#58](https://github.com/fonta81/diff2test/issues/58)) ([da5103b](https://github.com/fonta81/diff2test/commit/da5103b4a3552ad9ac3a6d2b3e7bea6fa9a351b0))
* restructure readme for launch ([7f8ec74](https://github.com/fonta81/diff2test/commit/7f8ec747875c32143661a615c4f9a0b3edd8c4e1))
* sync README provider list and fallback_model with v0.3.0 ([#44](https://github.com/fonta81/diff2test/issues/44)) ([b2b7c5e](https://github.com/fonta81/diff2test/commit/b2b7c5e7403ff435e69bc878ee50d207a449394b))
* sync rust-cargo built-in profile and v0.4.0 configuration docs ([#52](https://github.com/fonta81/diff2test/issues/52)) ([7364c0a](https://github.com/fonta81/diff2test/commit/7364c0ae8e1dd89cb1aac7e442fef08d4bdfa90c))
* upgrade README for launch and fix v0 major tag in publish workflow ([#80](https://github.com/fonta81/diff2test/issues/80)) ([8efc545](https://github.com/fonta81/diff2test/commit/8efc545db47607bd6848221b7b91bd31e1633dda))

## [0.7.4](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.7.3...v0.7.4) (2026-12-08)


### Documentation

* upgrade README for launch and fix v0 major tag in publish workflow ([#80](https://github.com/mehmetakifkucukkaya/diff2test/issues/80)) ([8efc545](https://github.com/mehmetakifkucukkaya/diff2test/commit/8efc545db47607bd6848221b7b91bd31e1633dda))

## [0.7.3](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.7.2...v0.7.3) (2026-12-08)


### Bug Fixes

* **ci:** support DEEPSEEK_API_KEY and skip gracefully in Live E2E ([#79](https://github.com/mehmetakifkucukkaya/diff2test/issues/79)) ([564c08f](https://github.com/mehmetakifkucukkaya/diff2test/commit/564c08f21aab045ea1e38f9c18b7caa1f1332661))
* **llm:** fail fast when the retired github provider is selected ([#75](https://github.com/mehmetakifkucukkaya/diff2test/issues/75)) ([91d79ab](https://github.com/mehmetakifkucukkaya/diff2test/commit/91d79ab6970ea7cc0452d54686c470cccc1da08f))

## [0.7.2](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.7.1...v0.7.2) (2026-12-06)


### Bug Fixes

* **ci:** publish to pypi when release-please completes ([#70](https://github.com/mehmetakifkucukkaya/diff2test/issues/70)) ([f8911dd](https://github.com/mehmetakifkucukkaya/diff2test/commit/f8911dd27f0e140a376d814270325bd26a0919c4))

## [0.7.1](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.7.0...v0.7.1) (2026-12-06)


### Bug Fixes

* **ci:** read the loop-guard actor from the event payload ([#69](https://github.com/mehmetakifkucukkaya/diff2test/issues/69)) ([f3e672f](https://github.com/mehmetakifkucukkaya/diff2test/commit/f3e672f443bf917058e8a43f20d201a6ca2f225d))
* extract guarded symbols, paginate comments, report empty runs, and accept kotest specs ([#68](https://github.com/mehmetakifkucukkaya/diff2test/issues/68)) ([da23d32](https://github.com/mehmetakifkucukkaya/diff2test/commit/da23d32d28c876fd4df148fd7234e4ba67453967))
* harden mutation baseline, command parsing, loop guard, and rust targets ([#66](https://github.com/mehmetakifkucukkaya/diff2test/issues/66)) ([c035225](https://github.com/mehmetakifkucukkaya/diff2test/commit/c0352258c88f53650d06922d075d7de00750c7de))

## [0.7.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.6.0...v0.7.0) (2026-12-06)


### Features

* **lang:** add Java and Kotlin (JUnit 5 - Maven / Gradle) support ([#65](https://github.com/mehmetakifkucukkaya/diff2test/issues/65)) ([2a0a2a9](https://github.com/mehmetakifkucukkaya/diff2test/commit/2a0a2a93a93a7531e296241b4a256786c76c6400))


### Bug Fixes

* **flutter:** count verify() assertions, include Dart test helpers, and ignore empty LCOV ([#63](https://github.com/mehmetakifkucukkaya/diff2test/issues/63)) ([73e27c7](https://github.com/mehmetakifkucukkaya/diff2test/commit/73e27c798c98f857a058ac7c83dbac764b60bdfa))

## [0.6.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.5.0...v0.6.0) (2026-12-03)


### Features

* **quality:** add quality thresholds, surviving-mutant feedback, and PR gate warnings ([#62](https://github.com/mehmetakifkucukkaya/diff2test/issues/62)) ([8a7fa37](https://github.com/mehmetakifkucukkaya/diff2test/commit/8a7fa37cffba1b4f090fad7974f03f601da7f0fb))


### Bug Fixes

* **quality:** use target Python interpreter for coverage and add Go/TS coverage ([#61](https://github.com/mehmetakifkucukkaya/diff2test/issues/61)) ([66d1439](https://github.com/mehmetakifkucukkaya/diff2test/commit/66d1439d878ea5cc043547e9a9218e7d95b1ccf6))


### Documentation

* link live quality-checked demo PR and add DI service benchmark ([#59](https://github.com/mehmetakifkucukkaya/diff2test/issues/59)) ([a75dd24](https://github.com/mehmetakifkucukkaya/diff2test/commit/a75dd2435e8709fe66c68a2308055d995efd9d9e))

## [0.5.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.4.0...v0.5.0) (2026-12-03)


### Features

* **lang:** add PHP (PHPUnit / Pest) support ([#56](https://github.com/mehmetakifkucukkaya/diff2test/issues/56)) ([db86d99](https://github.com/mehmetakifkucukkaya/diff2test/commit/db86d99ff1062bbe74f63a2cc13403fd5a417561)), closes [#38](https://github.com/mehmetakifkucukkaya/diff2test/issues/38)
* **quality:** add opt-in --quality-check reporting for CLI and PR comments ([#57](https://github.com/mehmetakifkucukkaya/diff2test/issues/57)) ([6044e38](https://github.com/mehmetakifkucukkaya/diff2test/commit/6044e38fde894b1992716d56f5f0cb7ad690f48c))


### Bug Fixes

* **flutter:** inject pubspec package import URI into Dart test context ([#55](https://github.com/mehmetakifkucukkaya/diff2test/issues/55)) ([befcdfa](https://github.com/mehmetakifkucukkaya/diff2test/commit/befcdfa7a0aafc24451c33abd669124531556ee2))


### Documentation

* **benchmarks:** record live Python and Flutter results on deepseek-chat ([#54](https://github.com/mehmetakifkucukkaya/diff2test/issues/54)) ([a3a9e5a](https://github.com/mehmetakifkucukkaya/diff2test/commit/a3a9e5ad1955a73819395e74bc8d2484ac266cf2))
* **php:** document phpunit/pest profiles and exclude vendor/** ([#58](https://github.com/mehmetakifkucukkaya/diff2test/issues/58)) ([da5103b](https://github.com/mehmetakifkucukkaya/diff2test/commit/da5103b4a3552ad9ac3a6d2b3e7bea6fa9a351b0))
* sync rust-cargo built-in profile and v0.4.0 configuration docs ([#52](https://github.com/mehmetakifkucukkaya/diff2test/issues/52)) ([7364c0a](https://github.com/mehmetakifkucukkaya/diff2test/commit/7364c0ae8e1dd89cb1aac7e442fef08d4bdfa90c))

## [0.4.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.3.0...v0.4.0) (2026-12-03)


### Features

* **profiles:** add rust-cargo profile ([#46](https://github.com/mehmetakifkucukkaya/diff2test/issues/46)) ([0b199ac](https://github.com/mehmetakifkucukkaya/diff2test/commit/0b199ac551498e7d3f72d1c369cacf9e08457445)), closes [#26](https://github.com/mehmetakifkucukkaya/diff2test/issues/26)
* **quality:** add changed-line coverage, mutation testing, and Python/Flutter benchmark harness ([#51](https://github.com/mehmetakifkucukkaya/diff2test/issues/51)) ([f9cc6c1](https://github.com/mehmetakifkucukkaya/diff2test/commit/f9cc6c1fdd2c5fbde3468a2264f26acf433f4940))
* **symbols:** add optional tree-sitter symbol extraction with regex fallback ([#47](https://github.com/mehmetakifkucukkaya/diff2test/issues/47)) ([63a958e](https://github.com/mehmetakifkucukkaya/diff2test/commit/63a958ef190bfe6863de95a8d8b8b76e5a06f48d))


### Bug Fixes

* **context:** apply profile test_dir, test_file_pattern, and example_globs ([#50](https://github.com/mehmetakifkucukkaya/diff2test/issues/50)) ([52a8665](https://github.com/mehmetakifkucukkaya/diff2test/commit/52a8665320571250ca34f181ebdf06975ea4b638))
* **git:** preserve deletion-only diff hunks in filter, symbols, and prompts ([#49](https://github.com/mehmetakifkucukkaya/diff2test/issues/49)) ([81b92c1](https://github.com/mehmetakifkucukkaya/diff2test/commit/81b92c1a340f4986f683b556ec7322a38b00e965))
* **runner:** harden hollow-test, assertion-weakening, and changed-symbol guards ([#48](https://github.com/mehmetakifkucukkaya/diff2test/issues/48)) ([bd73c6e](https://github.com/mehmetakifkucukkaya/diff2test/commit/bd73c6eeb94a99ba0b43a6e2dfa23f00893201d7))


### Documentation

* sync README provider list and fallback_model with v0.3.0 ([#44](https://github.com/mehmetakifkucukkaya/diff2test/issues/44)) ([b2b7c5e](https://github.com/mehmetakifkucukkaya/diff2test/commit/b2b7c5e7403ff435e69bc878ee50d207a449394b))

## [0.3.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.2.0...v0.3.0) (2026-12-02)


### Features

* **llm:** add fallback_provider and fallback_model on rate limits ([#43](https://github.com/mehmetakifkucukkaya/diff2test/issues/43)) ([9076172](https://github.com/mehmetakifkucukkaya/diff2test/commit/90761723cec9f3d2601eb915a9ce75240c0f13d4))
* **llm:** add native anthropic client and openrouter, mistral, lmstudio presets ([#41](https://github.com/mehmetakifkucukkaya/diff2test/issues/41)) ([e4c9f02](https://github.com/mehmetakifkucukkaya/diff2test/commit/e4c9f02b48bd0ea8f02e6bcc262135cb48c4b1ae))

## [0.2.0](https://github.com/mehmetakifkucukkaya/diff2test/compare/v0.1.1...v0.2.0) (2026-12-02)


### Features

* **config:** auto-detect Vitest and Jest from package.json ([#34](https://github.com/mehmetakifkucukkaya/diff2test/issues/34)) ([dc9a7a4](https://github.com/mehmetakifkucukkaya/diff2test/commit/dc9a7a4f2bfd8251b7357e9fd9ba100f8c37462c))
* **profiles:** add built-in typescript-vitest and typescript-jest profiles ([#35](https://github.com/mehmetakifkucukkaya/diff2test/issues/35)) ([0cf9163](https://github.com/mehmetakifkucukkaya/diff2test/commit/0cf9163b9626eb5fe70cf1fcf096fd45efc53a6d))
* **profiles:** add Go testing profile ([#29](https://github.com/mehmetakifkucukkaya/diff2test/issues/29)) ([6a12800](https://github.com/mehmetakifkucukkaya/diff2test/commit/6a1280065fe16dc1d9f321ada97cc8e2f8aceffe))


### Bug Fixes

* **ci:** configure packages root in release-please-config.json ([#36](https://github.com/mehmetakifkucukkaya/diff2test/issues/36)) ([96a453b](https://github.com/mehmetakifkucukkaya/diff2test/commit/96a453b7eeb68c70a9c7700fb93893289a910a40))
* **ci:** fix Action Self-Test on push to main ([#33](https://github.com/mehmetakifkucukkaya/diff2test/issues/33)) ([bcf71f8](https://github.com/mehmetakifkucukkaya/diff2test/commit/bcf71f850d84fc64b9620b88151ae6e8f2d490ac))
* **git:** support non-ascii and quoted paths in git diff ([2cfca96](https://github.com/mehmetakifkucukkaya/diff2test/commit/2cfca966959421514c21923c6ca79cc8dc51fb7d))
* **llm:** use deepseek-chat as default deepseek model ([bf50d97](https://github.com/mehmetakifkucukkaya/diff2test/commit/bf50d97ece868ea3b5236b0a4f3e6d713cf80bbb))


### Documentation

* align profile schema, dart-flutter name, and provider list ([c6ad6b7](https://github.com/mehmetakifkucukkaya/diff2test/commit/c6ad6b73187e96fdd03781f48ee82375aa9e5a0d))
* clarify illustrative gif, demo repo link, and experimental frameworks ([a7f4dda](https://github.com/mehmetakifkucukkaya/diff2test/commit/a7f4ddadfb9c6b6f4a86d1f9cca5f7e405d9d5d0))
