# Node.js Interview Questions and Answers

A complete, progressive Node.js interview preparation guide: **113 questions** across three difficulty levels, plus **19 real-world scenarios** and a **final revision guide**. Every answer includes explanations, working code with line-by-line or logical explanations, Mermaid diagrams where they help, real-world examples, and interview tips.

## How to use this guide

1. Work through `basic/` → `intermediate/` → `advanced/` in order. Each level builds on the previous one (for example: *event loop* → *microtasks vs macrotasks* → *event loop internals* → *event loop starvation*).
2. Each file is **self-contained**: one question, one complete answer.
3. Practice the [real-world scenarios](real_world_interview_scenarios.md) out loud.
4. Use the [final revision guide](final_revision_guide.md) in the last days before the interview.

Mermaid diagrams render on GitHub, GitLab, and in VS Code (with a Mermaid preview extension).

---

## Basic — Junior Node.js Developer (35)

| # | Question |
| --- | --- |
| 1 | [What is Node.js, and why is it used for backend development?](basic/1_what_is_nodejs.md) |
| 2 | [What is the architecture of Node.js, and how does it work?](basic/2_how_nodejs_architecture_works.md) |
| 3 | [What is the V8 engine?](basic/3_what_is_v8_engine.md) |
| 4 | [Node.js vs browser JavaScript](basic/4_nodejs_vs_browser_javascript.md) |
| 5 | [What is event-driven architecture?](basic/5_what_is_event_driven_architecture.md) |
| 6 | [What is non-blocking I/O? Sync vs async](basic/6_what_is_non_blocking_io.md) |
| 7 | [Is Node.js single-threaded?](basic/7_is_nodejs_single_threaded.md) |
| 8 | [The call stack and the event loop](basic/8_what_is_call_stack_and_event_loop.md) |
| 9 | [Event loop phases](basic/9_what_are_event_loop_phases.md) |
| 10 | [What are callbacks?](basic/10_what_are_callbacks.md) |
| 11 | [Callback hell and how to avoid it](basic/11_what_is_callback_hell_and_how_to_avoid_it.md) |
| 12 | [What are Promises?](basic/12_what_are_promises.md) |
| 13 | [How does async/await work?](basic/13_how_does_async_await_work.md) |
| 14 | [Error handling in Node.js](basic/14_how_to_handle_errors_in_nodejs.md) |
| 15 | [CommonJS vs ES Modules](basic/15_commonjs_vs_es_modules.md) |
| 16 | [`module.exports` vs `exports`](basic/16_module_exports_vs_exports.md) |
| 17 | [Global objects, `__dirname`, `__filename`](basic/17_what_are_global_objects_dirname_and_filename.md) |
| 18 | [The `process` object](basic/18_what_is_the_process_object.md) |
| 19 | [Built-in modules](basic/19_what_are_nodejs_built_in_modules.md) |
| 20 | [Working with the file system](basic/20_how_to_work_with_the_file_system_module.md) |
| 21 | [HTTP server with the `http` module](basic/21_how_to_create_http_server_with_http_module.md) |
| 22 | [EventEmitter](basic/22_what_is_eventemitter.md) |
| 23 | [Buffers](basic/23_what_are_buffers.md) |
| 24 | [Streams](basic/24_what_are_streams.md) |
| 25 | [npm, `package.json`, `package-lock.json`](basic/25_what_is_npm_and_package_json.md) |
| 26 | [dependencies vs devDependencies vs peerDependencies](basic/26_dependencies_vs_devdependencies.md) |
| 27 | [Environment variables](basic/27_how_to_use_environment_variables.md) |
| 28 | [HTTP methods and status codes](basic/28_http_methods_and_status_codes.md) |
| 29 | [What is Express.js?](basic/29_what_is_express_js.md) |
| 30 | [Express middleware and the request lifecycle](basic/30_what_is_middleware_in_express.md) |
| 31 | [Request and response objects](basic/31_request_and_response_objects_in_express.md) |
| 32 | [Building a basic REST API](basic/32_how_to_build_a_basic_rest_api.md) |
| 33 | [Centralized error handling in Express](basic/33_how_to_handle_errors_in_express.md) |
| 34 | [Basic security practices](basic/34_basic_security_practices_in_nodejs.md) |
| 35 | [Debugging a Node.js application](basic/35_how_to_debug_a_nodejs_application.md) |

## Intermediate — Mid-Level Node.js Developer (38)

