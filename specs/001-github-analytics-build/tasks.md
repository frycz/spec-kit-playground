# Tasks: GitHub Analytics ETL Pipeline

**Input**: Design documents from `/specs/001-github-analytics-build/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Execution Flow (main)
```
1. Load plan.md from feature directory
   → If not found: ERROR "No implementation plan found"
   → Extract: tech stack, libraries, structure
2. Load optional design documents:
   → data-model.md: Extract entities → model tasks
   → contracts/: Each file → contract test task
   → research.md: Extract decisions → setup tasks
3. Generate tasks by category:
   → Setup: project init, dependencies, linting
   → Tests: contract tests, integration tests
   → Core: models, services, CLI commands
   → Integration: DB, middleware, logging
   → Polish: unit tests, performance, docs
4. Apply task rules:
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
5. Number tasks sequentially (T001, T002...)
6. Generate dependency graph
7. Create parallel execution examples
8. Validate task completeness:
   → All contracts have tests?
   → All entities have models?
   → All endpoints implemented?
9. Return: SUCCESS (tasks ready for execution)
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Single project**: `src/`, `tests/` at repository root
- Paths based on implementation plan structure

## Phase 3.1: Setup
- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize Python project with requirements.txt (requests, pandas, sqlite3, python-dateutil, pytest, pyyaml, click, tqdm)
- [ ] T003 [P] Configure linting and formatting tools (black, flake8, mypy)
- [ ] T004 [P] Create configuration files (config.yaml, repositories.yaml templates)
- [ ] T005 [P] Set up database schema and migrations

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**
- [ ] T006 [P] Contract test GitHub API integration in tests/contract/test_github_api.py
- [ ] T007 [P] Contract test ETL pipeline operations in tests/contract/test_etl_pipeline.py
- [ ] T008 [P] Integration test full ETL pipeline in tests/integration/test_full_pipeline.py
- [ ] T009 [P] Integration test database operations in tests/integration/test_database_operations.py
- [ ] T010 [P] Integration test rate limiting in tests/integration/test_rate_limiting.py
- [ ] T011 [P] Integration test idempotency in tests/integration/test_idempotency.py

## Phase 3.3: Core Implementation (ONLY after tests are failing)
- [ ] T012 [P] Repository model in src/models/repository.py
- [ ] T013 [P] Metric model in src/models/metric.py
- [ ] T014 [P] GrowthRate model in src/models/growth_rate.py
- [ ] T015 [P] BatchRun model in src/models/batch_run.py
- [ ] T016 [P] RepositoryList model in src/models/repository_list.py
- [ ] T017 [P] GitHub API service in src/services/github_api.py
- [ ] T018 [P] Rate limiter service in src/services/rate_limiter.py
- [ ] T019 [P] Data processor service in src/services/data_processor.py
- [ ] T020 [P] ETL pipeline service in src/services/etl_pipeline.py
- [ ] T021 [P] Database utility in src/utils/database.py
- [ ] T022 [P] Configuration utility in src/utils/config.py
- [ ] T023 [P] Output utility in src/utils/output.py
- [ ] T024 [P] Extract command in src/cli/commands/extract.py
- [ ] T025 [P] Transform command in src/cli/commands/transform.py
- [ ] T026 [P] Load command in src/cli/commands/load.py
- [ ] T027 [P] Run batch command in src/cli/commands/run_batch.py
- [ ] T028 CLI main entry point in src/cli/main.py

## Phase 3.4: Integration
- [ ] T029 Connect models to database with SQLAlchemy
- [ ] T030 Implement database connection pooling
- [ ] T031 Add comprehensive error handling and logging
- [ ] T032 Implement configuration validation
- [ ] T033 Add progress tracking for long-running operations
- [ ] T034 Implement output format handling (CSV, JSON, Parquet)

## Phase 3.5: Polish
- [ ] T035 [P] Unit tests for models in tests/unit/test_models.py
- [ ] T036 [P] Unit tests for services in tests/unit/test_services.py
- [ ] T037 [P] Unit tests for utilities in tests/unit/test_utils.py
- [ ] T038 [P] Unit tests for CLI commands in tests/unit/test_cli.py
- [ ] T039 Performance tests for large repository lists
- [ ] T040 [P] Update quickstart.md with actual examples
- [ ] T041 [P] Create comprehensive API documentation
- [ ] T042 Remove code duplication and optimize
- [ ] T043 Run manual testing scenarios from quickstart.md

