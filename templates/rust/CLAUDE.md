# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# [PROJECT_NAME] - DEVELOPMENT GUIDE

**Project**: [Brief description of your project]
**Methodology**: Kent Beck's Test-Driven Development (TDD) + Tidy First principles
**Language**: Rust 1.70+
**Test Coverage Target**: >90%

---

## PROJECT OVERVIEW

[PROJECT_NAME] is a [type of application] that provides:

- **[Feature 1]**: [Description]
- **[Feature 2]**: [Description]
- **[Feature 3]**: [Description]

### Quick Architecture

```
[Draw your architecture diagram here]
Example:
Client → HTTP Server → Router → Handler → Database/Service → Response
```

**Key Insight**: [What makes your architecture unique or important to understand]

---

## DEVELOPMENT COMMANDS

### Build & Test

```bash
# Build the project
cargo build

# Build release binary
cargo build --release

# Run all tests
cargo test

# Run only unit tests
cargo test --lib

# Run only integration tests
cargo test --test '*'

# Run specific test by name
cargo test [test_name]

# Run tests with output visible
cargo test -- --nocapture

# Run fast tests only (skip slow e2e)
cargo test --lib && cargo test --test integration_*
```

### Code Quality

```bash
# Lint (must pass before commit)
cargo clippy --all-targets --all-features -- -D warnings

# Format code (must pass before commit)
cargo fmt --all

# Check formatting without applying
cargo fmt --check

# Test coverage report (requires cargo-tarpaulin)
cargo tarpaulin --out Html --output-dir coverage

# Security audit (requires cargo-audit)
cargo audit
```

### Running the Application

```bash
# Run with default configuration
cargo run

# Run with custom config file
cargo run -- --config config.yaml

# Run with environment variables
ENV_VAR=value cargo run

# Run in release mode
cargo run --release
```

---

## CODE ARCHITECTURE

### Module Structure

```
src/
├── main.rs           # Application entry point
├── lib.rs            # Library root, public API
├── config/           # Configuration loading and validation
│   └── mod.rs
├── [module1]/        # [Description of module 1]
│   └── mod.rs
├── [module2]/        # [Description of module 2]
│   └── mod.rs
├── [module3]/        # [Description of module 3]
│   └── mod.rs
└── error.rs          # Error types and handling
```

### Key Design Principles

**1. [Principle 1 Name]**

- [Description]
- [Why it matters]

**2. [Principle 2 Name]**

- [Description]
- [Why it matters]

**3. [Principle 3 Name]**

- [Description]
- [Why it matters]

---

## TDD WORKFLOW WITH PLAN.MD

### Starting a New Phase

Before implementing tests for a new phase:

1. Ensure you're on updated `main`: `git checkout main && git pull`
2. Create a feature branch: `git checkout -b feature/phaseX-description`
3. Now you're ready to start the TDD cycle

### The "Go" Command

When you see "go" from the user:

1. Read `plan.md` to find the next unmarked test `[ ]`
2. Implement the test (Red phase - watch it fail)
3. Write minimum code to pass (Green phase)
4. Refactor if needed (keep tests green)
5. Mark test `[x]` in plan.md
6. Commit with appropriate prefix
7. Wait for next "go"
8. **When phase is complete**: Push branch and create PR for review

### Test Execution Strategy

- **Red Phase**: Write failing test first
- **Green Phase**: Minimum code to pass
- **Refactor Phase**: Improve structure while tests stay green
- **Commit**: Mark test complete, commit with prefix

### Example Test Progression (from plan.md)

```
Phase 1: Foundation
[ ] Test: Cargo project compiles without errors
[ ] Test: Basic dependency imports work
...

Phase 2: Core Functionality
[ ] Test: [Your first core feature test]
[ ] Test: [Your second core feature test]
...
```

---

## CORE DEVELOPMENT PRINCIPLES

- Always follow the TDD cycle: **Red → Green → Refactor**
- Write the simplest failing test first
- Implement the minimum code needed to make tests pass
- Refactor only after tests are passing
- Follow Beck's "Tidy First" approach by separating structural changes from behavioral changes
- Maintain high code quality throughout development
- Prioritize user experience and clarity in all implementations

---

## TDD METHODOLOGY GUIDANCE

- Start by writing a failing test that defines a small increment of functionality
- Use meaningful test names that describe behavior (e.g., `test_user_can_login_with_valid_credentials`)
- Make test failures clear and informative with descriptive assertion messages
- Write just enough code to make the test pass - no more
- Once tests pass, consider if refactoring is needed
- Repeat the cycle for new functionality
- When fixing a defect:
  1. First write an API-level failing test that demonstrates the bug
  2. Then write the smallest possible test that replicates the problem
  3. Finally, implement the fix to make both tests pass

