# Custom Pacing Database Schema - ER Diagram

```mermaid
erDiagram
    %% Core Configuration Tables
    PACING_CONFIGURATIONS {
        bigint id PK
        bigint campaign_id
        bigint flight_id
        varchar version
        decimal total_budget
        timestamptz start_at
        timestamptz end_at
        varchar timezone
        timestamptz created_at
        timestamptz updated_at
    }

    BASE_PACING_CONFIGS {
        bigint id PK
        bigint pacing_config_id FK
        varchar mode
        varchar timezone
    }

    BASE_HOURLY_DISTRIBUTIONS {
        bigint id PK
        bigint base_pacing_config_id FK
        smallint hour_of_day
        decimal percentage
    }

    %% Custom Pacing Groups
    CUSTOM_PACING_GROUPS {
        bigint id PK
        bigint pacing_config_id FK
        varchar group_id
        varchar name
        varchar type
        timestamptz start_at
        timestamptz end_at
        decimal budget_value
        decimal budget_percentage
        varchar mode
        timestamptz created_at
    }

    CUSTOM_GROUP_DAY_RESTRICTIONS {
        bigint id PK
        bigint custom_group_id FK
        smallint day_of_week
    }

    %% Daily Patterns
    DAILY_PACING_PATTERNS {
        bigint id PK
        bigint custom_group_id FK
        date pattern_date
        varchar day_type
        decimal budget_percentage
        varchar timezone
        timestamptz created_at
    }

    DAILY_PATTERN_HOURLY_DISTRIBUTIONS {
        bigint id PK
        bigint daily_pattern_id FK
        smallint hour_of_day
        decimal percentage
    }

    %% Default Day Patterns
    DEFAULT_DAY_PATTERNS {
        bigint id PK
        bigint custom_group_id FK
        varchar day_of_week
        decimal budget_percentage
        timestamptz created_at
    }

    DEFAULT_PATTERN_HOURLY_DISTRIBUTIONS {
        bigint id PK
        bigint default_pattern_id FK
        smallint hour_of_day
        decimal percentage
    }

    %% Predefined Groups
    PREDEFINED_GROUP_CONFIGS {
        bigint id PK
        bigint pacing_config_id FK
        varchar group_type
        boolean enabled
        decimal budget_percentage
        varchar pacing_mode
        varchar timezone
    }

    PREDEFINED_GROUP_HOURLY_DISTRIBUTIONS {
        bigint id PK
        bigint predefined_group_id FK
        smallint hour_of_day
        decimal percentage
    }

    %% Validation Rules
    PACING_VALIDATION_RULES {
        bigint id PK
        bigint pacing_config_id FK
        decimal budget_allocation_sum
        boolean overlap_validation
        integer minimum_group_duration
        decimal max_daily_budget_percentage
        decimal min_daily_budget_percentage
        decimal hourly_sum_tolerance
        timestamptz created_at
    }

    %% Relationships
    PACING_CONFIGURATIONS ||--|| BASE_PACING_CONFIGS : "has base config"
    PACING_CONFIGURATIONS ||--o{ CUSTOM_PACING_GROUPS : "contains"
    PACING_CONFIGURATIONS ||--o{ PREDEFINED_GROUP_CONFIGS : "has predefined"
    PACING_CONFIGURATIONS ||--|| PACING_VALIDATION_RULES : "enforces rules"

    BASE_PACING_CONFIGS ||--o{ BASE_HOURLY_DISTRIBUTIONS : "defines hourly"

    CUSTOM_PACING_GROUPS ||--o{ DAILY_PACING_PATTERNS : "has specific dates"
    CUSTOM_PACING_GROUPS ||--o{ DEFAULT_DAY_PATTERNS : "has day defaults"
    CUSTOM_PACING_GROUPS ||--o{ CUSTOM_GROUP_DAY_RESTRICTIONS : "restricted to days"

    DAILY_PACING_PATTERNS ||--o{ DAILY_PATTERN_HOURLY_DISTRIBUTIONS : "hourly breakdown"
    DEFAULT_DAY_PATTERNS ||--o{ DEFAULT_PATTERN_HOURLY_DISTRIBUTIONS : "hourly breakdown"

    PREDEFINED_GROUP_CONFIGS ||--o{ PREDEFINED_GROUP_HOURLY_DISTRIBUTIONS : "hourly breakdown"
```

## Entity Descriptions

### Core Entities

- **PACING_CONFIGURATIONS**: Main configuration entity linking campaigns to their pacing rules
- **BASE_PACING_CONFIGS**: Base pacing mode and settings for the campaign
- **CUSTOM_PACING_GROUPS**: Special date ranges with custom pacing (holidays, events, etc.)

### Pattern Entities

- **DAILY_PACING_PATTERNS**: Specific date-based pacing patterns (Black Friday, Christmas, etc.)
- **DEFAULT_DAY_PATTERNS**: Day-of-week default patterns (Monday, Tuesday, etc.)
- **PREDEFINED_GROUP_CONFIGS**: Standard group configurations (weekends, weekdays)

### Distribution Entities

- **BASE_HOURLY_DISTRIBUTIONS**: Hour-by-hour percentages for base pacing
- **DAILY_PATTERN_HOURLY_DISTRIBUTIONS**: Hourly distributions for specific dates
- **DEFAULT_PATTERN_HOURLY_DISTRIBUTIONS**: Hourly distributions for day-of-week defaults
- **PREDEFINED_GROUP_HOURLY_DISTRIBUTIONS**: Hourly distributions for predefined groups

### Supporting Entities

- **CUSTOM_GROUP_DAY_RESTRICTIONS**: Days of week when custom groups are active
- **PACING_VALIDATION_RULES**: Budget and distribution validation constraints

## Key Relationships

1. **One-to-One**: Each pacing configuration has exactly one base config and validation rules
2. **One-to-Many**: Configurations can have multiple custom groups and predefined groups
3. **Hierarchical**: Custom groups → Daily patterns → Hourly distributions
4. **Fallback Logic**: Daily patterns override day-of-week defaults when present

## Data Flow

1. Campaign/Flight → Pacing Configuration
2. Configuration → Base Pacing + Custom Groups + Predefined Groups
3. Custom Groups → Specific Date Patterns OR Day-of-Week Defaults
4. All patterns → Hourly Distributions for granular control

This design supports the complex holiday season pacing requirements with Black Friday front-loading, Christmas Eve morning focus, and flexible budget allocation across different time periods.
