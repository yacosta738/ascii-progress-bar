## [1.8.5](https://github.com/yacosta738/ascii-progress-bar/compare/v1.8.4...v1.8.5) (2026-12-23)


### Bug Fixes

* **ci:** build package before release checks ([#130](https://github.com/yacosta738/ascii-progress-bar/issues/130)) ([1ffd9f1](https://github.com/yacosta738/ascii-progress-bar/commit/1ffd9f1aaedbb50ea338b66ada58fb921e95b8f3))

## [1.8.4](https://github.com/yacosta738/ascii-progress-bar/compare/v1.8.3...v1.8.4) (2026-10-30)


### Bug Fixes

* **ci:** update cleanup workflow to use gh cache and add pull request input ([a3796e8](https://github.com/yacosta738/ascii-progress-bar/commit/a3796e8abc8c0916925dbc7d8e81b3b6a064e41d))

## [1.8.3](https://github.com/yacosta738/ascii-progress-bar/compare/v1.8.2...v1.8.3) (2026-10-30)


### Bug Fixes

* **ci:** replace deprecated cache cleanup extension ([#114](https://github.com/yacosta738/ascii-progress-bar/issues/114)) ([7ac7a81](https://github.com/yacosta738/ascii-progress-bar/commit/7ac7a816116b4d853db3ba0213caeb1d09ca2da9))

## [1.8.2](https://github.com/yacosta738/ascii-progress-bar/compare/v1.8.1...v1.8.2) (2026-07-11)


### Bug Fixes

* **ci:** add --root flag to lychee for root-relative link resolution ([#87](https://github.com/yacosta738/ascii-progress-bar/issues/87)) ([9f3a55a](https://github.com/yacosta738/ascii-progress-bar/commit/9f3a55ad0de33112b82cb90385c2b439978ab4bf))

## [1.8.1](https://github.com/yacosta738/ascii-progress-bar/compare/v1.8.0...v1.8.1) (2026-05-20)


### Bug Fixes

* **ci:** disable cache in withastro/action to prevent post-cleanup error ([bf50544](https://github.com/yacosta738/ascii-progress-bar/commit/bf50544872cea11eae0f9bc05c228f307c5cf3cc))

# [1.8.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.7.0...v1.8.0) (2026-05-20)


### Bug Fixes

* **ci:** configure lychee to handle Starlight routing and npm 403 errors ([dad88ea](https://github.com/yacosta738/ascii-progress-bar/commit/dad88ea569f04e9760217114b9fa1fd62476d418))
* **ci:** configure npm authentication with .npmrc for semantic-release ([35f2e07](https://github.com/yacosta738/ascii-progress-bar/commit/35f2e078a70b8bf9bae95f093d4877921bc2445d))
* **ci:** remove node_modules cache to avoid conflict with Astro action ([3c07e9f](https://github.com/yacosta738/ascii-progress-bar/commit/3c07e9f0a734d239a4f32018ad01bbf01b010f7d))
* **ci:** update Node.js version and fix cache paths ([90bf37a](https://github.com/yacosta738/ascii-progress-bar/commit/90bf37ae985657bb942fa2107ff7644d7406f939))
* **ci:** use NPM_TOKEN instead of NODE_AUTH_TOKEN for semantic-release ([07b0ef0](https://github.com/yacosta738/ascii-progress-bar/commit/07b0ef0f90379eb144235d25fd11c3474fcc6105))
* resolve security vulnerabilities and workflow permissions ([21dba1b](https://github.com/yacosta738/ascii-progress-bar/commit/21dba1b5bd7564f2f10d5a4704910261b6013eae)), closes [#17](https://github.com/yacosta738/ascii-progress-bar/issues/17)
* update yaml dependency resolution to fix remaining vulnerability ([15507bc](https://github.com/yacosta738/ascii-progress-bar/commit/15507bc3301b348a0bf62b096d76c5c3d8d554a4))


### Features

* enhance AsciiProgressBar with a11y, performance, and length override ([#49](https://github.com/yacosta738/ascii-progress-bar/issues/49)) ([07c61ea](https://github.com/yacosta738/ascii-progress-bar/commit/07c61eaaf1d40ebc7264892d8c8fe691d31b1c7d))

# [1.7.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.6.0...v1.7.0) (2025-01-27)


### Features

* Add '@semantic-release/exec' package to pnpm-lock.yaml ([840bc13](https://github.com/yacosta738/ascii-progress-bar/commit/840bc13b513079d563be0458c368a6f0e5921ae5))
* Add check for STORE_PATH existence in GitHub Actions ([a156d29](https://github.com/yacosta738/ascii-progress-bar/commit/a156d2965351b149de7ba8e636802579aefc8ecf))
* Update GitHub Actions to install specific Node.js version and improve caching ([2460cfe](https://github.com/yacosta738/ascii-progress-bar/commit/2460cfe8237b1a16b02a45b5115592fab08e27d6))
* Update GitHub Actions workflow for automatic release with token generation ([418ecf1](https://github.com/yacosta738/ascii-progress-bar/commit/418ecf109390a68fbf119d7ed826564fe9f8a45d))
* Update GitHub Actions workflow to include fetch-depth and token for checkout step ([1140ada](https://github.com/yacosta738/ascii-progress-bar/commit/1140ada5202671ae65982187c55c454c09fb778d))

# [1.6.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.5.1...v1.6.0) (2025-01-26)


### Features

* Add show-progress attribute to control visibility of progress percentage ([#13](https://github.com/yacosta738/ascii-progress-bar/issues/13)) ([952a413](https://github.com/yacosta738/ascii-progress-bar/commit/952a4136b1a7b2c2bd4cbf22c42754a321b9e9a7))

## [1.5.1](https://github.com/yacosta738/ascii-progress-bar/compare/v1.5.0...v1.5.1) (2025-01-26)


### Bug Fixes

* Update README.md ([bc87443](https://github.com/yacosta738/ascii-progress-bar/commit/bc874434316f06139c6c3a84583087ae02b16245))

# [1.5.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.4.0...v1.5.0) (2025-01-21)


### Features

* Add GitHub Actions workflow for cleaning up caches of closed branches ([1ffb992](https://github.com/yacosta738/ascii-progress-bar/commit/1ffb992deffb563891b35534da6b949f9e011cc6))

# [1.4.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.3.0...v1.4.0) (2025-01-21)


### Features

* Update circle characters in progress bar renderer and documentation ([fb3e1cd](https://github.com/yacosta738/ascii-progress-bar/commit/fb3e1cdd28e6f5b245c0ebbdaa483aa595f11d55))

# [1.3.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.2.0...v1.3.0) (2025-01-20)


### Features

* Add internationalization support with new i18n examples and update content configuration ([9cf4723](https://github.com/yacosta738/ascii-progress-bar/commit/9cf4723982828ede700d6226099dffcf1facdf7b))

# [1.2.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.1.0...v1.2.0) (2025-01-20)


### Features

* Add pnpm caching to deploy workflow for improved performance ([3deb106](https://github.com/yacosta738/ascii-progress-bar/commit/3deb106bb55eea809f3765e690eef1e4ef4812d6))

# [1.1.0](https://github.com/yacosta738/ascii-progress-bar/compare/v1.0.0...v1.1.0) (2025-01-20)


### Bug Fixes

* Update Biome setup actions and improve linting commands ([82e4bdf](https://github.com/yacosta738/ascii-progress-bar/commit/82e4bdf6eeef2989f6d5e042021cd4ec388a6f62))


### Features

* Add Biome configuration files and update package scripts ([f7c2f48](https://github.com/yacosta738/ascii-progress-bar/commit/f7c2f48afecf1e8e7eb5b37e7086d8e346e24e11))
* Add biome to project ([dc88313](https://github.com/yacosta738/ascii-progress-bar/commit/dc8831379ad4c1431bfde6978b7b9a2fdd324289))

# 1.0.0 (2025-01-20)


### Bug Fixes

* Update documentation link for ASCII progress bar examples ([15d2301](https://github.com/yacosta738/ascii-progress-bar/commit/15d230190c1e26269e9a5774e9c48a780e595270))


### Features

* Add ASCII Progress Bar package and installation guide ([bf64a47](https://github.com/yacosta738/ascii-progress-bar/commit/bf64a4786ae5c424580e3b54960d9f4e98aafa07))
* Add customization examples and enhance package configuration for ASCII Progress Bar ([799ccb0](https://github.com/yacosta738/ascii-progress-bar/commit/799ccb0bc7b37d7a40ff48f569759a07b670dca6))
* Add examples and update package configuration for ASCII Progress Bar ([b3c9de5](https://github.com/yacosta738/ascii-progress-bar/commit/b3c9de582baef65af715f67f5addb37f8d5c93a3))
* Add GitHub Actions workflows for documentation deployment and package publishing ([93485a0](https://github.com/yacosta738/ascii-progress-bar/commit/93485a0d04ead826b84f443a4b41d0cc89e9472d))
* Add link checker workflow to validate and report broken links ([5a8488c](https://github.com/yacosta738/ascii-progress-bar/commit/5a8488c1c5d664d53e9e0665bfe08ce244893761))
* Add passthrough image service configuration in astro.config.mjs ([527c942](https://github.com/yacosta738/ascii-progress-bar/commit/527c942280843eda5e502e72a63828b0e36e82bb))
* Add PNPM setup and test execution to GitHub workflows ([513d520](https://github.com/yacosta738/ascii-progress-bar/commit/513d5205380d9783128699426d0b053de2b5d6f5))
* Add pull request workflow for validation, testing, and documentation build ([d8c600d](https://github.com/yacosta738/ascii-progress-bar/commit/d8c600d5d550b812e05c9bd83e36f7497e90deff))
* Add semantic release dependencies to ascii-progress-bar package ([8383556](https://github.com/yacosta738/ascii-progress-bar/commit/8383556e5577ae22e932f531ed90605a4378c261))
* Add site configuration for GitHub Pages in astro.config.mjs ([cf0bb74](https://github.com/yacosta738/ascii-progress-bar/commit/cf0bb74b7f5327f7cd89118495ac23c4766fcb27))
* Add type checking step to workflows and update type imports ([c421d64](https://github.com/yacosta738/ascii-progress-bar/commit/c421d6473a59e191f8bbc24cf9c7f6dc7c478704))
* Add Vitest configuration and tests for AsciiProgressBar component ([10273ed](https://github.com/yacosta738/ascii-progress-bar/commit/10273edae86222c50b964fe7c9cad1ea53eced0e))
* Enhance README with detailed documentation, quick start guide, and project structure overview ([3114cb9](https://github.com/yacosta738/ascii-progress-bar/commit/3114cb92ff6b938f60a18f847b6f1e0563b12cb4))
* Implement semantic release for automated package publishing ([6ec3cc3](https://github.com/yacosta738/ascii-progress-bar/commit/6ec3cc3a1e7febf77954136701bfbe1c6783aecd))
* Refactor preinstall script in package.json for improved package build process ([c1b130d](https://github.com/yacosta738/ascii-progress-bar/commit/c1b130d212a6274187011e07b04ad5811fe29341))
* Set base configuration for ASCII progress bar in astro.config.mjs ([1242deb](https://github.com/yacosta738/ascii-progress-bar/commit/1242deb615fed869885b07eb9f944ab45ccdf4aa))
* Simplify preinstall script in package.json by removing sharp installation ([531543d](https://github.com/yacosta738/ascii-progress-bar/commit/531543d4eb0ef7f9064efeeac6e4aacfe2bb3ce9))
* Update build script in package.json to include Astro build process ([73d7ea4](https://github.com/yacosta738/ascii-progress-bar/commit/73d7ea441922efbc5c1fc69a943c8a05a1d7cf66))
* Update favicon.svg to include dark mode support and improve styling ([c89037f](https://github.com/yacosta738/ascii-progress-bar/commit/c89037f37c96a848d7db528327d2a769be52f790))
* Update GitHub Actions workflow for improved documentation deployment process ([67a19c9](https://github.com/yacosta738/ascii-progress-bar/commit/67a19c9608d24498dd6ff7e329e8d509837ac5db))
* Update package versions and add semantic release configuration for ASCII progress bar ([da150ce](https://github.com/yacosta738/ascii-progress-bar/commit/da150ced4c44e1a92de047926059bcde6b7dc745))
* Update PNPM version to 10.0.0 in workflow files ([32c03a1](https://github.com/yacosta738/ascii-progress-bar/commit/32c03a13c0b3db251a9f21b7d9628a4597ada7d5))
* Update preinstall and build scripts in package.json for improved package handling ([43b5455](https://github.com/yacosta738/ascii-progress-bar/commit/43b54553e57eeff7b21366514f4d8b26ce95c2e8))
* Update README and documentation links for ASCII Progress Bar examples ([7f23d21](https://github.com/yacosta738/ascii-progress-bar/commit/7f23d2130f4d9b93ba0b42379481c9df76d8f145))
* Update README and package scripts for improved build process and clarity ([5faac42](https://github.com/yacosta738/ascii-progress-bar/commit/5faac42789cf5b0daf36bbfb61279218b21bb5d1))
* Update site configuration and example links for ASCII progress bar ([d386167](https://github.com/yacosta738/ascii-progress-bar/commit/d386167ddfa7d0a98f1f2a5fd872bff968f05a59))