| # | Question |
| --- | --- |
| 1 | [Microtasks vs macrotasks](intermediate/1_what_are_microtasks_and_macrotasks.md) |
| 2 | [`process.nextTick` vs `setImmediate` vs `setTimeout(0)`](intermediate/2_process_nexttick_vs_setimmediate.md) |
| 3 | [Promise execution order (output puzzles)](intermediate/3_how_promise_execution_order_works.md) |
| 4 | [Concurrency vs parallelism](intermediate/4_concurrency_vs_parallelism.md) |
| 5 | [CPU-bound vs I/O-bound operations](intermediate/5_cpu_bound_vs_io_bound_operations.md) |
| 6 | [Worker threads](intermediate/6_what_are_worker_threads.md) |
| 7 | [Child processes](intermediate/7_what_are_child_processes.md) |
| 8 | [The cluster module](intermediate/8_what_is_the_cluster_module.md) |
| 9 | [Worker threads vs child processes vs cluster](intermediate/9_worker_threads_vs_child_processes_vs_cluster.md) |
| 10 | [Stream types and `pipeline()`](intermediate/10_stream_types_and_pipeline.md) |
| 11 | [Backpressure](intermediate/11_what_is_backpressure_in_streams.md) |
| 12 | [EventEmitter internals and pitfalls](intermediate/12_how_eventemitter_works_internally.md) |
| 13 | [Memory management and garbage collection](intermediate/13_memory_management_and_garbage_collection.md) |
| 14 | [Common memory leaks](intermediate/14_common_memory_leaks_in_nodejs.md) |
| 15 | [Error-first callbacks and `promisify`](intermediate/15_error_first_callbacks_and_promisify.md) |
| 16 | [Custom error classes](intermediate/16_how_to_create_custom_error_classes.md) |
| 17 | [Async error handling and unhandled rejections](intermediate/17_async_error_handling_and_unhandled_rejections.md) |
| 18 | [Express middleware internals and execution order](intermediate/18_express_middleware_architecture_and_execution_order.md) |
| 19 | [Authentication vs authorization](intermediate/19_authentication_vs_authorization.md) |
| 20 | [JWT authentication with refresh tokens](intermediate/20_how_jwt_authentication_works.md) |
| 21 | [Password hashing](intermediate/21_how_to_hash_passwords_securely.md) |
| 22 | [CORS](intermediate/22_what_is_cors_and_how_to_configure_it.md) |
| 23 | [Rate limiting](intermediate/23_how_to_implement_rate_limiting.md) |
| 24 | [Input validation](intermediate/24_how_to_validate_input.md) |
| 25 | [SQL vs NoSQL](intermediate/25_sql_vs_nosql_databases.md) |
| 26 | [Database connection pooling](intermediate/26_database_connection_pooling.md) |
| 27 | [Database transactions](intermediate/27_database_transactions.md) |
| 28 | [Redis caching](intermediate/28_redis_caching.md) |
| 29 | [Pagination, filtering, sorting](intermediate/29_api_pagination_filtering_and_sorting.md) |
| 30 | [REST API best practices](intermediate/30_rest_api_best_practices.md) |
| 31 | [File uploads](intermediate/31_how_to_handle_file_uploads.md) |
| 32 | [Logging and monitoring](intermediate/32_logging_and_monitoring.md) |
| 33 | [Unit and integration testing (Jest + Supertest)](intermediate/33_unit_and_integration_testing_with_jest_and_supertest.md) |
| 34 | [Environment configuration management](intermediate/34_environment_configuration_management.md) |
| 35 | [Graceful shutdown and process signals](intermediate/35_graceful_shutdown_and_process_signals.md) |
| 36 | [Performance optimization](intermediate/36_nodejs_performance_optimization.md) |
| 37 | [Application security (OWASP)](intermediate/37_application_security_owasp_top_risks.md) |
| 38 | [Dependency management and supply-chain security](intermediate/38_dependency_management_and_supply_chain_security.md) |

## Advanced — Senior Node.js Developer (40)

