# Data Model: GitHub Analytics ETL Pipeline

## Core Entities

### Repository
**Purpose**: Represents a GitHub repository with metadata and metrics
**Primary Key**: `id` (auto-increment)
**Unique Constraints**: `owner/name` combination

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INTEGER | PRIMARY KEY | Auto-increment identifier |
| owner | VARCHAR(100) | NOT NULL | GitHub username/organization |
| name | VARCHAR(100) | NOT NULL | Repository name |
| full_name | VARCHAR(200) | NOT NULL, UNIQUE | owner/name combination |
| url | VARCHAR(500) | NOT NULL | GitHub repository URL |
| created_at | TIMESTAMP | NOT NULL | When record was first created |
| updated_at | TIMESTAMP | NOT NULL | When record was last updated |
| is_active | BOOLEAN | DEFAULT TRUE | Whether repository is still being tracked |

### Metric
**Purpose**: Stores time-series data for repository metrics
**Primary Key**: `(repository_id, metric_type, date)`
**Foreign Key**: `repository_id` → `Repository.id`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| repository_id | INTEGER | NOT NULL, FK | Reference to Repository |
| metric_type | VARCHAR(20) | NOT NULL | 'stargazers', 'forks', 'pull_requests' |
| date | DATE | NOT NULL | Date of measurement |
| value | INTEGER | NOT NULL | Metric value at that date |
| created_at | TIMESTAMP | NOT NULL | When record was created |
| updated_at | TIMESTAMP | NOT NULL | When record was last updated |

### GrowthRate
**Purpose**: Stores calculated growth rates for metrics
**Primary Key**: `(repository_id, metric_type, period_type, date)`
**Foreign Key**: `repository_id` → `Repository.id`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| repository_id | INTEGER | NOT NULL, FK | Reference to Repository |
| metric_type | VARCHAR(20) | NOT NULL | 'stargazers', 'forks', 'pull_requests' |
| period_type | VARCHAR(10) | NOT NULL | 'daily' or 'weekly' |
| date | DATE | NOT NULL | Date of calculation |
| growth_rate | DECIMAL(10,4) | NULL | Growth rate percentage (can be NULL for first period) |
| previous_value | INTEGER | NULL | Previous period value for reference |
| current_value | INTEGER | NOT NULL | Current period value |
| created_at | TIMESTAMP | NOT NULL | When record was created |
| updated_at | TIMESTAMP | NOT NULL | When record was last updated |

### BatchRun
**Purpose**: Tracks ETL pipeline execution for audit and debugging
**Primary Key**: `id` (auto-increment)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INTEGER | PRIMARY KEY | Auto-increment identifier |
| started_at | TIMESTAMP | NOT NULL | When batch run started |
| completed_at | TIMESTAMP | NULL | When batch run completed (NULL if failed) |
| status | VARCHAR(20) | NOT NULL | 'running', 'completed', 'failed' |
| repositories_processed | INTEGER | DEFAULT 0 | Number of repositories processed |
| repositories_failed | INTEGER | DEFAULT 0 | Number of repositories that failed |
| error_message | TEXT | NULL | Error details if status is 'failed' |
| configuration_file | VARCHAR(500) | NULL | Path to configuration file used |

### RepositoryList
**Purpose**: User-defined collections of repositories to process
**Primary Key**: `id` (auto-increment)

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INTEGER | PRIMARY KEY | Auto-increment identifier |
| name | VARCHAR(100) | NOT NULL, UNIQUE | User-defined list name |
| description | TEXT | NULL | Optional description |
| created_at | TIMESTAMP | NOT NULL | When list was created |
| updated_at | TIMESTAMP | NOT NULL | When list was last updated |

### RepositoryListEntry
**Purpose**: Links repositories to user-defined lists
**Primary Key**: `(list_id, repository_id)`
**Foreign Keys**: `list_id` → `RepositoryList.id`, `repository_id` → `Repository.id`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| list_id | INTEGER | NOT NULL, FK | Reference to RepositoryList |
| repository_id | INTEGER | NOT NULL, FK | Reference to Repository |
| added_at | TIMESTAMP | NOT NULL | When repository was added to list |

