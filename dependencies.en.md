[← CoachFlow](README.en.md) &nbsp; · &nbsp; [Русский](dependencies.md)

# Dependency reference

The project declares 25 application dependencies and 10 development dependencies. Each entry describes a use case or notes where only the declaration was confirmed.

[Accounts and data](#accounts-and-data) · [Import, media and model responses](#import-media-and-model-responses) · [Interface](#interface) · [Previews and limited use](#previews-and-limited-use) · [Development tools](#development-tools) · [500 transitive packages](#transitive-packages)

## Accounts and data

| Package | Use case |
| --- | --- |
| `next` | Dashboard routes and server operations, including calendar session creation. |
| `react` | UI state, such as selecting clients for an edit. |
| `react-dom` | Portal for the exercise picker above the builder. |
| `@supabase/ssr` | Cookie-backed session handling when the server loads a dashboard. |
| `@supabase/supabase-js` | Calls a PostgreSQL function when the client replies. |
| `jose` | Validates signed tokens during sign-in. |
| `date-fns` | Calculates calendar week boundaries and product dates. |
| `date-fns-tz` | Maps local midnight to a revenue reporting boundary. |

## Import, media and model responses

| Package | Use case |
| --- | --- |
| `xlsx` | Extracts workout rows from spreadsheets. |
| `mammoth` | Reads DOCX text for exercise parsing. |
| `unpdf` | Reads PDF text and object positions. Scans may require OCR. |
| `sharp` | Processes exercise images and cover thumbnails. |
| `jsonrepair` | Attempts to repair malformed model output. Values still need validation. |

## Interface

| Package | Use case |
| --- | --- |
| `react-swipeable` | Handles gestures in the calendar and image viewer. |
| `clsx` | Combines conditional classes, such as a selected state. |
| `tailwind-merge` | Resolves competing utility classes when overriding styles. |
| `lucide-react` | Action icons in the workout builder. |
| `@phosphor-icons/react` | Coach and client navigation icons. |

## Previews and limited use

| Package | Use case |
| --- | --- |
| `@tabler/icons-react` | Found in a design preview. Live use was not verified. |
| `framer-motion` | Animates expanding tabs in the navigation preview. |
| `usehooks-ts` | Detects clicks outside those preview tabs. |
| `ffmpeg-static` | Referenced in a compression module. Use in client uploads was not confirmed. |
| `class-variance-authority` | Supports styling variants. No direct import found in the application source. |
| `dompurify` | HTML sanitisation library. Direct use in the application was not confirmed. |
| `@types/dompurify` | Type package. Its presence does not establish HTML sanitisation. |

## Development tools

| Package | Use case |
| --- | --- |
| `typescript` | Checks result types, including invitation successes and failures. |
| `@types/node` | Types for server objects such as document buffers. |
| `@types/react` | Component props and selected-client state types. |
| `@types/react-dom` | Describes the portal call for a modal. |
| `tailwindcss` | Responsive dashboard styling. |
| `@tailwindcss/postcss` | Connects Tailwind processing to the CSS build. |
| `eslint` | Static checks, including unused variables. |
| `eslint-config-next` | Next.js rules, including image warnings. |
| `husky` | Local pre-commit type checking. |
| `vitest` | Tests that a repeated reply triggers no further coach notification. |

## Transitive packages

The dependency tree contains 500 additional distinct names. Each row gives the role and one path from a direct dependency. A package can appear in more than one chain. The operating system and architecture determine which platform build is selected. This inventory includes build and test tooling.

<details>
<summary><strong>@supabase/ssr</strong> · Server session (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `cookie` | Cookie parsing and serialisation | @supabase/ssr → cookie |

</details>

<details>
<summary><strong>@supabase/supabase-js</strong> · Data client (7)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@supabase/auth-js` | Authentication and sessions | @supabase/supabase-js → @supabase/auth-js |
| `@supabase/functions-js` | Server function client | @supabase/supabase-js → @supabase/functions-js |
| `@supabase/phoenix` | Phoenix JavaScript client for channel events | @supabase/supabase-js → @supabase/realtime-js → @supabase/phoenix |
| `@supabase/postgrest-js` | Data requests via PostgREST | @supabase/supabase-js → @supabase/postgrest-js |
| `@supabase/realtime-js` | Realtime subscriptions and messaging | @supabase/supabase-js → @supabase/realtime-js |
| `@supabase/storage-js` | Supabase Storage client | @supabase/supabase-js → @supabase/storage-js |
| `iceberg-js` | Apache Iceberg REST catalogue client | @supabase/supabase-js → @supabase/storage-js → iceberg-js |

</details>

<details>
<summary><strong>@tabler/icons-react</strong> · Preview icons (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@tabler/icons` | Base collection of SVG icons | @tabler/icons-react → @tabler/icons |

</details>

<details>
<summary><strong>@types/dompurify</strong> · Type declarations (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@types/trusted-types` | Trusted Types browser API declarations | @types/dompurify → @types/trusted-types |

</details>

<details>
<summary><strong>ffmpeg-static</strong> · Video tool setup (12)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@derhuerst/http-basic` | HTTP, proxy and header support at installation | ffmpeg-static → @derhuerst/http-basic |
| `agent-base` | HTTP, proxy and header support at installation | ffmpeg-static → https-proxy-agent → agent-base |
| `buffer-from` | Buffers and data streams | ffmpeg-static → @derhuerst/http-basic → concat-stream → buffer-from |
| `caseless` | HTTP, proxy and header support at installation | ffmpeg-static → @derhuerst/http-basic → caseless |
| `concat-stream` | Buffers and data streams | ffmpeg-static → @derhuerst/http-basic → concat-stream |
| `env-paths` | Platform-specific data, configuration and cache directories | ffmpeg-static → env-paths |
| `http-response-object` | HTTP, proxy and header support at installation | ffmpeg-static → @derhuerst/http-basic → http-response-object |
| `https-proxy-agent` | HTTP, proxy and header support at installation | ffmpeg-static → https-proxy-agent |
| `inherits` | JavaScript types, prototypes and runtime compatibility | ffmpeg-static → @derhuerst/http-basic → concat-stream → inherits |
| `parse-cache-control` | HTTP, proxy and header support at installation | ffmpeg-static → @derhuerst/http-basic → parse-cache-control |
| `progress` | Terminal progress bar | ffmpeg-static → progress |
| `typedarray` | Typed array polyfill for older browsers | ffmpeg-static → @derhuerst/http-basic → concat-stream → typedarray |

</details>

<details>
<summary><strong>framer-motion</strong> · Tab transitions (3)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `motion-dom` | DOM animation primitives | framer-motion → motion-dom |
| `motion-utils` | Motion animation utilities | framer-motion → motion-utils |
| `tslib` | Runtime helpers for transformed code | framer-motion → tslib |

</details>

<details>
<summary><strong>mammoth</strong> · DOCX import (24)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@xmldom/xmldom` | Reading or building XML inside a document | mammoth → @xmldom/xmldom |
| `argparse` | Parsing command-line arguments and options | mammoth → argparse |
| `base64-js` | Converts between byte arrays and Base64 | mammoth → base64-js |
| `bluebird` | Queues and asynchronous execution | mammoth → bluebird |
| `core-util-is` | JavaScript types, prototypes and runtime compatibility | mammoth → jszip → readable-stream → core-util-is |
| `dingbat-to-unicode` | Document byte and character decoding | mammoth → dingbat-to-unicode |
| `duck` | Matches values against expected patterns | mammoth → lop → duck |
| `immediate` | Queues and asynchronous execution | mammoth → jszip → lie → immediate |
| `isarray` | Value type and runtime feature detection | mammoth → jszip → readable-stream → isarray |
| `jszip` | Document container parsing and decompression | mammoth → jszip |
| `lie` | Queues and asynchronous execution | mammoth → jszip → lie |
| `lop` | Grammar-based text parsing | mammoth → lop |
| `option` | Option type for a potentially absent value | mammoth → lop → option |
| `pako` | Document container parsing and decompression | mammoth → jszip → pako |
| `path-is-absolute` | File discovery and path handling | mammoth → path-is-absolute |
| `process-nextick-args` | Queues and asynchronous execution | mammoth → jszip → readable-stream → process-nextick-args |
| `readable-stream` | Buffers and data streams | mammoth → jszip → readable-stream |
| `safe-buffer` | Node.js Buffer compatibility API | mammoth → jszip → readable-stream → safe-buffer |
| `setimmediate` | Queues and asynchronous execution | mammoth → jszip → setimmediate |
| `sprintf-js` | String formatting, comparison and processing | mammoth → argparse → sprintf-js |
| `string_decoder` | Document byte and character decoding | mammoth → jszip → readable-stream → string_decoder |
| `underscore` | Value and data structure transformations | mammoth → underscore |
| `util-deprecate` | Deprecation warnings | mammoth → jszip → readable-stream → util-deprecate |
| `xmlbuilder` | Reading or building XML inside a document | mammoth → xmlbuilder |

</details>

<details>
<summary><strong>next</strong> · Web application build (18)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@next/env` | Loads environment variables from .env files for Next.js | next → @next/env |
| `@next/swc-darwin-arm64` | Platform-specific SWC compiler | next → @next/swc-darwin-arm64 |
| `@next/swc-darwin-x64` | Platform-specific SWC compiler | next → @next/swc-darwin-x64 |
| `@next/swc-linux-arm64-gnu` | Platform-specific SWC compiler | next → @next/swc-linux-arm64-gnu |
| `@next/swc-linux-arm64-musl` | Platform-specific SWC compiler | next → @next/swc-linux-arm64-musl |
| `@next/swc-linux-x64-gnu` | Platform-specific SWC compiler | next → @next/swc-linux-x64-gnu |
| `@next/swc-linux-x64-musl` | Platform-specific SWC compiler | next → @next/swc-linux-x64-musl |
| `@next/swc-win32-arm64-msvc` | Platform-specific SWC compiler | next → @next/swc-win32-arm64-msvc |
| `@next/swc-win32-x64-msvc` | Platform-specific SWC compiler | next → @next/swc-win32-x64-msvc |
| `@swc/helpers` | Runtime helpers for transformed code | next → @swc/helpers |
| `baseline-browser-mapping` | Platform compatibility data | next → baseline-browser-mapping |
| `caniuse-lite` | Platform compatibility data | next → caniuse-lite |
| `client-only` | Marks client-only modules | next → styled-jsx → client-only |
| `nanoid` | Compact identifier generation | next → postcss → nanoid |
| `picocolors` | Formatting tool output | next → postcss → picocolors |
| `postcss` | Application stylesheet processing | next → postcss |
| `source-map-js` | Source maps between original and generated code | next → postcss → source-map-js |
| `styled-jsx` | Application stylesheet processing | next → styled-jsx |

</details>

<details>
<summary><strong>react-dom</strong> · Rendering the UI (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `scheduler` | React task scheduling | react-dom → scheduler |

</details>

<details>
<summary><strong>sharp</strong> · Image processing (30)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@emnapi/runtime` | WebAssembly module runtime support | sharp → @img/sharp-freebsd-wasm32 → @img/sharp-wasm32 → @emnapi/runtime |
| `@img/colour` | Colour conversion | sharp → @img/colour |
| `@img/sharp-darwin-arm64` | Platform or architecture specific Sharp module | sharp → @img/sharp-darwin-arm64 |
| `@img/sharp-darwin-x64` | Platform or architecture specific Sharp module | sharp → @img/sharp-darwin-x64 |
| `@img/sharp-freebsd-wasm32` | Platform or architecture specific Sharp module | sharp → @img/sharp-freebsd-wasm32 |
| `@img/sharp-libvips-darwin-arm64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-darwin-arm64 |
| `@img/sharp-libvips-darwin-x64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-darwin-x64 |
| `@img/sharp-libvips-linux-arm` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-arm |
| `@img/sharp-libvips-linux-arm64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-arm64 |
| `@img/sharp-libvips-linux-ppc64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-ppc64 |
| `@img/sharp-libvips-linux-riscv64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-riscv64 |
| `@img/sharp-libvips-linux-s390x` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-s390x |
| `@img/sharp-libvips-linux-x64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linux-x64 |
| `@img/sharp-libvips-linuxmusl-arm64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linuxmusl-arm64 |
| `@img/sharp-libvips-linuxmusl-x64` | Platform build of libvips for image processing | sharp → @img/sharp-libvips-linuxmusl-x64 |
| `@img/sharp-linux-arm` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-arm |
| `@img/sharp-linux-arm64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-arm64 |
| `@img/sharp-linux-ppc64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-ppc64 |
| `@img/sharp-linux-riscv64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-riscv64 |
| `@img/sharp-linux-s390x` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-s390x |
| `@img/sharp-linux-x64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linux-x64 |
| `@img/sharp-linuxmusl-arm64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linuxmusl-arm64 |
| `@img/sharp-linuxmusl-x64` | Platform or architecture specific Sharp module | sharp → @img/sharp-linuxmusl-x64 |
| `@img/sharp-wasm32` | Platform or architecture specific Sharp module | sharp → @img/sharp-freebsd-wasm32 → @img/sharp-wasm32 |
| `@img/sharp-webcontainers-wasm32` | Platform or architecture specific Sharp module | sharp → @img/sharp-webcontainers-wasm32 |
| `@img/sharp-win32-arm64` | Platform or architecture specific Sharp module | sharp → @img/sharp-win32-arm64 |
| `@img/sharp-win32-ia32` | Platform or architecture specific Sharp module | sharp → @img/sharp-win32-ia32 |
| `@img/sharp-win32-x64` | Platform or architecture specific Sharp module | sharp → @img/sharp-win32-x64 |
| `detect-libc` | Installation environment and version handling | sharp → detect-libc |
| `semver` | Installation environment and version handling | sharp → semver |

</details>

<details>
<summary><strong>usehooks-ts</strong> · Preview navigation (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `lodash.debounce` | Debounces rapidly repeated function calls | usehooks-ts → lodash.debounce |

</details>

<details>
<summary><strong>xlsx</strong> · Reading spreadsheets (8)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `adler-32` | File checksums | xlsx → adler-32 |
| `cfb` | Document container parsing and decompression | xlsx → cfb |
| `codepage` | Document byte and character decoding | xlsx → codepage |
| `crc-32` | File checksums | xlsx → crc-32 |
| `frac` | Approximates numeric values as fractions | xlsx → ssf → frac |
| `ssf` | Formats spreadsheet cell values | xlsx → ssf |
| `wmf` | Windows Metafile (WMF) parser | xlsx → wmf |
| `word` | Word processing document support | xlsx → word |

</details>

<details>
<summary><strong>@tailwindcss/postcss</strong> · Stylesheet build (38)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@alloc/quick-lru` | Caching and intermediate storage | @tailwindcss/postcss → @alloc/quick-lru |
| `@emnapi/core` | WebAssembly module runtime support | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @emnapi/core |
| `@emnapi/wasi-threads` | WebAssembly module runtime support | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @emnapi/wasi-threads |
| `@jridgewell/gen-mapping` | Generates source maps | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/gen-mapping |
| `@jridgewell/remapping` | Composes source maps across transformations | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping |
| `@jridgewell/resolve-uri` | Resolves relative URIs against a base | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/trace-mapping → @jridgewell/resolve-uri |
| `@jridgewell/trace-mapping` | Looks up original source locations | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/trace-mapping |
| `@napi-rs/wasm-runtime` | WebAssembly module runtime support | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @napi-rs/wasm-runtime |
| `@tailwindcss/node` | Node.js interface for the Tailwind compiler | @tailwindcss/postcss → @tailwindcss/node |
| `@tailwindcss/oxide` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide |
| `@tailwindcss/oxide-android-arm64` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-android-arm64 |
| `@tailwindcss/oxide-darwin-arm64` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-darwin-arm64 |
| `@tailwindcss/oxide-darwin-x64` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-darwin-x64 |
| `@tailwindcss/oxide-freebsd-x64` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-freebsd-x64 |
| `@tailwindcss/oxide-linux-arm-gnueabihf` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm-gnueabihf |
| `@tailwindcss/oxide-linux-arm64-gnu` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm64-gnu |
| `@tailwindcss/oxide-linux-arm64-musl` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm64-musl |
| `@tailwindcss/oxide-linux-x64-gnu` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-x64-gnu |
| `@tailwindcss/oxide-linux-x64-musl` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-x64-musl |
| `@tailwindcss/oxide-wasm32-wasi` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi |
| `@tailwindcss/oxide-win32-arm64-msvc` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-win32-arm64-msvc |
| `@tailwindcss/oxide-win32-x64-msvc` | Tailwind class discovery and platform builds | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-win32-x64-msvc |
| `@tybys/wasm-util` | WebAssembly module runtime support | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @tybys/wasm-util |
| `enhanced-resolve` | Import resolution and dependency loading | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve |
| `graceful-fs` | File discovery and path handling | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve → graceful-fs |
| `lightningcss` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss |
| `lightningcss-android-arm64` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-android-arm64 |
| `lightningcss-darwin-arm64` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-darwin-arm64 |
| `lightningcss-darwin-x64` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-darwin-x64 |
| `lightningcss-freebsd-x64` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-freebsd-x64 |
| `lightningcss-linux-arm-gnueabihf` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm-gnueabihf |
| `lightningcss-linux-arm64-gnu` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm64-gnu |
| `lightningcss-linux-arm64-musl` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm64-musl |
| `lightningcss-linux-x64-gnu` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-x64-gnu |
| `lightningcss-linux-x64-musl` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-x64-musl |
| `lightningcss-win32-arm64-msvc` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-win32-arm64-msvc |
| `lightningcss-win32-x64-msvc` | CSS transformation and platform builds | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-win32-x64-msvc |
| `tapable` | Plugin hooks | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve → tapable |

</details>

<details>
<summary><strong>@types/node</strong> · Server type checking (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `undici-types` | Undici HTTP client declarations | @types/node → undici-types |

</details>

<details>
<summary><strong>@types/react</strong> · UI type checking (1)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `csstype` | CSS property and value types | @types/react → csstype |

</details>

<details>
<summary><strong>eslint</strong> · Static analysis (83)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@eslint-community/eslint-utils` | Lint rules and source analysis | eslint → @eslint-community/eslint-utils |
| `@eslint-community/regexpp` | ECMAScript regular expression parser | eslint → @eslint-community/regexpp |
| `@eslint/config-array` | Lint rules and source analysis | eslint → @eslint/config-array |
| `@eslint/config-helpers` | Lint rules and source analysis | eslint → @eslint/config-helpers |
| `@eslint/core` | Lint rules and source analysis | eslint → @eslint/core |
| `@eslint/eslintrc` | Lint rules and source analysis | eslint → @eslint/eslintrc |
| `@eslint/js` | Lint rules and source analysis | eslint → @eslint/js |
| `@eslint/object-schema` | Defines and merges configuration schemas | eslint → @eslint/config-array → @eslint/object-schema |
| `@eslint/plugin-kit` | Lint rules and source analysis | eslint → @eslint/plugin-kit |
| `@humanfs/core` | File discovery and path handling | eslint → @humanfs/node → @humanfs/core |
| `@humanfs/node` | File discovery and path handling | eslint → @humanfs/node |
| `@humanfs/types` | File system type declarations | eslint → @humanfs/node → @humanfs/types |
| `@humanwhocodes/module-importer` | File, path and module lookup | eslint → @humanwhocodes/module-importer |
| `@humanwhocodes/retry` | Retries failed asynchronous operations | eslint → @humanwhocodes/retry |
| `@types/estree` | Type declarations for static checks | eslint → @types/estree |
| `@types/json-schema` | Type declarations for static checks | eslint → @eslint/core → @types/json-schema |
| `acorn` | Parsing and syntax tree traversal | eslint → espree → acorn |
| `acorn-jsx` | Parsing and syntax tree traversal | eslint → espree → acorn-jsx |
| `ajv` | Schemas and structural validation | eslint → ajv |
| `ansi-styles` | ANSI terminal styles | eslint → chalk → ansi-styles |
| `balanced-match` | Matches balanced delimiters in a string | eslint → minimatch → brace-expansion → balanced-match |
| `brace-expansion` | Expands brace expressions | eslint → minimatch → brace-expansion |
| `callsites` | Captures call sites from the stack | eslint → @eslint/eslintrc → import-fresh → parent-module → callsites |
| `chalk` | Formatting tool output | eslint → chalk |
| `color-convert` | Colour space conversion | eslint → chalk → ansi-styles → color-convert |
| `color-name` | Named colours and their RGB values | eslint → chalk → ansi-styles → color-convert → color-name |
| `concat-map` | Value and data structure transformations | eslint → minimatch → brace-expansion → concat-map |
| `cross-spawn` | Process execution and diagnostics | eslint → cross-spawn |
| `debug` | Namespaced debug messages | eslint → debug |
| `deep-is` | Value comparisons and name similarity | eslint → optionator → deep-is |
| `escape-string-regexp` | String formatting, comparison and processing | eslint → escape-string-regexp |
| `eslint-scope` | Lint rules and source analysis | eslint → eslint-scope |
| `eslint-visitor-keys` | Lint rules and source analysis | eslint → eslint-visitor-keys |
| `espree` | Parsing and syntax tree traversal | eslint → espree |
| `esquery` | Parsing and syntax tree traversal | eslint → esquery |
| `esrecurse` | Parsing and syntax tree traversal | eslint → eslint-scope → esrecurse |
| `estraverse` | Parsing and syntax tree traversal | eslint → eslint-scope → estraverse |
| `esutils` | Parsing and syntax tree traversal | eslint → esutils |
| `fast-deep-equal` | Value comparisons and name similarity | eslint → fast-deep-equal |
| `fast-json-stable-stringify` | Structured data parsing and serialisation | eslint → ajv → fast-json-stable-stringify |
| `fast-levenshtein` | Value comparisons and name similarity | eslint → optionator → fast-levenshtein |
| `file-entry-cache` | Caching and intermediate storage | eslint → file-entry-cache |
| `find-up` | File discovery and path handling | eslint → find-up |
| `flat-cache` | Caching and intermediate storage | eslint → file-entry-cache → flat-cache |
| `flatted` | Structured data parsing and serialisation | eslint → file-entry-cache → flat-cache → flatted |
| `glob-parent` | Matching file patterns | eslint → glob-parent |
| `has-flag` | Detects a flag in command-line arguments | eslint → chalk → supports-color → has-flag |
| `ignore` | Matching file patterns | eslint → ignore |
| `import-fresh` | Import resolution and dependency loading | eslint → @eslint/eslintrc → import-fresh |
| `imurmurhash` | Incremental MurmurHash3 computation | eslint → imurmurhash |
| `is-extglob` | Identifies extended glob patterns | eslint → is-glob → is-extglob |
| `is-glob` | Checks whether a string looks like a glob pattern | eslint → is-glob |
| `isexe` | Checks whether a file is executable | eslint → cross-spawn → which → isexe |
| `jiti` | Runtime JavaScript and TypeScript loading | eslint → jiti |
| `js-yaml` | Structured data parsing and serialisation | eslint → @eslint/eslintrc → js-yaml |
| `json-buffer` | Structured data parsing and serialisation | eslint → file-entry-cache → flat-cache → keyv → json-buffer |
| `json-schema-traverse` | Schemas and structural validation | eslint → ajv → json-schema-traverse |
| `json-stable-stringify-without-jsonify` | Structured data parsing and serialisation | eslint → json-stable-stringify-without-jsonify |
| `keyv` | Caching and intermediate storage | eslint → file-entry-cache → flat-cache → keyv |
| `levn` | Parsing typed configuration values | eslint → @eslint/plugin-kit → levn |
| `locate-path` | File discovery and path handling | eslint → find-up → locate-path |
| `lodash.merge` | Value and data structure transformations | eslint → lodash.merge |
| `minimatch` | Matching file patterns | eslint → minimatch |
| `ms` | Parses and formats durations in milliseconds | eslint → debug → ms |
| `natural-compare` | String formatting, comparison and processing | eslint → natural-compare |
| `optionator` | Parsing command-line arguments and options | eslint → optionator |
| `p-limit` | Queues and asynchronous execution | eslint → find-up → locate-path → p-locate → p-limit |
| `p-locate` | Queues and asynchronous execution | eslint → find-up → locate-path → p-locate |
| `parent-module` | Import resolution and dependency loading | eslint → @eslint/eslintrc → import-fresh → parent-module |
| `path-exists` | File discovery and path handling | eslint → find-up → path-exists |
| `path-key` | Identifies the system’s PATH variable key | eslint → cross-spawn → path-key |
| `prelude-ls` | Functional programming utilities | eslint → optionator → prelude-ls |
| `punycode` | URI and domain name processing | eslint → ajv → uri-js → punycode |
| `resolve-from` | Import resolution and dependency loading | eslint → @eslint/eslintrc → import-fresh → resolve-from |
| `shebang-command` | Process execution and diagnostics | eslint → cross-spawn → shebang-command |
| `shebang-regex` | Process execution and diagnostics | eslint → cross-spawn → shebang-command → shebang-regex |
| `strip-json-comments` | Structured data parsing and serialisation | eslint → @eslint/eslintrc → strip-json-comments |
| `supports-color` | Detects terminal colour support | eslint → chalk → supports-color |
| `type-check` | Schemas and structural validation | eslint → optionator → type-check |
| `uri-js` | URI and domain name processing | eslint → ajv → uri-js |
| `which` | Locates an executable in PATH | eslint → cross-spawn → which |
| `word-wrap` | Wraps text to a given width | eslint → optionator → word-wrap |
| `yocto-queue` | Queue, stream and execution management | eslint → find-up → locate-path → p-locate → p-limit → yocto-queue |

</details>

<details>
<summary><strong>eslint-config-next</strong> · Next.js lint checks (220)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@babel/code-frame` | Highlights source locations in error messages | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/code-frame |
| `@babel/compat-data` | Compatibility data for selecting Babel plugins | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → @babel/compat-data |
| `@babel/core` | Coordinates Babel transforms | eslint-config-next → eslint-plugin-react-hooks → @babel/core |
| `@babel/generator` | Generates source text from syntax trees | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/generator |
| `@babel/helper-compilation-targets` | Computes compilation targets | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets |
| `@babel/helper-globals` | JavaScript globals for Babel | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/traverse → @babel/helper-globals |
| `@babel/helper-module-imports` | JavaScript syntax processing and transforms | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-module-transforms → @babel/helper-module-imports |
| `@babel/helper-module-transforms` | JavaScript syntax processing and transforms | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-module-transforms |
| `@babel/helper-string-parser` | JavaScript syntax processing and transforms | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/types → @babel/helper-string-parser |
| `@babel/helper-validator-identifier` | Validates identifiers and keywords | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/code-frame → @babel/helper-validator-identifier |
| `@babel/helper-validator-option` | Validates Babel options | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → @babel/helper-validator-option |
| `@babel/helpers` | JavaScript syntax processing and transforms | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helpers |
| `@babel/parser` | Parses source into a syntax tree | eslint-config-next → eslint-plugin-react-hooks → @babel/parser |
| `@babel/template` | Builds syntax tree fragments from templates | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/template |
| `@babel/traverse` | Visits and transforms syntax tree nodes | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/traverse |
| `@babel/types` | Builds and checks syntax tree nodes | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/types |
| `@next/eslint-plugin-next` | Lint rules and source analysis | eslint-config-next → @next/eslint-plugin-next |
| `@nodelib/fs.scandir` | File discovery and path handling | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir |
| `@nodelib/fs.stat` | File discovery and path handling | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.stat |
| `@nodelib/fs.walk` | File discovery and path handling | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk |
| `@nolyfill/is-core-module` | File, path and module lookup | eslint-config-next → eslint-import-resolver-typescript → @nolyfill/is-core-module |
| `@rtsao/scc` | Finds strongly connected components in a graph | eslint-config-next → eslint-plugin-import → @rtsao/scc |
| `@types/json5` | Type declarations for static checks | eslint-config-next → eslint-plugin-import → tsconfig-paths → @types/json5 |
| `@typescript-eslint/eslint-plugin` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin |
| `@typescript-eslint/parser` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/parser |
| `@typescript-eslint/project-service` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree → @typescript-eslint/project-service |
| `@typescript-eslint/scope-manager` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/scope-manager |
| `@typescript-eslint/tsconfig-utils` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree → @typescript-eslint/tsconfig-utils |
| `@typescript-eslint/type-utils` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/type-utils |
| `@typescript-eslint/types` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/parser → @typescript-eslint/types |
| `@typescript-eslint/typescript-estree` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree |
| `@typescript-eslint/utils` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/utils |
| `@typescript-eslint/visitor-keys` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/visitor-keys |
| `@unrs/resolver-binding-android-arm-eabi` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-android-arm-eabi |
| `@unrs/resolver-binding-android-arm64` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-android-arm64 |
| `@unrs/resolver-binding-darwin-arm64` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-darwin-arm64 |
| `@unrs/resolver-binding-darwin-x64` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-darwin-x64 |
| `@unrs/resolver-binding-freebsd-x64` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-freebsd-x64 |
| `@unrs/resolver-binding-linux-arm-gnueabihf` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm-gnueabihf |
| `@unrs/resolver-binding-linux-arm-musleabihf` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm-musleabihf |
| `@unrs/resolver-binding-linux-arm64-gnu` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm64-gnu |
| `@unrs/resolver-binding-linux-arm64-musl` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm64-musl |
| `@unrs/resolver-binding-linux-ppc64-gnu` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-ppc64-gnu |
| `@unrs/resolver-binding-linux-riscv64-gnu` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-riscv64-gnu |
| `@unrs/resolver-binding-linux-riscv64-musl` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-riscv64-musl |
| `@unrs/resolver-binding-linux-s390x-gnu` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-s390x-gnu |
| `@unrs/resolver-binding-linux-x64-gnu` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-x64-gnu |
| `@unrs/resolver-binding-linux-x64-musl` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-x64-musl |
| `@unrs/resolver-binding-wasm32-wasi` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-wasm32-wasi |
| `@unrs/resolver-binding-win32-arm64-msvc` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-arm64-msvc |
| `@unrs/resolver-binding-win32-ia32-msvc` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-ia32-msvc |
| `@unrs/resolver-binding-win32-x64-msvc` | Platform binding for module resolution | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-x64-msvc |
| `aria-query` | Accessibility and JSX markup checks | eslint-config-next → eslint-plugin-jsx-a11y → aria-query |
| `array-buffer-byte-length` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → array-buffer-byte-length |
| `array-includes` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes |
| `array.prototype.findlast` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → array.prototype.findlast |
| `array.prototype.findlastindex` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array.prototype.findlastindex |
| `array.prototype.flat` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array.prototype.flat |
| `array.prototype.flatmap` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array.prototype.flatmap |
| `array.prototype.tosorted` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → array.prototype.tosorted |
| `arraybuffer.prototype.slice` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → arraybuffer.prototype.slice |
| `ast-types-flow` | Flow types for syntax tree nodes | eslint-config-next → eslint-plugin-jsx-a11y → ast-types-flow |
| `async-function` | JavaScript types, prototypes and runtime compatibility | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-async-function → async-function |
| `available-typed-arrays` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → available-typed-arrays |
| `axe-core` | Accessibility and JSX markup checks | eslint-config-next → eslint-plugin-jsx-a11y → axe-core |
| `axobject-query` | Accessibility and JSX markup checks | eslint-config-next → eslint-plugin-jsx-a11y → axobject-query |
| `braces` | Parses and expands braces in patterns | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces |
| `browserslist` | Platform compatibility data | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist |
| `call-bind` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → call-bind |
| `call-bind-apply-helpers` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → call-bind → call-bind-apply-helpers |
| `call-bound` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → call-bound |
| `damerau-levenshtein` | Value comparisons and name similarity | eslint-config-next → eslint-plugin-jsx-a11y → damerau-levenshtein |
| `data-view-buffer` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-buffer |
| `data-view-byte-length` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-byte-length |
| `data-view-byte-offset` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-byte-offset |
| `define-data-property` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → define-properties → define-data-property |
| `define-properties` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → define-properties |
| `doctrine` | JSDoc parsing | eslint-config-next → eslint-plugin-import → doctrine |
| `dunder-proto` | JavaScript types, prototypes and runtime compatibility | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-proto → dunder-proto |
| `electron-to-chromium` | Platform compatibility data | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → electron-to-chromium |
| `emoji-regex` | String formatting, comparison and processing | eslint-config-next → eslint-plugin-jsx-a11y → emoji-regex |
| `es-abstract` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract |
| `es-define-property` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → call-bind → es-define-property |
| `es-errors` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-import-resolver-node → resolve → es-errors |
| `es-iterator-helpers` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → es-iterator-helpers |
| `es-object-atoms` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-object-atoms |
| `es-set-tostringtag` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → es-iterator-helpers → es-set-tostringtag |
| `es-shim-unscopables` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array.prototype.findlastindex → es-shim-unscopables |
| `es-to-primitive` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive |
| `escalade` | File, path and module lookup | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → update-browserslist-db → escalade |
| `eslint-import-resolver-node` | Resolves imports using Node.js conventions | eslint-config-next → eslint-import-resolver-node |
| `eslint-import-resolver-typescript` | Resolves imports using TypeScript configuration | eslint-config-next → eslint-import-resolver-typescript |
| `eslint-module-utils` | Lint rules and source analysis | eslint-config-next → eslint-plugin-import → eslint-module-utils |
| `eslint-plugin-import` | Lint rules and source analysis | eslint-config-next → eslint-plugin-import |
| `eslint-plugin-jsx-a11y` | Static accessibility checks for JSX | eslint-config-next → eslint-plugin-jsx-a11y |
| `eslint-plugin-react` | Lint rules and source analysis | eslint-config-next → eslint-plugin-react |
| `eslint-plugin-react-hooks` | Lint rules for React Hooks | eslint-config-next → eslint-plugin-react-hooks |
| `fast-glob` | Matching file patterns | eslint-config-next → @next/eslint-plugin-next → fast-glob |
| `fastq` | Queues and asynchronous execution | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → fastq |
| `fill-range` | Generates ranges of numbers or letters | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range |
| `for-each` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-length → for-each |
| `function-bind` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → hasown → function-bind |
| `function.prototype.name` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → function.prototype.name |
| `functions-have-names` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → string.prototype.matchall → set-function-name → functions-have-names |
| `generator-function` | JavaScript types, prototypes and runtime compatibility | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-generator-function → generator-function |
| `gensync` | Runs generator-based functions synchronously or asynchronously | eslint-config-next → eslint-plugin-react-hooks → @babel/core → gensync |
| `get-intrinsic` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → get-intrinsic |
| `get-proto` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → get-proto |
| `get-symbol-description` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → get-symbol-description |
| `get-tsconfig` | TypeScript analysis and configuration | eslint-config-next → eslint-import-resolver-typescript → get-tsconfig |
| `globals` | Global identifiers for different JavaScript environments | eslint-config-next → globals |
| `globalthis` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → es-iterator-helpers → globalthis |
| `gopd` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → es-iterator-helpers → gopd |
| `has-bigints` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → has-bigints |
| `has-property-descriptors` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-property-descriptors |
| `has-proto` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-proto |
| `has-symbols` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-symbols |
| `has-tostringtag` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → is-string → has-tostringtag |
| `hasown` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → hasown |
| `hermes-estree` | ESTree definitions for Hermes | eslint-config-next → eslint-plugin-react-hooks → hermes-parser → hermes-estree |
| `hermes-parser` | JavaScript syntax processing and transforms | eslint-config-next → eslint-plugin-react-hooks → hermes-parser |
| `internal-slot` | JavaScript types, prototypes and runtime compatibility | eslint-config-next → eslint-plugin-react → es-iterator-helpers → internal-slot |
| `is-array-buffer` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-array-buffer |
| `is-async-function` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-async-function |
| `is-bigint` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-bigint |
| `is-boolean-object` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-boolean-object |
| `is-bun-module` | Checks for built-in Bun or supported Node.js modules | eslint-config-next → eslint-import-resolver-typescript → is-bun-module |
| `is-callable` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-callable |
| `is-core-module` | Checks for a Node.js built-in module | eslint-config-next → eslint-import-resolver-node → is-core-module |
| `is-data-view` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-data-view |
| `is-date-object` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive → is-date-object |
| `is-finalizationregistry` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-finalizationregistry |
| `is-generator-function` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-generator-function |
| `is-map` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-map |
| `is-negative-zero` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-negative-zero |
| `is-number` | Checks for a numeric value | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range → to-regex-range → is-number |
| `is-number-object` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-number-object |
| `is-regex` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-jsx-a11y → safe-regex-test → is-regex |
| `is-set` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-set |
| `is-shared-array-buffer` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-shared-array-buffer |
| `is-string` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → is-string |
| `is-symbol` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive → is-symbol |
| `is-typed-array` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-typed-array |
| `is-weakmap` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-weakmap |
| `is-weakref` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-weakref |
| `is-weakset` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-weakset |
| `iterator.prototype` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → es-iterator-helpers → iterator.prototype |
| `js-tokens` | Tokenises JavaScript sources | eslint-config-next → eslint-plugin-react → prop-types → loose-envify → js-tokens |
| `jsesc` | Escapes values for JavaScript literals | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/generator → jsesc |
| `json5` | Structured data parsing and serialisation | eslint-config-next → eslint-plugin-import → tsconfig-paths → json5 |
| `jsx-ast-utils` | Accessibility and JSX markup checks | eslint-config-next → eslint-plugin-jsx-a11y → jsx-ast-utils |
| `language-subtag-registry` | Language subtag registry | eslint-config-next → eslint-plugin-jsx-a11y → language-tags → language-subtag-registry |
| `language-tags` | Parses and validates language tags | eslint-config-next → eslint-plugin-jsx-a11y → language-tags |
| `loose-envify` | Environment detection and substitution | eslint-config-next → eslint-plugin-react → prop-types → loose-envify |
| `lru-cache` | Caching and intermediate storage | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → lru-cache |
| `math-intrinsics` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → math-intrinsics |
| `merge2` | Queue, stream and execution management | eslint-config-next → @next/eslint-plugin-next → fast-glob → merge2 |
| `micromatch` | Matching file patterns | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch |
| `minimist` | Parsing command-line arguments and options | eslint-config-next → eslint-plugin-import → tsconfig-paths → minimist |
| `napi-postinstall` | Installation environment and version handling | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → napi-postinstall |
| `node-exports-info` | Import resolution and dependency loading | eslint-config-next → eslint-import-resolver-node → resolve → node-exports-info |
| `node-releases` | Platform compatibility data | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → node-releases |
| `object-assign` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → prop-types → object-assign |
| `object-inspect` | Inspects JavaScript objects as text | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → object-inspect |
| `object-keys` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-import-resolver-node → resolve → object-keys |
| `object.assign` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-jsx-a11y → jsx-ast-utils → object.assign |
| `object.entries` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → object.entries |
| `object.fromentries` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → object.fromentries |
| `object.groupby` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → object.groupby |
| `object.values` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → object.values |
| `own-keys` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → own-keys |
| `path-parse` | File discovery and path handling | eslint-config-next → eslint-import-resolver-node → resolve → path-parse |
| `possible-typed-array-names` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → available-typed-arrays → possible-typed-array-names |
| `prop-types` | Runtime component property checks | eslint-config-next → eslint-plugin-react → prop-types |
| `queue-microtask` | Queues and asynchronous execution | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir → run-parallel → queue-microtask |
| `react-is` | Identifies React element types | eslint-config-next → eslint-plugin-react → prop-types → react-is |
| `reflect.getprototypeof` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof |
| `regexp.prototype.flags` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → string.prototype.matchall → regexp.prototype.flags |
| `resolve` | Import resolution and dependency loading | eslint-config-next → eslint-import-resolver-node → resolve |
| `resolve-pkg-maps` | Import resolution and dependency loading | eslint-config-next → eslint-import-resolver-typescript → get-tsconfig → resolve-pkg-maps |
| `reusify` | Object and function reuse | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → fastq → reusify |
| `run-parallel` | Queues and asynchronous execution | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir → run-parallel |
| `safe-array-concat` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → safe-array-concat |
| `safe-push-apply` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → safe-push-apply |
| `safe-regex-test` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-jsx-a11y → safe-regex-test |
| `set-function-length` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → call-bind → set-function-length |
| `set-function-name` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → string.prototype.matchall → set-function-name |
| `set-proto` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → set-proto |
| `side-channel` | Stores auxiliary keyed data separately from objects | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel |
| `side-channel-list` | List-backed association of keys and values | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-list |
| `side-channel-map` | Map-backed association of keys and values | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-map |
| `side-channel-weakmap` | WeakMap-backed association of objects and values | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-weakmap |
| `stable-hash` | Stable lookup key for a JavaScript value | eslint-config-next → eslint-import-resolver-typescript → stable-hash |
| `stop-iteration-iterator` | JavaScript types, prototypes and runtime compatibility | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → stop-iteration-iterator |
| `string.prototype.includes` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-jsx-a11y → string.prototype.includes |
| `string.prototype.matchall` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → string.prototype.matchall |
| `string.prototype.repeat` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-react → string.prototype.repeat |
| `string.prototype.trim` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → string.prototype.trim |
| `string.prototype.trimend` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → string.prototype.trimend |
| `string.prototype.trimstart` | JavaScript built-in compatibility helpers | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → string.prototype.trimstart |
| `strip-bom` | Removes a byte order mark from a string | eslint-config-next → eslint-plugin-import → tsconfig-paths → strip-bom |
| `supports-preserve-symlinks-flag` | Detects Node.js support for --preserve-symlinks | eslint-config-next → eslint-import-resolver-node → resolve → supports-preserve-symlinks-flag |
| `to-regex-range` | Builds a regular expression for a numeric range | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range → to-regex-range |
| `ts-api-utils` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → ts-api-utils |
| `tsconfig-paths` | TypeScript analysis and configuration | eslint-config-next → eslint-plugin-import → tsconfig-paths |
| `typed-array-buffer` | Retrieves a typed array’s backing buffer | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-buffer |
| `typed-array-byte-length` | Retrieves typed array byte length | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-length |
| `typed-array-byte-offset` | Retrieves the byte offset in a typed array buffer | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset |
| `typed-array-length` | Retrieves the number of typed array elements | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-length |
| `typescript-eslint` | TypeScript analysis and configuration | eslint-config-next → typescript-eslint |
| `unbox-primitive` | Extracts the primitive value from a wrapper object | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive |
| `unrs-resolver` | Import resolution and dependency loading | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver |
| `update-browserslist-db` | Platform compatibility data | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → update-browserslist-db |
| `which-boxed-primitive` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive |
| `which-builtin-type` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type |
| `which-collection` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection |
| `which-typed-array` | Value type and runtime feature detection | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → which-typed-array |
| `yallist` | Doubly linked list | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → lru-cache → yallist |
| `zod` | Schemas and structural validation | eslint-config-next → eslint-plugin-react-hooks → zod |
| `zod-validation-error` | Schemas and structural validation | eslint-config-next → eslint-plugin-react-hooks → zod-validation-error |

</details>

<details>
<summary><strong>vitest</strong> · Local tests (50)</summary>

| Package | Role | Path from direct package |
| --- | --- | --- |
| `@jridgewell/sourcemap-codec` | Encodes and decodes source map mappings | vitest → magic-string → @jridgewell/sourcemap-codec |
| `@oxc-project/types` | Type declarations for Oxc syntax tree nodes | vitest → vite → rolldown → @oxc-project/types |
| `@rolldown/binding-android-arm64` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-android-arm64 |
| `@rolldown/binding-darwin-arm64` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-darwin-arm64 |
| `@rolldown/binding-darwin-x64` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-darwin-x64 |
| `@rolldown/binding-freebsd-x64` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-freebsd-x64 |
| `@rolldown/binding-linux-arm-gnueabihf` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-arm-gnueabihf |
| `@rolldown/binding-linux-arm64-gnu` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-arm64-gnu |
| `@rolldown/binding-linux-arm64-musl` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-arm64-musl |
| `@rolldown/binding-linux-ppc64-gnu` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-ppc64-gnu |
| `@rolldown/binding-linux-s390x-gnu` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-s390x-gnu |
| `@rolldown/binding-linux-x64-gnu` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-x64-gnu |
| `@rolldown/binding-linux-x64-musl` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-linux-x64-musl |
| `@rolldown/binding-openharmony-arm64` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-openharmony-arm64 |
| `@rolldown/binding-wasm32-wasi` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-wasm32-wasi |
| `@rolldown/binding-win32-arm64-msvc` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-win32-arm64-msvc |
| `@rolldown/binding-win32-x64-msvc` | Native or Wasm binding for the Rolldown bundler | vitest → vite → rolldown → @rolldown/binding-win32-x64-msvc |
| `@rolldown/pluginutils` | Rolldown plugin development utilities | vitest → vite → rolldown → @rolldown/pluginutils |
| `@standard-schema/spec` | Schemas and structural validation | vitest → @vitest/expect → @standard-schema/spec |
| `@types/chai` | Type declarations for static checks | vitest → @vitest/expect → @types/chai |
| `@types/deep-eql` | Type declarations for static checks | vitest → @vitest/expect → @types/chai → @types/deep-eql |
| `@vitest/expect` | Test expectations and matchers | vitest → @vitest/expect |
| `@vitest/mocker` | Module mocking for tests | vitest → @vitest/mocker |
| `@vitest/pretty-format` | Human-readable formatting of values for tests | vitest → @vitest/pretty-format |
| `@vitest/runner` | Runs Vitest test suites | vitest → @vitest/runner |
| `@vitest/snapshot` | Stores and compares test snapshots | vitest → @vitest/snapshot |
| `@vitest/spy` | Spies on function calls and replaces implementations | vitest → @vitest/spy |
| `@vitest/utils` | Shared Vitest test utilities | vitest → @vitest/utils |
| `assertion-error` | Error type for failed assertions | vitest → @vitest/expect → @types/chai → assertion-error |
| `chai` | Assertion library | vitest → @vitest/expect → chai |
| `convert-source-map` | Converts source map formats | vitest → @vitest/utils → convert-source-map |
| `es-module-lexer` | Parsing and syntax tree traversal | vitest → es-module-lexer |
| `estree-walker` | Parsing and syntax tree traversal | vitest → @vitest/mocker → estree-walker |
| `expect-type` | TypeScript type assertions | vitest → expect-type |
| `fdir` | File discovery and path handling | vitest → tinyglobby → fdir |
| `fsevents` | Watches file system changes on macOS | vitest → vite → fsevents |
| `magic-string` | Edits strings while preserving source locations | vitest → magic-string |
| `obug` | JavaScript debug logging | vitest → obug |
| `pathe` | File, path and module lookup | vitest → pathe |
| `picomatch` | Matching file patterns | vitest → picomatch |
| `rolldown` | Module loading, transformation and bundling | vitest → vite → rolldown |
| `siginfo` | Invokes a callback on SIGINFO or SIGUSR1 | vitest → why-is-node-running → siginfo |
| `stackback` | Retrieves stack frames from errors | vitest → why-is-node-running → stackback |
| `std-env` | Environment detection and substitution | vitest → std-env |
| `tinybench` | Microbenchmarking short operations | vitest → tinybench |
| `tinyexec` | Process execution and diagnostics | vitest → tinyexec |
| `tinyglobby` | Matching file patterns | vitest → tinyglobby |
| `tinyrainbow` | Formatting tool output | vitest → tinyrainbow |
| `vite` | Module loading, transformation and bundling | vitest → vite |
| `why-is-node-running` | Identifies resources keeping Node.js alive | vitest → why-is-node-running |

</details>

[Back to CoachFlow](README.en.md)