---

## TIDY FIRST APPROACH

Separate all changes into two distinct types:

### 1. STRUCTURAL CHANGES

Rearranging code without changing behavior:

- Renaming variables, methods, or modules for clarity
- Extracting methods or functions
- Moving code to more appropriate locations
- Reorganizing imports or dependencies
- Reformatting code

### 2. BEHAVIORAL CHANGES

Adding or modifying actual functionality:

- Implementing new features
- Fixing bugs that change program behavior
- Modifying algorithms or logic
- Adding new dependencies that change behavior

### Critical Rules:

- **Never mix structural and behavioral changes in the same commit**
- **Always make structural changes first** when both are needed
- Validate structural changes do not alter behavior by running tests before and after
- If a structural change breaks tests, revert and investigate

---

## BRANCHING STRATEGY

### Golden Rule: Never Commit Directly to Main

- **NEVER commit directly to the `main` branch** - No exceptions
- **Always create a feature branch** for new implementation
- Feature branches should be created from the latest `main`

### Branch Naming Convention

```
feature/[phase]-[brief-description]
fix/[issue-number]-[brief-description]
refactor/[brief-description]
```

**Examples:**
```bash
feature/phase1-foundation-setup
feature/phase2-core-types
feature/phase3-authentication
fix/42-validation-error-handling
refactor/extract-config-module
```

### Branch Workflow

```bash
# Start new feature (always from updated main)
git checkout main
git pull origin main
git checkout -b feature/phase1-foundation-setup

# Work on the feature with regular commits
# ... make changes ...
git add .
git commit -m "[BEHAVIORAL] Add configuration loading"

# Push feature branch regularly
git push origin feature/phase1-foundation-setup
```

### Pull Request After Each Phase

After completing all tests in a phase:

1. **Ensure all quality gates pass** (tests, clippy, fmt)
2. **Push your feature branch** to the remote repository
3. **Create a Pull Request (PR)** for review
4. **PR Title Format**: `[Phase X] Brief description of the phase`
5. **PR Description** should include:
   - Summary of changes
   - List of completed tests from plan.md
   - Any design decisions or trade-offs made
   - Screenshots or examples if applicable
6. **Wait for review and approval** before merging
7. **Squash merge** to main (or as per team convention)
8. **Delete the feature branch** after merge
9. **Start next phase** on a new feature branch

**Example PR workflow:**
```bash
# After completing Phase 1
git push origin feature/phase1-foundation-setup

# Create PR via GitHub/GitLab UI or CLI
gh pr create --title "[Phase 1] Foundation Setup" \
  --body "## Summary
- Project compiles successfully
- Dependencies configured
- Basic configuration loading implemented

## Completed Tests
- [x] Cargo project compiles without errors
- [x] Basic dependency imports work
- [x] Application entry point exists and runs
- [x] Can load configuration from YAML file
..."

# After PR is approved and merged
git checkout main
git pull origin main
git branch -d feature/phase1-foundation-setup
git checkout -b feature/phase2-core-types
```

---

## COMMIT DISCIPLINE

Only commit when:

1. **ALL tests are passing** - No exceptions
2. **ALL compiler/linter warnings have been resolved** - Zero warnings policy
3. **Code is properly formatted** - Run `cargo fmt` before commit
4. **The change represents a single logical unit of work** - One concept per commit
5. **Commit messages clearly state** whether the commit contains structural or behavioral changes
6. **You are on a feature branch** - Never on main

### Commit Message Format:

```
[STRUCTURAL] Extract validation logic into separate method
[BEHAVIORAL] Add support for JSON input format
[BEHAVIORAL] Fix authentication token expiration handling
[STRUCTURAL] Rename UserData to UserProfile for clarity
[DOCS] Update README with installation instructions
[TEST] Add missing tests for edge cases
[CHORE] Update dependencies to latest versions
```

Use small, frequent commits rather than large, infrequent ones. Each commit should tell a story.

---

## CODE QUALITY STANDARDS

### General Standards

- **Eliminate duplication ruthlessly** - DRY principle applied consistently
- **Express intent clearly** through naming and structure - Code should read like prose
- **Make dependencies explicit** - No hidden coupling
- **Keep methods small** and focused on a single responsibility - SRP always
- **Minimize state and side effects** - Prefer pure functions when possible
- **Use the simplest solution** that could possibly work - YAGNI principle
- **Document why, not what** - The code shows what; comments explain why

### Rust-Specific Quality Standards

