# GitHub Analytics ETL Pipeline

A comprehensive batch ETL pipeline for extracting, transforming, and analyzing GitHub repository metrics including stargazers, forks, and pull requests with daily and weekly growth rate calculations.

## 🚀 Overview

This project provides a robust, idempotent ETL pipeline that:
- Extracts metrics from GitHub repositories via REST API
- Calculates daily and weekly growth rates for key metrics
- Stores data in SQLite for persistence and analysis
- Handles API rate limits gracefully with exponential backoff
- Supports batch processing of 10-1000 repositories
- Outputs structured data in CSV and JSON formats

## 📁 Repository Structure

### Documentation
```
specs/001-github-analytics-build/
├── spec.md                    # Feature specification
├── plan.md                    # Implementation plan
├── research.md                # Technology research and decisions
├── data-model.md              # Database schema and entities
├── quickstart.md             # User guide and examples
├── tasks.md                   # Implementation task breakdown
└── contracts/
    ├── github-api.yaml        # GitHub API OpenAPI specification
    └── etl-pipeline.yaml      # ETL pipeline API contracts
```

### Source Code (Planned)
```
src/
├── models/                    # Data models
│   ├── repository.py
│   ├── metric.py
│   ├── growth_rate.py
│   ├── batch_run.py
│   └── repository_list.py
├── services/                  # Business logic
│   ├── github_api.py
│   ├── etl_pipeline.py
│   ├── rate_limiter.py
│   └── data_processor.py
├── cli/                       # Command-line interface
│   ├── commands/
│   │   ├── extract.py
│   │   ├── transform.py
│   │   ├── load.py
│   │   └── run_batch.py
│   └── main.py
└── utils/                     # Utilities
    ├── config.py
    ├── database.py
    └── output.py

tests/                         # Test suite
├── contract/                  # API contract tests
├── integration/               # Integration tests
└── unit/                     # Unit tests

data/                         # SQLite database
output/                       # Generated reports
config/                       # Configuration files
```

## 🎯 Key Features

### Core Capabilities
- **Batch Processing**: Process multiple repositories in configurable batches
- **Idempotent Operations**: Safe to run multiple times without duplicates
- **Rate Limit Handling**: Exponential backoff with jitter for GitHub API
- **Growth Rate Calculations**: Daily and weekly growth rate analysis
- **Multiple Output Formats**: CSV, JSON, and Parquet support
- **Comprehensive Logging**: Detailed error reporting and audit trails

### Data Model
- **Repository**: GitHub repository metadata and tracking status
- **Metric**: Time-series data for stargazers, forks, and pull requests
- **GrowthRate**: Calculated daily and weekly growth percentages
- **BatchRun**: ETL execution tracking and audit logs
- **RepositoryList**: User-defined repository collections

### API Integration
- **GitHub REST API v4**: Authenticated access with 5000 requests/hour limit
- **Rate Limiting**: Intelligent backoff strategies
- **Error Handling**: Graceful degradation with detailed error reporting
- **Data Validation**: Comprehensive input validation and sanitization

## 🛠 Technology Stack

### Core Dependencies
- **Python 3.11+**: Modern Python with type hints
- **requests**: HTTP client for GitHub API
- **pandas**: Data manipulation and time-series calculations
- **sqlite3**: Built-in database for persistence
- **python-dateutil**: Date parsing and manipulation

### Development Tools
- **pytest**: Testing framework with mocking
- **black**: Code formatting
- **flake8**: Linting and style checking
- **mypy**: Static type checking

### Optional Dependencies
- **tqdm**: Progress bars for long operations
- **pyyaml**: Configuration file parsing
- **click**: CLI interface framework

## 📊 Usage Examples

### Basic ETL Pipeline
```bash
# Run complete ETL pipeline
python -m github_analytics run-batch \
  --list popular_repos \
  --start-date 2024-01-01 \
  --end-date 2024-12-19 \
  --output results.csv
```

### Extract Metrics Only
```bash
# Extract metrics without growth calculations
python -m github_analytics extract \
  --list popular_repos \
  --date 2024-12-19 \
  --output metrics.json
```

