# ColdBox Skills

> AI agent skills for [ColdBox](https://www.coldbox.org/) and the surrounding Ortus ecosystem, including TestBox, WireBox, CacheBox, LogBox, ORM tooling, security, DocBox, and 40+ Ortus/ColdBox modules.

This repository is a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) that provides reusable skills for ColdBox and related tooling.

**You can find all our skills published to our online directory at https://skills.boxlang.io/.**

---

## Install via Claude Code

Add the marketplace and install the plugin:

```bash
/plugin marketplace add ColdBox/skills
/plugin install coldbox-agent-skills@coldbox-skills
```

Or using the CLI:

```bash
claude plugin marketplace add ColdBox/skills
claude plugin install coldbox-agent-skills@coldbox-skills
```

## Install via Cursor Marketplace

This repository also ships a [Cursor](https://cursor.com/) plugin manifest under [`.cursor-plugin/`](./.cursor-plugin/), covering the same skill set as the Claude plugin. Add it from Cursor's Marketplace (Settings → Marketplace → Add Marketplace, or your installed Cursor version's marketplace/plugin CLI) pointed at:

```
ColdBox/skills
```

## Install via Grok Plugin

A Grok-compatible plugin manifest is published at [`.grok-plugin/plugin.json`](./.grok-plugin/plugin.json). Point your Grok agent's plugin/marketplace loader at this repository (`ColdBox/skills`) to install it.

## ColdBox CLI

```bash
# Install the ColdBox CLI if you haven't already
box install coldbox-cli

# Install AI integration into your app
# This reads your app, box.json and installs skills based on your stack and preferences
coldbox ai install

# Skills Management

# List installed skills
coldbox ai skills list
# Add a skill
coldbox ai skills add Ortus-Solutions/skills/vuejs-expert
# Remove a skill
coldbox ai skills remove vuejs-expert
```

All skills are installed at `.agents/skills/` in your project.

---

## Manifest Coverage

The [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) registers these skill categories:

- `coldbox` — Core ColdBox framework skills
- `testbox` — Comprehensive TestBox skills
- `security` — Authentication, authorization, CSRF, SSO, passkeys
- `wirebox` — WireBox dependency injection
- `cachebox` — CacheBox standalone caching
- `logbox` — LogBox logging
- `modules` — 40+ Ortus/ColdBox module skills
- `docbox` — DocBox documentation generation
- `contentbox-cfml` — ContentBox CMS skills for CFML engines (Lucee, Adobe ColdFusion)
- `contentbox-boxlang` — ContentBox CMS skills for BoxLang engine

---

## Categories

### `coldbox` — Core Framework Skills

| Skill | What It Covers |
|---|---|
| [`handler-development`](./coldbox/handler-development/SKILL.md) | Handlers, CRUD actions, REST handlers, dependency injection |
| [`routing-development`](./coldbox/routing-development/SKILL.md) | Router configuration, named routes, constraints, route groups, route-scoped middleware, `Router.withCache()`, `toAi()`/`toMCP()`/`toAiGateway()`/`toSSE()` terminators |
| [`event-model`](./coldbox/event-model/SKILL.md) | Event lifecycle, `event`, `rc`, `prc`, rendering and redirects |
| [`rest-api-development`](./coldbox/rest-api-development/SKILL.md) | RestHandler patterns, API validation, versioning, error handling |
| [`interceptor-development`](./coldbox/interceptor-development/SKILL.md) | Interceptors, framework interception points, custom events |
| [`configuration`](./coldbox/configuration/SKILL.md) | `ColdBox.cfc`, settings, conventions, environment configuration |
| [`app-layouts`](./coldbox/app-layouts/SKILL.md) | Flat, BoxLang, and Modern app layout selection, directory structures, engine compatibility, and migration guidance |
| [`view-rendering`](./coldbox/view-rendering/SKILL.md) | Views, layouts, partials, helpers, data rendering |
| [`layout-development`](./coldbox/layout-development/SKILL.md) | Layout patterns, nested layouts, conditional layouts |
| [`module-development`](./coldbox/module-development/SKILL.md) | Module structure, `ModuleConfig.cfc`, routes, settings |
| [`request-context`](./coldbox/request-context/SKILL.md) | Request context, flash scope, collections, metadata |
| [`flash-messaging`](./coldbox/flash-messaging/SKILL.md) | Flash RAM, message persistence, success/error/info/warning patterns |
| [`cache-integration`](./coldbox/cache-integration/SKILL.md) | Event and view caching, cache keys, cache invalidation |
| [`database-migrations`](./coldbox/database-migrations/SKILL.md) | Schema migrations with cfmigrations and CommandBox CLI: create, run, rollback, and seed |
| [`async-programming`](./coldbox/async-programming/SKILL.md) | Async pipelines, ColdBox Futures, `allApply()/anyOf()`, thread-pool executors, AsyncManager |
| [`scheduled-tasks`](./coldbox/scheduled-tasks/SKILL.md) | Scheduler.cfc, task frequencies, lifecycle hooks, module schedulers, clustered fixation |
| [`decorators`](./coldbox/decorators/SKILL.md) | ControllerDecorator, RequestContextDecorator, extending framework internals |
| [`coldbox-proxy`](./coldbox/coldbox-proxy/SKILL.md) | ColdBox Proxy objects for web services, Flex/AIR, event gateways, CFC data binding |
| [`logging`](./coldbox/logging/SKILL.md) | LogBox in ColdBox, per-environment levels, WireBox logbox DSL, proxy logging |
| [`ai-integration`](./coldbox/ai-integration/SKILL.md) | bx-ai module, chat, streaming, pipelines, agents, RAG/vector memory, tool calling, `toAi()`/`toAiGateway()` route terminators |
| [`sse-streaming`](./coldbox/sse-streaming/SKILL.md) | Server-Sent Events: `event.sse()`, `SSEEmitter`, `Router.toSSE()`, SSE interception points, `this.sse` settings |
| [`coldbox-cli`](./coldbox/coldbox-cli/SKILL.md) | `coldbox create` workflows, app skeletons, language flags, scaffolding |
| [`coldbox-documenter`](./coldbox/coldbox-documenter/SKILL.md) | Documentation standards for handlers, models, modules, config files |
| [`coldbox-reviewer`](./coldbox/coldbox-reviewer/SKILL.md) | Code review heuristics for ColdBox applications and modules |

#### Testing Skills (under `coldbox/`)

| Skill | What It Covers |
|---|---|
| [`testing-base-classes`](./coldbox/testing-base-classes/SKILL.md) | Testing class hierarchy, annotations (appMapping, configMapping, unloadColdBox), test harness setup, when to use each base class, including `BrowserTestCase` |
| [`testing-handler`](./coldbox/testing-handler/SKILL.md) | Handler testing with `execute()`, rc/prc assertions, view selection, renderData, relocations, mock injection, BaseHandlerTest isolation |
| [`testing-integration`](./coldbox/testing-integration/SKILL.md) | Full virtual-app integration tests, lifecycle management, route testing, database rollback, custom matchers |
| [`testing-http-methods`](./coldbox/testing-http-methods/SKILL.md) | `get()`, `post()`, `put()`, `patch()`, `delete()`, `request()` simulation, headers, JSON bodies, `toHaveStatus()`, `toHaveInvalidData()` |
| [`testing-model`](./coldbox/testing-model/SKILL.md) | BaseModelTest, the `model` variable, mockLogger/mockLogBox/mockCacheBox/mockWireBox, mocking collaborators, init() patterns |
| [`testing-interceptor`](./coldbox/testing-interceptor/SKILL.md) | BaseInterceptorTest, the `interceptor` variable, mockController/mockRequestService/mockFlash, configProperties, announce point testing |
| [`testing-browser`](./coldbox/testing-browser/SKILL.md) | `BrowserTestCase` browser tests (BoxLang + bx-playwright): `browse()`, `routeURL()`/`visitRoute()`/`assertRouteIs()`, `loginAs()`/`logout()` with the BrowserTesting module and its security model, app server setup, CI |

### `testbox` — Comprehensive TestBox Skills

| Skill | What It Covers |
|---|---|
| [`bdd`](./testbox/bdd/SKILL.md) | BDD suites with describe/it, Gherkin-style given/when/then, lifecycle hooks, focused/skipped specs, nested suites, labels, spec `retries`, `attach()` |
| [`unit`](./testbox/unit/SKILL.md) | xUnit-style tests (testXxx), setup/teardown, `$assert` object, Arrange-Act-Assert pattern, `retries` method annotation |
| [`assertions`](./testbox/assertions/SKILL.md) | `$assert` object, isTrue/isEqual/includes/isEmpty/throws/between/match, custom assertion functions, BoxLang dynamic assertion methods |
| [`expectations`](./testbox/expectations/SKILL.md) | Fluent `expect()`, all matchers (toBe/toBeTrue/toHaveKey/toThrow/toMatch), `not` operator, `expectAll()` over collections, custom matchers, browser matchers pointer |
| [`mockbox`](./testbox/mockbox/SKILL.md) | MockBox mocks/stubs/spies, `$()` stubbing, `$args/$results/$throws`, call-count verification, `$callLog`, `querySim`, `$spy` |
| [`cbmockdata`](./testbox/cbmockdata/SKILL.md) | Generating fake data (age, email, name, uuid, lorem, etc.), arrays of objects, nested objects, custom supplier closures |
| [`runners`](./testbox/runners/SKILL.md) | CommandBox CLI runner, BoxLang CLI, HTML runner, programmatic TestBox, watcher mode, streaming runner, all CLI flags including `--retries`, `--failed` and `--web-server` |
| [`reporters`](./testbox/reporters/SKILL.md) | ANTJunit/Console/Doc/JSON/JUnit/Min/Simple/Text/XML reporters, reporter options, spec attachments and attempts, custom IReporter implementations |
| [`listeners`](./testbox/listeners/SKILL.md) | Run listeners (onBundleStart/End, onSuiteStart/End, onSpecStart/End), progress indicators, custom loggers, live dashboards |
| [`testing-fixtures`](./testbox/testing-fixtures/SKILL.md) | Fixture factories, test data builders, shared fixture files, cbMockData integration, setup/teardown strategies |
| [`testing-coverage`](./testbox/testing-coverage/SKILL.md) | BoxLang code profiler coverage, --coverage CLI flags, coverage options and thresholds, coverage browser, Cobertura, LCOV and SonarQube exports, GitHub Actions coverage reports |
| [`browser-testing`](./testbox/browser-testing/SKILL.md) | `BrowserSpec` browser tests on BoxLang with bx-playwright: `browse()`, annotations, the 9 browser matchers, automatic attachments, `attach()`, retries, `--failed`, `--web-server`, CI, debugging traces |

### `security` — Security and Authentication Skills

| Skill | What It Covers |
|---|---|
| [`authentication`](./security/authentication/SKILL.md) | CBAuth login/logout, session management, remember-me patterns |
| [`authorization`](./security/authorization/SKILL.md) | CBSecurity roles, permissions, firewall rules |
| [`jwt-development`](./security/jwt-development/SKILL.md) | JWT flows, refresh tokens, API auth |
| [`security-implementation`](./security/security-implementation/SKILL.md) | End-to-end CBSecurity setup and configuration |
| [`csrf-protection`](./security/csrf-protection/SKILL.md) | CSRF tokens, forms, AJAX protection |
| [`rbac-patterns`](./security/rbac-patterns/SKILL.md) | Role and permission hierarchy patterns |
| [`api-authentication`](./security/api-authentication/SKILL.md) | API keys, bearer auth, OAuth2 integration |
| [`sso-integration`](./security/sso-integration/SKILL.md) | SAML, OIDC, OAuth2, social login patterns |
| [`passkeys-integration`](./security/passkeys-integration/SKILL.md) | Passkeys, WebAuthn, FIDO2, module integration |

> `security/` provides implementation-pattern skills (auth, JWT, RBAC, SSO, CSRF). For module-specific CBSecurity setup/API details, use [`modules/cbsecurity`](./modules/cbsecurity/SKILL.md). These are complementary.

### `wirebox` — Dependency Injection Skills

| Skill | What It Covers |
|---|---|
| [`wirebox-di`](./wirebox/SKILL.md) | Bootstrapping the injector, binder configuration, injection DSL, scopes, providers, lazy properties, property observers, child injectors, object populator |

### `cachebox` — Caching Skills

| Skill | What It Covers |
|---|---|
| [`cachebox-standalone`](./cachebox/SKILL.md) | Standalone CacheFactory, DSL configuration, object stores, eviction policies, cache providers, stampede protection, monitoring |

### `logbox` — Logging Skills

| Skill | What It Covers |
|---|---|
| [`logbox`](./logbox/SKILL.md) | LogBox standalone and ColdBox integration, appenders, root logger, category inheritance, structured logging, performance patterns |

### `modules` — Ortus/ColdBox Module Skills

| Skill | What It Covers |
|---|---|
| [`bcrypt`](./modules/bcrypt/SKILL.md) | BCrypt password hashing, work-factor config, hashing/verifying credentials, salts, registration, auth, password reset |
| [`cbantisamy`](./modules/cbantisamy/SKILL.md) | HTML/XML XSS sanitization via OWASP AntiSamy, policy selection, custom policy files, validation integration |
| [`cbauth`](./modules/cbauth/SKILL.md) | cbauth authentication, IUserService/IAuthUser, session login/logout, CBStorages integration, Flash messaging |
| [`cbcsrf`](./modules/cbcsrf/SKILL.md) | CSRF token generation, form helpers, AJAX/meta-tag patterns, route exemptions, SPA integration, token rotation |
| [`cbdebugger`](./modules/cbdebugger/SKILL.md) | CBDebugger panel, performance profiling, SQL query tracking, cache monitoring, request inspection |
| [`cbelasticsearch`](./modules/cbelasticsearch/SKILL.md) | Elasticsearch indexing, full-text search, query DSL, aggregations, highlighting, scroll/pagination, index aliases |
| [`cbfeeds`](./modules/cbfeeds/SKILL.md) | RSS/Atom feed reading (FeedReader) and generation (FeedGenerator), caching feeds |
| [`cbfs`](./modules/cbfs/SKILL.md) | File system abstraction, disk config (local/S3/RAM/FTP), CRUD operations, streaming, URL generation, uploads |
| [`cbi18n`](./modules/cbi18n/SKILL.md) | Internationalization, resource bundles (.properties/JSON), locale management, `$r`/getResource, named substitutions |
| [`cbjavaloader`](./modules/cbjavaloader/SKILL.md) | Dynamic JAR loading at runtime, classpath config, creating Java objects, reloading in development |
| [`cbmailservices`](./modules/cbmailservices/SKILL.md) | Sending email, SMTP/Postmark/SendGrid config, fluent mail builder, templates, attachments, async sending |
| [`cbmarkdown`](./modules/cbmarkdown/SKILL.md) | Markdown-to-HTML conversion, Processor injection, GFM/tables/code blocks, security for user-generated content |
| [`cbmessagebox`](./modules/cbmessagebox/SKILL.md) | Flash-scope messages (info/success/warning/error), setting in handlers, rendering in views, Bootstrap output |
| [`cbmockdata`](./modules/cbmockdata/SKILL.md) | Generating realistic fake/seed data, `mock()` API, entity population, bulk generation |
| [`cborm`](./modules/cborm/SKILL.md) | CBORM/Hibernate ORM, BaseORMService, VirtualEntityService, Criteria Builder, transactions, event interceptions |
| [`cbpaginator`](./modules/cbpaginator/SKILL.md) | Server-side pagination, Paginator service, metadata for APIs/views, QB integration, Bootstrap pagination controls |
| [`cbplaywright`](./modules/cbplaywright/SKILL.md) | End-to-end browser tests with Playwright, browser/page lifecycle, selectors, assertions, Page Object pattern, CI |
| [`cbproxies`](./modules/cbproxies/SKILL.md) | Dynamic Java-compatible proxies, ProxyFactory, Java interface implementation, JDBC/Hibernate/threading integration |
| [`cbq`](./modules/cbq/SKILL.md) | Async background job processing, job classes, queue config (database/Redis/SQS), dispatch, retry, worker pools |
| [`cbsecurity`](./modules/cbsecurity/SKILL.md) | Firewall rule config, annotation-based security, JWT auth, role/permission checks, custom validators |
| [`cbsecurity-passkeys`](./modules/cbsecurity-passkeys/SKILL.md) | WebAuthn/Passkeys, credential repository, registration/authentication ceremony, JavaScript integration |
| [`cbsso`](./modules/cbsso/SKILL.md) | SSO with SAML2/OAuth2/OIDC, SSOService API, redirect-to-provider, callback processing, user provisioning |
| [`cbstorages`](./modules/cbstorages/SKILL.md) | Session/Cookie/Cache/Request/Application storage adapters, get/set/exists/delete, encryption, TTLs |
| [`cbswagger`](./modules/cbswagger/SKILL.md) | OpenAPI 3.x (Swagger) doc generation, JSDoc annotations, request/response schemas, security definitions |
| [`cbvalidation`](./modules/cbvalidation/SKILL.md) | Input validation, constraint definitions, `validate()/validateOrFail()`, built-in/custom validators, REST error handling |
| [`cbwire`](./modules/cbwire/SKILL.md) | Reactive UI components without JavaScript, wire:model/wire:click, lifecycle hooks, actions, computed properties |
| [`cfmigrations`](./modules/cfmigrations/SKILL.md) | Database schema changes, Schema Builder API, migration files, seed files, CommandBox CLI |
| [`commandbox-boxlang`](./modules/commandbox-boxlang/SKILL.md) | CommandBox BoxLang server instances, REPL, task runners, module installation, server.json BoxLang config |
| [`commandbox-migrations`](./modules/commandbox-migrations/SKILL.md) | Migration CLI commands (up/down/reset/refresh), migration files, seeders, migration status, CI/CD usage |
| [`cors`](./modules/cors/SKILL.md) | CORS configuration, allowed origins/methods/headers, credentials, preflight OPTIONS, dynamic origin functions |
| [`hyper`](./modules/hyper/SKILL.md) | HTTP client, HyperBuilder, fluent GET/POST/PUT/DELETE, headers, auth, timeouts, response/error handling |
| [`mementifier`](./modules/mementifier/SKILL.md) | ORM entity/model serialization to structs/JSON, `this.memento`, includes/excludes, computed properties, named profiles |
| [`qb`](./modules/qb/SKILL.md) | QB query builder, fluent clauses, aggregates, inserts/updates/deletes, raw expressions, sub-queries, grammar config |
| [`quick`](./modules/quick/SKILL.md) | Quick Active Record entities, CRUD, relationships, query scopes, eager loading, accessors/mutators, global scopes |
| [`relax`](./modules/relax/SKILL.md) | REST API modeling with Relax DSL, route definitions, response schemas, JSON/XML spec generation |
| [`route-visualizer`](./modules/route-visualizer/SKILL.md) | Route inspection UI, route table output, development-only access restriction |
| [`rulebox`](./modules/rulebox/SKILL.md) | Natural-language rules engine, RuleBook classes, given/when/except/then DSL, rules from JSON/YAML/DB, declared rulebooks, audit trail, `dryRun()`, Rule Visualizer, testing |
| [`s3sdk`](./modules/s3sdk/SKILL.md) | Amazon S3 / S3-compatible storage, bucket ops, upload/download/delete, presigned URLs, multipart uploads |
| [`socketbox`](./modules/socketbox/SKILL.md) | Real-time WebSocket apps, onConnect/onDisconnect/onMessage hooks, broadcasting to rooms, JavaScript integration |
| [`unleashsdk`](./modules/unleashsdk/SKILL.md) | Feature flags, `isEnabled()`, `getVariant()` for A/B testing, custom context, gradual rollout strategies |

### `docbox` — Documentation Skills

| Skill | What It Covers |
|---|---|
| [`docbox-generation`](./docbox/docbox-generation/SKILL.md) | DocBox generation workflows, strategies, output formats |
| [`docbox-annotations`](./docbox/docbox-annotations/SKILL.md) | DocBox annotations and documentation comment patterns |

### `contentbox-cfml` — ContentBox CMS Skills (CFML)

Professional skills for building with [ContentBox CMS](https://contentbox.ortusbooks.com/) on CFML engines (Lucee 5+, Adobe ColdFusion 2018+).

| Skill | What It Covers |
|---|---|
| [`overview`](./contentbox-cfml/overview/SKILL.md) | ContentBox architecture, core services, CBHelper, commands, engine compatibility |
| [`theme-development`](./contentbox-cfml/theme-development/SKILL.md) | Theme structure, Theme.cfc, settings, layouts, views, collection templates, CBHelper |
| [`widget-development`](./contentbox-cfml/widget-development/SKILL.md) | BaseWidget, renderIt(), DI services, admin editor annotations, widget locations |
| [`module-development`](./contentbox-cfml/module-development/SKILL.md) | ModuleConfig.cfc, admin modules, interceptors, migrations, ORM entities, dependencies |
| [`admin-extension`](./contentbox-cfml/admin-extension/SKILL.md) | Admin interception points, layout injection, content editor hooks, lifecycle events, menu registration |
| [`two-factor-authentication`](./contentbox-cfml/two-factor-authentication/SKILL.md) | ITwoFactorProvider interface, TwoFactorService, custom providers, trusted devices, enforcement |
| [`api-headless`](./contentbox-cfml/api-headless/SKILL.md) | REST API v1, JWT auth, CRUD endpoints, custom API handlers, headless frontend integration |
| [`security-permissions`](./contentbox-cfml/security-permissions/SKILL.md) | cbSecurity RBAC, Author/Role/Permission entities, security rules, rate limiting, CSRF |
| [`multi-site`](./contentbox-cfml/multi-site/SKILL.md) | Site entity, SiteService, domain resolution, site-specific content/themes/settings/menus |
| [`media-management`](./contentbox-cfml/media-management/SKILL.md) | Media manager, file uploads, image sizing, media delivery, cbfs storage |
| [`content-types`](./contentbox-cfml/content-types/SKILL.md) | Entry/Page/ContentStore entities, custom fields, content helpers/mixins, renderers, lifecycle |

### `contentbox-boxlang` — ContentBox CMS Skills (BoxLang)

Professional skills for building with [ContentBox CMS](https://contentbox.ortusbooks.com/) on the BoxLang engine.

| Skill | What It Covers |
|---|---|
| [`overview`](./contentbox-boxlang/overview/SKILL.md) | ContentBox architecture, core services, CBHelper, commands, engine compatibility |
| [`theme-development`](./contentbox-boxlang/theme-development/SKILL.md) | Theme structure, Theme.bx, settings, layouts, views, collection templates, CBHelper |
| [`widget-development`](./contentbox-boxlang/widget-development/SKILL.md) | BaseWidget, renderIt(), DI services, admin editor annotations, widget locations |
| [`module-development`](./contentbox-boxlang/module-development/SKILL.md) | ModuleConfig.bx, admin modules, interceptors, migrations, ORM entities, dependencies |
| [`admin-extension`](./contentbox-boxlang/admin-extension/SKILL.md) | Admin interception points, layout injection, content editor hooks, lifecycle events, menu registration |
| [`two-factor-authentication`](./contentbox-boxlang/two-factor-authentication/SKILL.md) | ITwoFactorProvider interface, TwoFactorService, custom providers, trusted devices, enforcement |
| [`api-headless`](./contentbox-boxlang/api-headless/SKILL.md) | REST API v1, JWT auth, CRUD endpoints, custom API handlers, headless frontend integration |
| [`security-permissions`](./contentbox-boxlang/security-permissions/SKILL.md) | cbSecurity RBAC, Author/Role/Permission entities, security rules, rate limiting, CSRF |
| [`multi-site`](./contentbox-boxlang/multi-site/SKILL.md) | Site entity, SiteService, domain resolution, site-specific content/themes/settings/menus |
| [`media-management`](./contentbox-boxlang/media-management/SKILL.md) | Media manager, file uploads, image sizing, media delivery, cbfs storage |
| [`content-types`](./contentbox-boxlang/content-types/SKILL.md) | Entry/Page/ContentStore entities, custom fields, content helpers/mixins, renderers, lifecycle |

---

## MCP Servers

The bundled [`.mcp.json`](./.mcp.json) includes Ortus documentation MCP endpoints for ColdBox, CommandBox, TestBox, WireBox, CacheBox, LogBox, QB, Quick ORM, CBORM, CBSecurity, CBAuth, CBValidation, ContentBox, Relax, and more.

---

## Repository Layout

| Path | Purpose |
|---|---|
| [`coldbox/`](./coldbox/) | Core ColdBox framework skills, testing patterns, and database migration workflows |
| [`testbox/`](./testbox/) | Comprehensive TestBox skills (BDD, xUnit, MockBox, runners, reporters, browser testing) |
| [`security/`](./security/) | Authentication, authorization, CSRF, SSO, passkeys |
| [`wirebox/`](./wirebox/) | WireBox dependency injection |
| [`cachebox/`](./cachebox/) | CacheBox standalone caching |
| [`logbox/`](./logbox/) | LogBox logging |
| [`modules/`](./modules/) | 40+ Ortus/ColdBox module skills |
| [`docbox/`](./docbox/) | DocBox documentation generation skills |
| [`contentbox-cfml/`](./contentbox-cfml/) | ContentBox CMS skills for CFML engines (Lucee, Adobe ColdFusion) |
| [`contentbox-boxlang/`](./contentbox-boxlang/) | ContentBox CMS skills for BoxLang engine |

---

## Resources

- [ColdBox Documentation](https://coldbox.ortusbooks.com/)
- [TestBox Documentation](https://testbox.ortusbooks.com/)
- [WireBox Documentation](https://wirebox.ortusbooks.com/)
- [CacheBox Documentation](https://cachebox.ortusbooks.com/)
- [LogBox Documentation](https://logbox.ortusbooks.com/)
- [ContentBox Documentation](https://contentbox.ortusbooks.com/)
- [BoxLang Documentation](https://boxlang.ortusbooks.com/)
- [Ortus Solutions](https://www.ortussolutions.com/)