| # | Question |
| --- | --- |
| 1 | [Node.js runtime internals](advanced/1_nodejs_runtime_internals.md) |
| 2 | [V8 internals: hidden classes, inline caches, JIT, deoptimization](advanced/2_v8_internals_hidden_classes_and_jit_optimization.md) |
| 3 | [libuv architecture and the thread pool](advanced/3_libuv_architecture_and_thread_pool.md) |
| 4 | [Event loop internals](advanced/4_how_nodejs_event_loop_works_internally.md) |
| 5 | [Event loop starvation: diagnosis and fixes](advanced/5_how_to_prevent_event_loop_starvation.md) |
| 6 | [Worker thread communication and pooling](advanced/6_worker_thread_communication_and_pooling.md) |
| 7 | [SharedArrayBuffer and Atomics](advanced/7_sharedarraybuffer_and_atomics.md) |
| 8 | [V8 heap structure and GC tuning](advanced/8_v8_heap_structure_and_garbage_collection_tuning.md) |
| 9 | [Heap snapshots and memory profiling](advanced/9_heap_snapshots_and_memory_profiling.md) |
| 10 | [Implementing custom streams](advanced/10_implementing_custom_streams.md) |
| 11 | [CPU profiling and flame graphs](advanced/11_cpu_profiling_and_flame_graphs.md) |
| 12 | [Building high-performance services](advanced/12_building_high_performance_nodejs_services.md) |
| 13 | [Horizontal vs vertical scaling and load balancing](advanced/13_horizontal_vs_vertical_scaling_and_load_balancing.md) |
| 14 | [Microservices architecture and communication](advanced/14_microservices_architecture_and_communication.md) |
| 15 | [RabbitMQ vs Kafka vs Redis Streams](advanced/15_message_queues_rabbitmq_kafka_redis_streams.md) |
| 16 | [Eventual consistency and the transactional outbox](advanced/16_eventual_consistency_and_transactional_outbox.md) |
| 17 | [Idempotency and duplicate payment prevention](advanced/17_idempotency_and_preventing_duplicate_payments.md) |
| 18 | [Distributed transactions and sagas](advanced/18_distributed_transactions_and_saga_pattern.md) |
| 19 | [Database isolation levels](advanced/19_database_isolation_levels.md) |
| 20 | [Database locking and deadlocks](advanced/20_database_locking_and_deadlocks.md) |
| 21 | [Indexing and query optimization](advanced/21_database_indexing_and_query_optimization.md) |
| 22 | [Caching strategies and invalidation](advanced/22_caching_strategies_and_cache_invalidation.md) |
| 23 | [Redis distributed locking](advanced/23_redis_distributed_locking.md) |
| 24 | [Distributed rate limiting](advanced/24_distributed_rate_limiting.md) |
| 25 | [Circuit breaker pattern](advanced/25_circuit_breaker_pattern.md) |
| 26 | [Retry strategies, backoff, jitter, retry budgets](advanced/26_retry_strategies_and_exponential_backoff.md) |
| 27 | [WebSockets and scaling real-time communication](advanced/27_websockets_and_scaling_realtime_communication.md) |
| 28 | [SQL injection, XSS, CSRF, SSRF](advanced/28_security_vulnerabilities_sqli_xss_csrf_ssrf.md) |
| 29 | [Prototype pollution](advanced/29_prototype_pollution.md) |
| 30 | [Observability with OpenTelemetry](advanced/30_observability_metrics_tracing_and_opentelemetry.md) |
| 31 | [AsyncLocalStorage and context propagation](advanced/31_asynclocalstorage_and_request_context_propagation.md) |
| 32 | [Docker containerization](advanced/32_docker_containerization_for_nodejs.md) |
| 33 | [CI/CD and zero-downtime deployments](advanced/33_cicd_and_zero_downtime_deployments.md) |
| 34 | [Graceful shutdown in distributed systems](advanced/34_graceful_shutdown_in_distributed_systems.md) |
| 35 | [Production troubleshooting](advanced/35_nodejs_production_troubleshooting.md) |
| 36 | [Clean architecture](advanced/36_clean_architecture_in_nodejs.md) |
| 37 | [Dependency injection and the repository pattern](advanced/37_dependency_injection_and_repository_pattern.md) |
| 38 | [Domain-driven design](advanced/38_domain_driven_design.md) |
| 39 | [Testing strategies for large applications](advanced/39_testing_strategies_for_large_applications.md) |
| 40 | [System design for scalable APIs](advanced/40_system_design_for_scalable_apis.md) |

## Additional sections

- [Real-world interview scenarios (19)](real_world_interview_scenarios.md)
- [Final revision guide](final_revision_guide.md): 30 key concepts, common mistakes, terminology, level checklists, topics to explain from memory

## Version notes

Examples target **modern, supported Node.js (v20 LTS and v22 LTS+)**, ES modules by default, and **Express 5** where Express is used. Version-specific behavior (for example, Node 11 microtask ordering, Node 15 unhandled-rejection crashes, `require(esm)` in Node 22.12+/20.19+, `import.meta.dirname` in 20.11+) is called out in the relevant answers.

## PDF editions

Three typeset PDFs, one per level, are in [`pdf/`](pdf/): [`basic.pdf`](pdf/basic.pdf), [`intermediate.pdf`](pdf/intermediate.pdf) and [`advanced.pdf`](pdf/advanced.pdf). Each has a cover, a linked table of contents, bookmarks, syntax-highlighted code and rendered Mermaid diagrams.

They are generated from the Markdown files, so regenerate them after editing a question:

```bash
npm install            # once
npm run pdf:setup      # once: downloads Playwright's Chromium
npm run pdf            # build all three PDFs, then verify them against the Markdown
```

- `npm run pdf:build -- basic` builds a single level. `npm run pdf:verify` re-checks existing PDFs.
- Pipeline: markdown-it → Shiki (code) → Mermaid rendered to SVG in Chromium → HTML + print CSS → Playwright/Chromium PDF. Sources live in [`tools/pdf/`](tools/pdf/); intermediate files go to `.pdf-build/` (git-ignored).
- To use an installed Google Chrome instead of Playwright's Chromium, set `PDF_BROWSER_CHANNEL=chrome`.
- Visual review helpers: `node tools/pdf/preview-pages.mjs pdf/basic.pdf <outDir> 1-5` renders pages to PNG, and `node tools/pdf/contact-sheet.mjs pdf/basic.pdf <outDir>` tiles all pages into thumbnails.