- Use `Result<T, E>` for error handling (no panics in production code)
- Prefer `&str` over `String` for function parameters when ownership not needed
- Use `impl Trait` or generics to avoid dynamic dispatch when possible
- Leverage Rust's type system for correctness (newtype pattern for validation)
- Write idiomatic Rust (follow clippy suggestions)
- Prefer `thiserror` for library errors and `anyhow` for application errors
- Use `#[must_use]` for functions where ignoring the return value is likely a bug
- Implement `Debug`, `Clone`, and other standard traits where appropriate
- Use `cfg(test)` modules for test-only code
- Prefer `const` and `static` for compile-time constants

### Error Handling Best Practices

```rust
// Define custom error types with thiserror
#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("Configuration error: {0}")]
    Config(String),
    
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Validation failed: {0}")]
    Validation(String),
}

// Use Result for fallible operations
pub fn do_something() -> Result<Output, AppError> {
    // ...
}
```

---

## REFACTORING GUIDELINES

- **Refactor only when tests are passing** (in the "Green" phase)
- **Use established refactoring patterns** with their proper names:
  - Extract Method/Function
  - Rename Variable/Function/Module
  - Move Method/Function
  - Extract Module
  - Inline Method/Function
  - Replace Conditional with Polymorphism
  - Introduce Parameter Object
- **Make one refactoring change at a time** - Small, safe steps
- **Run tests after each refactoring step** - Continuous validation
- **Prioritize refactorings that**:
  - Remove duplication
  - Improve clarity and readability
  - Reduce complexity
  - Make future changes easier

---

## TESTING STRATEGY

### Test Pyramid

```
     /\
    /  \     E2E Tests (5%) - Full application tests
   /____\
  /      \   Integration Tests (15%) - Component interactions
 /________\
/          \ Unit Tests (80%) - Individual functions
```

### Test Levels

**Unit Tests** (>90% coverage target)

- Individual functions and methods
- Fast execution (<1s total)
- No external dependencies (use mocks/stubs)
- Test behavior, not implementation

**Integration Tests** (all critical paths)

- Component interactions
- May use test doubles or in-memory services
- Moderate execution time (<10s total)

**End-to-End Tests** (main workflows)

- Full application stack
- Slow but comprehensive
- Mark with `#[ignore]` for normal test runs
- Run before releases

### Test File Organization

```
tests/
├── unit/              # Fast unit tests
│   ├── [module1]_test.rs
│   ├── [module2]_test.rs
│   └── [module3]_test.rs
├── integration/       # Component integration
│   ├── [flow1]_test.rs
│   └── [flow2]_test.rs
└── e2e/              # Full stack tests
    └── [scenario]_test.rs
```

### Testing Best Practices

- Keep tests fast - slow tests kill TDD rhythm
- Make tests independent - no test should depend on another
- Use test doubles (mocks, stubs, fakes) judiciously
- Test behavior, not implementation details
- Use descriptive test names that explain the scenario
- Arrange-Act-Assert (AAA) pattern for test structure

### Example Test Structure

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_function_does_expected_thing_when_given_valid_input() {
        // Arrange
        let input = create_valid_input();
        
        // Act
        let result = function_under_test(input);
        
        // Assert
        assert_eq!(result, expected_output());
    }
    
    #[test]
    fn test_function_returns_error_when_given_invalid_input() {
        // Arrange
        let input = create_invalid_input();
        
        // Act
        let result = function_under_test(input);
        
        // Assert
        assert!(result.is_err());
        assert!(matches!(result.unwrap_err(), AppError::Validation(_)));
    }
}
```

---

## DEVELOPMENT RHYTHM

Always write one test at a time, make it run, then improve structure. Always run all tests (except explicitly marked long-running tests) after each change.

**The rhythm is:**

1. Add a test (Red)
2. Make it pass (Green)
3. Clean up (Refactor)
4. Commit
5. Repeat

This rhythm should become automatic, a comfortable cycle that produces clean, well-tested code.

---

## QUALITY GATES (Must Pass Before Commit)

```bash
# All must succeed:
git branch --show-current | grep -v '^main$'     # ✅ Not on main branch
cargo test                                        # ✅ All tests passing
cargo clippy --all-targets --all-features -- -D warnings  # ✅ No warnings
cargo fmt --check                                 # ✅ Code formatted
# Coverage >90% (check with cargo tarpaulin)
```

**Never commit when:**

- You are on the `main` branch
- Any test is failing
- Clippy shows any warnings
- Code is not formatted
- Mixing structural and behavioral changes

**Never merge to main without:**

- A Pull Request
- Passing CI checks
- Code review approval

---

## COMMON PATTERNS

### Configuration Loading

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
pub struct Config {
    pub server: ServerConfig,
    pub database: DatabaseConfig,
}

impl Config {
    pub fn load(path: &str) -> Result<Self, ConfigError> {
        let content = std::fs::read_to_string(path)?;
        let config: Config = serde_yaml::from_str(&content)?;
        config.validate()?;
        Ok(config)
    }
    
    fn validate(&self) -> Result<(), ConfigError> {
        // Validation logic
        Ok(())
    }
}
```

