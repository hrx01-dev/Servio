# 🛡️ Repository Security Audit Report

**Timestamp:** 2026-12-01T22:43:09.503Z  
**Overall Status:** ❌ **FAIL**  

## 📊 Executive Summary

| Category | Critical | High | Moderate | Low | Total |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Dependencies (npm audit)** | 3 | 25 | 24 | 1 | 53 |
| **Secret Scanning** | 0 | 0 | 0 | 0 | 0 |
| **Static Code Analysis (SAST)** | 0 | 0 | 0 | 7 | 7 |
| **Configuration Checks** | 0 | 0 | 0 | 0 | 0 |

---

## 📦 1. Dependency Vulnerabilities

Found **53** vulnerabilities in dependencies.

| Package | Severity | Via / Advisory | Fix Available |
| :--- | :---: | :--- | :---: |
| `@fastify/busboy` | **HIGH** | @fastify/busboy vulnerable to Denial of Service via oversized multipart boundary, @fastify/busboy vulnerable to Denial of Service via prototype-named multipart part header, @fastify/busboy vulnerable to CRLF injection via multipart Content-Disposition filename and name | ✅ Yes |
| `@firebase/firestore` | **HIGH** | @grpc/grpc-js | ✅ Yes |
| `@firebase/firestore-compat` | **HIGH** | @firebase/firestore | ✅ Yes |
| `@google-cloud/storage` | **MODERATE** | retry-request, teeny-request | ✅ Yes |
| `@grpc/grpc-js` | **HIGH** | @grpc/grpc-js: In certain configurations, getAuthContext can return unauthorized certificates as though they were authorized, @grpc/grpc-js: In certain configurations, getAuthContext can return unauthorized certificates as though they were authorized, @grpc/grpc-js: The server transmits some error messages thrown by method handlers to the client in status messages, @grpc/grpc-js: The server transmits some error messages thrown by method handlers to the client in status messages | ✅ Yes |
| `@typescript-eslint/eslint-plugin` | **MODERATE** | @typescript-eslint/type-utils, @typescript-eslint/utils | ✅ Yes |
| `@typescript-eslint/parser` | **MODERATE** | @typescript-eslint/typescript-estree | ✅ Yes |
| `@typescript-eslint/type-utils` | **MODERATE** | @typescript-eslint/typescript-estree, @typescript-eslint/utils | ✅ Yes |
| `@typescript-eslint/typescript-estree` | **MODERATE** | minimatch | ✅ Yes |
| `@typescript-eslint/utils` | **MODERATE** | @typescript-eslint/typescript-estree | ✅ Yes |
| `@vercel/build-utils` | **HIGH** | @vercel/python-analysis | ✅ Yes |
| `@vercel/node` | **HIGH** | @vercel/build-utils, @vercel/static-config, path-to-regexp, undici | ✅ Yes |
| `@vercel/python-analysis` | **HIGH** | js-yaml, minimatch, smol-toml, zod | ✅ Yes |
| `@vercel/static-config` | **MODERATE** | ajv | ✅ Yes |
| `@vitest/coverage-v8` | **MODERATE** | vitest | ✅ Yes |
| `@vitest/mocker` | **MODERATE** | Vitest: Path Traversal / Arbitrary File Read via @vitest/mocker Redirect Mock, Vitest: Code injection via unauthenticated manual mock registration | ✅ Yes |
| `ajv` | **MODERATE** | ajv has ReDoS when using `$data` option | ✅ Yes |
| `axios` | **HIGH** | Axios: Prototype pollution gadget in fetch adapter can alter outbound requests, Axios: Prototype-Pollution Gadget in the Default Instance Allows Inherited Object.prototype.method to Override HTTP Method, Axios: ReDoS in fromDataURI data: URL parser freezes the Node event loop (DoS), Axios: ReDoS (O(N²)) in shouldBypassProxy host normalization, reachable via untrusted redirect Location, Axios: Prototype Pollution Gadget in axios toFormData Options, Axios: HTTP/2 adapter bypasses configured DNS lookup and proxy controls, Axios: Denial of Service via Unhandled 'error' Event in HTTP/2 ClientHttp2Session Initialization, Axios: Header Injection via Inherited headers After Minimal Interceptor, Axios: Fetch Adapter Header Injection via Inherited FormData getHeaders, Axios: Node HTTP adapter prototype-pollution gadget allows request socket hijack via inherited createConnection, Axios: CIDR-form NO_PROXY entries are ignored, causing proxy exclusion bypass for internal IP ranges, Axios: maxRedirects: 0 is not enforced by the fetch adapter, allowing redirect-based SSRF | ✅ Yes |
| `baseline-browser-mapping` | **MODERATE** | baseline-browser-mapping process termination on invalid input causes denial of service | ✅ Yes |
| `brace-expansion` | **HIGH** | brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups, brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups, brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups, brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash, brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash, brace-expansion: DoS via unbounded expansion length causing an out-of-memory process crash, brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation, brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation, brace-expansion: DoS via unbounded intermediate arrays, bypassing the CVE-2026-14257 mitigation, brace-expansion: Quadratic-time expansion of the `{a},b}` rewrite causes CPU denial of service, brace-expansion: Quadratic-time expansion of the `{a},b}` rewrite causes CPU denial of service, brace-expansion: Quadratic-time expansion of the `{a},b}` rewrite causes CPU denial of service, brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion, brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion, brace-expansion: DoS via uncontrolled recursion on nested brace groups causing stack exhaustion, brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion, brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion, brace-expansion: DoS via uncontrolled recursion in parseCommaParts causing stack exhaustion | ✅ Yes |
| `browserslist` | **HIGH** | Browserslist: Unbounded memory growth (no cache eviction) via distinct query results, leading to eventual OOM, Browserslist: Uncaught crash / prototype write via untrusted browserslist-stats.json custom stats (normalizeStats) | ✅ Yes |
| `cross-spawn` | **CRITICAL** | cross-spawn: Command injection on Windows when spawning batch files | ✅ Yes |
| `fast-xml-parser` | **HIGH** | fast-xml-parser: Repeated DOCTYPE declarations reset entity expansion limits, fast-xml-parser: Quadratic CPU consumption scanning unterminated stop-node tags | ✅ Yes |
| `fflate` | **MODERATE** | fflate unzipSync can enter an infinite loop when parsing malformed ZIP64 archives | ✅ Yes |
| `firebase` | **HIGH** | @firebase/firestore, @firebase/firestore-compat | ✅ Yes |
| `firebase-admin` | **MODERATE** | @google-cloud/storage | ✅ Yes |
| `follow-redirects` | **HIGH** | follow-redirects array-form headers bypass cross-origin credential stripping, follow-redirects sensitiveHeaders regex escaping can expose credential headers, follow-redirects: Cross-realm sensitiveHeaders arrays are discarded and custom credentials can follow redirects | ✅ Yes |
| `gaxios` | **MODERATE** | uuid | ✅ Yes |
| `glob` | **MODERATE** | Glob: AbortSignal cancellation bypass allows post-timeout filesystem traversal, Glob : `ignore` patterns lack the braceExpandMax limit applied to `pattern`, minimatch | ✅ Yes |
| `google-gax` | **MODERATE** | rimraf | ✅ Yes |
| `js-yaml` | **HIGH** | JS-YAML: Quadratic-complexity DoS in merge key handling via repeated aliases, js-yaml: YAML merge-key chains can force quadratic CPU consumption, JS-YAML: Quadratic CPU consumption in !!omap resolution (3.x and 4.x) — CVE-2026-59870 fix not backported, js-yaml: maxTotalMergeKeys does not limit CPU use for empty merge sources | ✅ Yes |
| `minimatch` | **HIGH** | minimatch has a ReDoS via repeated wildcards with non-matching literal in pattern, minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments, minimatch ReDoS: nested *() extglobs generate catastrophically backtracking regular expressions, minimatch has potential denial of service via globparts amplification, minimatch: minimatch.escape() output matches more or less than the literal input | ✅ Yes |
| `nanoid` | **HIGH** | nanoid: non-secure generators can loop indefinitely with negative size, nanoid: custom generators can loop indefinitely when size is zero | ✅ Yes |
| `path-to-regexp` | **HIGH** | path-to-regexp outputs backtracking regular expressions | ✅ Yes |
| `postcss` | **HIGH** | PostCSS: incomplete fix of GHSA-6g55-p6wh-862q — attacker-controlled sourceMappingURL reads arbitrary .map files when `from` is unset, PostCSS: Path Traversal in Previous Source Map Auto-Loading (sourceMappingURL) leads to Arbitrary .map File Disclosure | ✅ Yes |
| `protobufjs` | **MODERATE** | protobufjs: Denial of Service via infinite loop in .proto option parsing | ✅ Yes |
| `react-router` | **HIGH** | React Router: Open redirect via backslash in <Link> and useNavigate (CVE-2025-68470 bypass), React Router: Arbitrary Constructor Injection via deserializeErrors() in React Router SSR Hydration, React Router: Open redirect via tab character in redirect() paths — bypass of the CVE-2026-53669 / CVE-2026-40181 normalization, React Router: Polynomial-time ReDoS in matchPath and matchRoutes trailing-slash handling | ✅ Yes |
| `react-router-dom` | **MODERATE** | React Router: Open redirect leading to XSS, react-router | ✅ Yes |
| `retry-request` | **MODERATE** | teeny-request | ✅ Yes |
| `rimraf` | **MODERATE** | glob | ✅ Yes |
| `sharp` | **HIGH** | sharp: Vulnerabilities in libheif: GHSA-g89c-p67h-r497 and GHSA-2jg2-4ch7-h545, sharp : Vulnerability in librsvg dependency CVE-2026-96889 | ✅ Yes |
| `smol-toml` | **HIGH** | smol-toml: Denial of Service via TOML documents containing thousands of consecutive commented lines, smol-toml: Denial of Service via malformed TOML documents, smol-toml: Quadratic-time parse() from parseKey rescanning to end of document on each key line | ✅ Yes |
| `source-map-js` | **HIGH** | source-map-js allows event-loop denial of service through indexed source-map section offsets | ✅ Yes |
| `tar` | **CRITICAL** | node-tar: Process crash via PAX numeric path type confusion, node-tar: Decompression/parse DoS via unlimited input, node-tar: Negative tar entry size causes infinite loop in archive replace, node-tar: Uncaught Exception DoS via NUL byte in PAX path/linkpath records, node-tar: Uncontrolled recursion in mapHas/filesFilter allows uncatchable stack-overflow DoS via crafted long-path tar with member selection | ✅ Yes |
| `teeny-request` | **MODERATE** | uuid | ✅ Yes |
| `typescript-eslint` | **MODERATE** | @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @typescript-eslint/typescript-estree, @typescript-eslint/utils | ✅ Yes |
| `undici` | **HIGH** | @fastify/busboy, Use of Insufficiently Random Values in undici, Undici has an unbounded decompression chain in HTTP responses on Node.js Fetch API via Content-Encoding leads to resource exhaustion, undici Denial of Service attack via bad certificate data, Undici has an HTTP Request/Response Smuggling issue, Undici has Unbounded Memory Consumption in WebSocket permessage-deflate Decompression, Undici has Unhandled Exception in WebSocket Client Due to Invalid server_max_window_bits Validation, Undici has CRLF Injection in undici via `upgrade` option, undici vulnerable to HTTP header injection via Set-Cookie percent-decoding, undici vulnerable to Set-Cookie SameSite attribute downgrade via permissive substring matching, undici vulnerable to downstream response desynchronization via retry interceptor, undici vulnerable to downstream response desynchronization via retry interceptor, undici vulnerable to cross-user information disclosure and parse-time crash via degenerate private cache directives, undici vulnerable to CRLF Injection via blob-like body 'type' property, undici vulnerable to CRLF Injection via blob-like body 'type' property, undici vulnerable to cross-user information disclosure via whitespace around equals in Cache-Control directives, undici vulnerable to cookie attribute injection via unsanitized domain and unparsed setCookie fields, undici vulnerable to cookie attribute injection via unsanitized domain and unparsed setCookie fields, undici vulnerable to HTTP response queue poisoning via keep-alive socket reuse, undici vulnerable to Denial of Service via unhandled error in WebSocket permessage-deflate decompression, undici vulnerable to Denial of Service via orphaned RetryHandler response body, undici vulnerable to downstream response splitting via retry interceptor, undici vulnerable to downstream response splitting via retry interceptor, undici vulnerable to Denial of Service via unrequested WebSocket subprotocol, undici vulnerable to Denial of Service via unbounded decompression of compressed responses, undici vulnerable to cross-user cookie disclosure via Set-Cookie caching in shared caches, undici vulnerable to response truncation via oversized chunked responses in the dump interceptor, undici vulnerable to TLS certificate validation bypass via dropped connect options in BalancedPool, undici vulnerable to caching and replay of unsafe HTTP method responses, undici vulnerable to Denial of Service via WebSocketStream unclean close, undici vulnerable to Denial of Service via unbounded memory in the EventSource parser, undici vulnerable to Subresource Integrity bypass via non-lowercase algorithm tokens, undici vulnerable to Denial of Service via unhandled error on excessive content-encodings, undici vulnerable to cache poisoning and cross-user disclosure via cross-origin redirects, undici vulnerable to TLS certificate validation bypass via dropped tls options in Agent, undici vulnerable to TLS certificate validation bypass via dropped tls options in Agent, undici vulnerable to Denial of Service via TLS 1.2 certificate-changing renegotiation, undici vulnerable to Denial of Service via TLS 1.2 certificate-changing renegotiation, undici WebSocket client vulnerable to Denial of Service via unbounded automatic PONG buffering, undici WebSocket client vulnerable to Denial of Service via unbounded automatic PONG buffering, undici vulnerable to Denial of Service via unhandled exception in the decompress interceptor, undici WebSocket client vulnerable to denial of service via fragment count bypass | ✅ Yes |
| `uuid` | **MODERATE** | uuid: Missing buffer bounds check in v3/v5/v6 when buf is provided | ✅ Yes |
| `vite` | **HIGH** | Vite middleware may serve files starting with the same name with the public directory, Vite's `server.fs` settings were not applied to HTML files, vite allows server.fs.deny bypass via backslash on Windows, Vite Vulnerable to Path Traversal in Optimized Deps `.map` Handling, Vite Vulnerable to Arbitrary File Read via Vite Dev Server WebSocket, launch-editor: NTLMv2 hash disclosure via UNC path handling on Windows, launch-editor: escapeCmdArgs() omits % escaping on Windows, launch-editor: Editor CLI flag misinterpretation causing arbitrary command execution for some editors, launch-editor: `fs.existsSync()` existence check can be bypassed on Windows, Vite: Cross origin script execution through Vite custom middleware, Vite: Files outside `server.fs.allow` could be served when project paths match system paths on non-Windows machine, vite: `server.fs.deny` bypass on Windows alternate paths | ✅ Yes |
| `vitest` | **MODERATE** | @vitest/coverage-v8, @vitest/mocker, Vitest: Path Traversal / Arbitrary File Read via @vitest/mocker Redirect Mock | ✅ Yes |
| `websocket-driver` | **CRITICAL** | websocket-driver: Denial of service triggered by malformed Sec-WebSocket-Key1 header, websocket-driver: Message corruption and denial of service triggered by crafted client message, websocket-driver: Denial of service triggered by client sending a single pong frame, websocket-driver: Memory exhaustion triggered by buffering of zero-length fragmented frames, websocket-driver: Memory exhaustion triggered by buffering of data received after socket is closed | ✅ Yes |
| `zod` | **HIGH** | Zod can exhaust memory while validating oversized constrained collections | ✅ Yes |

## 🔑 2. Secret & Credential Scanning

✅ No exposed secrets or hardcoded credentials detected.

## 🔬 3. Static Code Analysis (SAST)

Found **7** code pattern notices:

| File | Line | Pattern | Severity | Description |
| :--- | :---: | :--- | :---: | :--- |
| [scripts/generate-icons.mjs](file:///scripts/generate-icons.mjs#L184) | 184 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/Aurora.tsx](file:///src/app/components/Aurora.tsx#L10) | 10 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/Portfolio.tsx](file:///src/app/components/Portfolio.tsx#L248) | 248 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/Pricing.tsx](file:///src/app/components/Pricing.tsx#L232) | 232 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/Services.tsx](file:///src/app/components/Services.tsx#L24) | 24 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/SplashScreen.tsx](file:///src/app/components/SplashScreen.tsx#L28) | 28 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |
| [src/app/components/WhyChoose.tsx](file:///src/app/components/WhyChoose.tsx#L29) | 29 | **Insecure HTTP URL** | LOW | Insecure HTTP endpoint detected; prefer HTTPS for external network calls. |

## ⚙️ 4. Configuration Checks

✅ All security configurations passed checks.

---
*Generated automatically by Servio Security Automation.* 