## Dependencies
- Tests (T006-T011) before implementation (T012-T028)
- Models (T012-T016) before services (T017-T020)
- Services before CLI commands (T024-T027)
- Database utilities (T021) before integration (T029-T030)
- Implementation before polish (T035-T043)

## Parallel Examples

### Phase 3.2: Contract Tests (T006-T011)
```
# Launch all contract tests together:
Task: "Contract test GitHub API integration in tests/contract/test_github_api.py"
Task: "Contract test ETL pipeline operations in tests/contract/test_etl_pipeline.py"
Task: "Integration test full ETL pipeline in tests/integration/test_full_pipeline.py"
Task: "Integration test database operations in tests/integration/test_database_operations.py"
Task: "Integration test rate limiting in tests/integration/test_rate_limiting.py"
Task: "Integration test idempotency in tests/integration/test_idempotency.py"
```

### Phase 3.3: Models (T012-T016)
```
# Launch all model creation together:
Task: "Repository model in src/models/repository.py"
Task: "Metric model in src/models/metric.py"
Task: "GrowthRate model in src/models/growth_rate.py"
Task: "BatchRun model in src/models/batch_run.py"
Task: "RepositoryList model in src/models/repository_list.py"
```

### Phase 3.3: Services (T017-T020)
```
# Launch all service creation together:
Task: "GitHub API service in src/services/github_api.py"
Task: "Rate limiter service in src/services/rate_limiter.py"
Task: "Data processor service in src/services/data_processor.py"
Task: "ETL pipeline service in src/services/etl_pipeline.py"
```

### Phase 3.3: Utilities (T021-T023)
```
# Launch all utility creation together:
Task: "Database utility in src/utils/database.py"
Task: "Configuration utility in src/utils/config.py"
Task: "Output utility in src/utils/output.py"
```

### Phase 3.3: CLI Commands (T024-T027)
```
# Launch all CLI command creation together:
Task: "Extract command in src/cli/commands/extract.py"
Task: "Transform command in src/cli/commands/transform.py"
Task: "Load command in src/cli/commands/load.py"
Task: "Run batch command in src/cli/commands/run_batch.py"
```

### Phase 3.5: Unit Tests (T035-T038)
```
# Launch all unit test creation together:
Task: "Unit tests for models in tests/unit/test_models.py"
Task: "Unit tests for services in tests/unit/test_services.py"
Task: "Unit tests for utilities in tests/unit/test_utils.py"
Task: "Unit tests for CLI commands in tests/unit/test_cli.py"
```

## Notes
- [P] tasks = different files, no dependencies
- Verify tests fail before implementing
- Commit after each task
- Avoid: vague tasks, same file conflicts
- Follow TDD: Red → Green → Refactor cycle
- Each task should be specific enough for an LLM to complete without additional context

## Task Generation Rules
*Applied during main() execution*

1. **From Contracts**:
   - github-api.yaml → contract test task [P]
   - etl-pipeline.yaml → contract test task [P]
   
2. **From Data Model**:
   - Repository → model creation task [P]
   - Metric → model creation task [P]
   - GrowthRate → model creation task [P]
   - BatchRun → model creation task [P]
   - RepositoryList → model creation task [P]
   
3. **From User Stories**:
   - Extract metrics → integration test [P]
   - Calculate growth rates → integration test [P]
   - Idempotent operations → integration test [P]
   - Rate limiting → integration test [P]
   
4. **Ordering**:
   - Setup → Tests → Models → Services → CLI → Integration → Polish
   - Dependencies block parallel execution

## Validation Checklist
*GATE: Checked by main() before returning*

- [x] All contracts have corresponding tests
- [x] All entities have model tasks
- [x] All tests come before implementation
- [x] Parallel tasks truly independent
- [x] Each task specifies exact file path
- [x] No task modifies same file as another [P] task