### Builder Pattern

```rust
#[derive(Default)]
pub struct RequestBuilder {
    method: Option<Method>,
    url: Option<String>,
    headers: HashMap<String, String>,
}

impl RequestBuilder {
    pub fn new() -> Self {
        Self::default()
    }
    
    pub fn method(mut self, method: Method) -> Self {
        self.method = Some(method);
        self
    }
    
    pub fn url(mut self, url: impl Into<String>) -> Self {
        self.url = Some(url.into());
        self
    }
    
    pub fn build(self) -> Result<Request, BuildError> {
        Ok(Request {
            method: self.method.ok_or(BuildError::MissingMethod)?,
            url: self.url.ok_or(BuildError::MissingUrl)?,
            headers: self.headers,
        })
    }
}
```

### Repository Pattern

```rust
#[async_trait]
pub trait UserRepository {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, RepoError>;
    async fn save(&self, user: &User) -> Result<(), RepoError>;
    async fn delete(&self, id: &str) -> Result<(), RepoError>;
}

pub struct PostgresUserRepository {
    pool: PgPool,
}

#[async_trait]
impl UserRepository for PostgresUserRepository {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, RepoError> {
        // Implementation
    }
    // ...
}
```

---

## DEPENDENCIES (Cargo.toml)

### Recommended Dependencies

```toml
[dependencies]
# Async runtime
tokio = { version = "1", features = ["full"] }

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"
serde_yaml = "0.9"

# Error handling
thiserror = "1"
anyhow = "1"

# Logging
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }

# CLI (if needed)
clap = { version = "4", features = ["derive"] }

# HTTP (if needed)
reqwest = { version = "0.11", features = ["json"] }
axum = "0.7"  # or actix-web, warp, etc.

[dev-dependencies]
# Testing
mockall = "0.12"
proptest = "1"
tokio-test = "0.4"
assert_matches = "1"
```

---

## WHEN IN DOUBT

- Write a test first
- Make the smallest possible change
- Keep tests passing
- Commit frequently with clear prefixes
- Consult `plan.md` for the next test to implement
- Review `spec.md` for requirements clarification
- Check `docs/` for architecture details

---

## PERFORMANCE TARGETS

| Metric                | Target        | How to Verify                |
| --------------------- | ------------- | ---------------------------- |
| [Metric 1]            | [Target]      | [Verification method]        |
| [Metric 2]            | [Target]      | [Verification method]        |
| [Metric 3]            | [Target]      | [Verification method]        |
| Startup time          | <500ms        | `time cargo run --release`   |
| Memory usage          | <100MB        | Monitor with `htop` or `top` |

---

## DOCUMENTATION RESOURCES

- **README.md** - Project overview, quick start, features
- **spec.md** - Complete technical specification
- **plan.md** - TDD implementation plan with tests
- **docs/** - Additional documentation
  - **ARCHITECTURE.md** - System architecture details
  - **API.md** - API documentation
  - **DEPLOYMENT.md** - Deployment guide

---

## WORKFLOW SUMMARY

```
┌─────────────────────────────────────────────────────┐
│ PHASE START:                                        │
│ 1. Create feature branch from main                  │
│    git checkout -b feature/phaseX-description       │
│                                                     │
│ TDD CYCLE (repeat for each test in phase):          │
│ 2. User says "go"                                   │
│ 3. Read plan.md, find next [ ] test                 │
│ 4. Write failing test (Red)                         │
│ 5. Write minimum code to pass (Green)               │
│ 6. Refactor if needed (keep green)                  │
│ 7. Run cargo test, clippy, fmt                      │
│ 8. Mark test [x] in plan.md                         │
│ 9. Commit with [BEHAVIORAL] or [STRUCTURAL] prefix  │
│ 10. Repeat until phase complete                     │
│                                                     │
│ PHASE END:                                          │
│ 11. Push feature branch                             │
│ 12. Create Pull Request for review                  │
│ 13. Address review feedback                         │
│ 14. Merge to main after approval                    │
│ 15. Start next phase on new branch                  │
└─────────────────────────────────────────────────────┘
```

Follow this process precisely, always prioritizing clean, well-tested code over quick implementation. **Quality is not negotiable.**

---

**Ready to start? Say "go" and let's implement the next test!**