### Calculate Growth Rates
```bash
# Calculate growth rates from existing data
python -m github_analytics transform \
  --input metrics.json \
  --periods daily weekly \
  --output growth_rates.csv
```

## 📈 Output Formats

### CSV Output
```csv
repository,metric_type,date,value,growth_rate_daily,growth_rate_weekly
microsoft/vscode,stargazers,2024-12-19,150000,0.5,2.1
microsoft/vscode,forks,2024-12-19,25000,0.2,1.8
```

### JSON Output
```json
{
  "batch_run_id": 1,
  "timestamp": "2024-12-19T10:30:00Z",
  "repositories_processed": 5,
  "data": [
    {
      "repository": "microsoft/vscode",
      "metrics": {
        "stargazers": {
          "value": 150000,
          "growth_rate_daily": 0.5,
          "growth_rate_weekly": 2.1
        }
      }
    }
  ]
}
```

## 🔧 Configuration

### GitHub API Setup
1. Create GitHub Personal Access Token
2. Configure `config.yaml` with token and settings
3. Define repository lists in `repositories.yaml`

### Example Configuration
```yaml
# config.yaml
github:
  token: "your_github_token_here"
  rate_limit_delay: 1

pipeline:
  batch_size: 10
  retry_attempts: 3
  output_format: "csv"

database:
  path: "data/analytics.db"
  backup_enabled: true
```

## 🧪 Testing Strategy

### Test Coverage
- **Contract Tests**: GitHub API and ETL pipeline contracts
- **Integration Tests**: Full pipeline, database operations, rate limiting
- **Unit Tests**: Models, services, utilities, CLI commands
- **Performance Tests**: Large repository lists and memory usage

### Test Execution
```bash
# Run all tests
pytest

# Run specific test categories
pytest tests/contract/
pytest tests/integration/
pytest tests/unit/

# Run with coverage
pytest --cov=src tests/
```

## 📋 Implementation Status

### Completed
- ✅ Feature specification and requirements
- ✅ Technology research and architecture decisions
- ✅ Database schema and data model
- ✅ API contracts and interfaces
- ✅ User guide and quickstart documentation
- ✅ Comprehensive task breakdown (43 tasks)

### In Progress
- 🔄 Implementation following TDD approach
- 🔄 Test-driven development with failing tests first
- 🔄 Parallel task execution for efficiency

### Planned
- 📅 Core model implementation
- 📅 Service layer development
- 📅 CLI interface creation
- 📅 Integration and polish phases

## 🚀 Getting Started

1. **Review Documentation**: Start with `specs/001-github-analytics-build/quickstart.md`
2. **Understand Architecture**: Read `specs/001-github-analytics-build/plan.md`
3. **Follow Implementation**: Use `specs/001-github-analytics-build/tasks.md`
4. **Run Tests**: Ensure all tests pass before implementation
5. **Build Incrementally**: Follow TDD red-green-refactor cycle

## 📚 Documentation

- **Specification**: `specs/001-github-analytics-build/spec.md`
- **Implementation Plan**: `specs/001-github-analytics-build/plan.md`
- **Technology Research**: `specs/001-github-analytics-build/research.md`
- **Data Model**: `specs/001-github-analytics-build/data-model.md`
- **Quickstart Guide**: `specs/001-github-analytics-build/quickstart.md`
- **Task Breakdown**: `specs/001-github-analytics-build/tasks.md`

## 🤝 Contributing

This project follows a structured development approach:
1. **TDD First**: Write failing tests before implementation
2. **Parallel Development**: Execute independent tasks simultaneously
3. **Incremental Progress**: Commit after each completed task
4. **Quality Gates**: Ensure all tests pass before proceeding

## 📄 License

This project is part of the spec-kit-playground test environment for demonstrating structured software development methodologies.

---

**Branch**: `001-github-analytics-build`  
**Status**: Ready for implementation  
**Next Step**: Execute tasks from `specs/001-github-analytics-build/tasks.md`