## Relationships

### Repository ↔ Metric
- **One-to-Many**: One repository can have many metric records
- **Cascade Delete**: When repository is deleted, all metrics are deleted
- **Unique Constraint**: (repository_id, metric_type, date) prevents duplicates

### Repository ↔ GrowthRate
- **One-to-Many**: One repository can have many growth rate records
- **Cascade Delete**: When repository is deleted, all growth rates are deleted
- **Unique Constraint**: (repository_id, metric_type, period_type, date) prevents duplicates

### RepositoryList ↔ Repository (via RepositoryListEntry)
- **Many-to-Many**: Lists can contain multiple repositories, repositories can be in multiple lists
- **Cascade Delete**: When list is deleted, entries are deleted; when repository is deleted, entries are deleted

### BatchRun
- **Standalone**: No foreign key relationships
- **Audit Trail**: Tracks all pipeline executions

## Data Validation Rules

### Repository
- `owner` and `name` must not be empty
- `full_name` must be unique across all repositories
- `url` must be a valid GitHub repository URL
- `created_at` and `updated_at` must be valid timestamps

### Metric
- `value` must be non-negative integer
- `date` cannot be in the future
- `metric_type` must be one of: 'stargazers', 'forks', 'pull_requests'
- Combination of (repository_id, metric_type, date) must be unique

### GrowthRate
- `growth_rate` can be NULL for first period of data
- `growth_rate` must be between -100 and 1000 (reasonable growth rate bounds)
- `period_type` must be 'daily' or 'weekly'
- `current_value` must be non-negative
- `previous_value` can be NULL for first period

### BatchRun
- `status` must be one of: 'running', 'completed', 'failed'
- `completed_at` must be NULL if status is 'running'
- `completed_at` must be after `started_at` if not NULL
- `repositories_processed` and `repositories_failed` must be non-negative

## Indexes

### Performance Indexes
```sql
-- Fast lookups by repository and date
CREATE INDEX idx_metric_repo_date ON Metric(repository_id, date);
CREATE INDEX idx_growthrate_repo_date ON GrowthRate(repository_id, date);

-- Fast lookups by metric type
CREATE INDEX idx_metric_type ON Metric(metric_type);
CREATE INDEX idx_growthrate_type ON GrowthRate(metric_type);

-- Fast lookups by period type
CREATE INDEX idx_growthrate_period ON GrowthRate(period_type);

-- Fast repository lookups
CREATE INDEX idx_repository_fullname ON Repository(full_name);
CREATE INDEX idx_repository_active ON Repository(is_active);
```

### Unique Constraints
```sql
-- Prevent duplicate metrics
CREATE UNIQUE INDEX idx_metric_unique ON Metric(repository_id, metric_type, date);

-- Prevent duplicate growth rates
CREATE UNIQUE INDEX idx_growthrate_unique ON GrowthRate(repository_id, metric_type, period_type, date);

-- Prevent duplicate list entries
CREATE UNIQUE INDEX idx_listentry_unique ON RepositoryListEntry(list_id, repository_id);
```

## State Transitions

### Repository States
- **Active**: Repository is being tracked and updated
- **Inactive**: Repository is no longer being tracked (but data is preserved)

### BatchRun States
- **Running**: Pipeline execution in progress
- **Completed**: Pipeline finished successfully
- **Failed**: Pipeline encountered errors and stopped

### Metric States
- **Current**: Latest metric value for a repository
- **Historical**: Previous metric values used for growth calculations

## Data Retention Policies

### Default Retention
- **Metrics**: Keep all historical data (no automatic deletion)
- **Growth Rates**: Keep all calculated growth rates
- **Repositories**: Keep all repository records
- **Batch Runs**: Keep all execution logs

### Optional Cleanup
- Users can implement custom retention policies
- Batch runs older than X days can be archived
- Inactive repositories can be marked for cleanup
- Growth rates can be recalculated from raw metrics if needed
