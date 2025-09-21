# FaxChex - AI Coding Instructions

## Project Overview
FaxChex is an LLM prompting engine with fact-checking capabilities, designed to serve both web and mobile frontends. Users paste text (claims, discussions) into the application, which then uses LLM APIs to fact-check the content and return results. Currently in early development as a minimal Rust project.

## Project Structure
- **`src/main.rs`**: Entry point containing basic "Hello, world!" implementation
- **`Cargo.toml`**: Project manifest using Rust 2024 edition
- **`target/`**: Cargo build artifacts (ignored in git)

## Architecture Goals
- **Core Engine**: Accept user text input and send to local/free LLM APIs for fact-checking
- **API Layer**: REST API to serve web and mobile frontends  
- **Local-First**: Use Ollama for local LLM inference (completely free, no limits)
- **Data Storage**: Cache fact-check results and track request history
- **Fallback Options**: Support for free tier APIs (Groq, Hugging Face) when needed

## Development Workflow

### Building and Running
```bash
# Build the project
cargo build

# Run the application
cargo run

# Build for production
cargo build --release
```

### Code Organization Patterns
- Currently single-file application in `src/main.rs`
- Follow standard Rust project structure as the codebase grows:
  - `src/lib.rs` for library code
  - `src/api/` for axum web API endpoints
  - `src/llm/` for LLM integration and prompting logic
  - `src/factcheck/` for fact-checking engine and text processing
  - `src/storage/` for data persistence and caching
  - `src/config/` for application configuration

### Key Conventions
- **Rust Edition**: Uses 2024 edition (latest)
- **Async Runtime**: Uses `tokio` for all async operations
- **Web Framework**: Uses `axum` for REST API endpoints
- **Error Handling**: Uses `anyhow` for error propagation with `?` operator
- **JSON Handling**: Uses `serde` + `serde_json` for all API serialization
- **Logging**: Uses `tracing` for structured logging throughout
- **Environment**: Uses `dotenvy` for loading API keys and configuration

## Development Guidelines

### When Adding Features
1. Keep the minimal nature of the project in mind
2. Use standard Rust idioms and patterns
3. Add dependencies judiciously via `Cargo.toml`
4. Consider whether functionality belongs in `main.rs` or separate modules

### Testing Strategy
- Add unit tests with `#[cfg(test)]` modules
- Use `cargo test` for running tests
- Consider integration tests in `tests/` directory as project grows

### Code Style
- Use `cargo fmt` for consistent formatting
- Run `cargo clippy` for linting suggestions
- Follow Rust naming conventions (snake_case for functions/variables, PascalCase for types)

## Future Architecture Considerations
As the project grows, consider:
- Modular architecture with separate modules for different concerns
- Configuration management (potentially with `config` or `clap` crates)
- Error handling with custom error types
- Logging framework (e.g., `log` + `env_logger`)

## Recommended Crate Categories
When adding dependencies, prioritize crates in these areas:
- **Async Runtime**: `tokio` for concurrent LLM API calls
- **HTTP Client**: `reqwest` for external API integration
- **Web Framework**: `axum` for serving frontend APIs
- **Serialization**: `serde` + `serde_json` for API data handling
- **Database**: `sqlx` for async database operations
- **Fact-checking**: `scraper` for web content extraction
- **Error Handling**: `anyhow` or `thiserror` for robust error management
- **Logging**: `tracing` for structured logging and observability

## Current Dependencies
The project currently includes these essential crates:
- `tokio` - Async runtime with full feature set
- `axum` - Modern web framework for API endpoints
- `reqwest` - HTTP client for API integration
- `ollama-rs` - Local LLM integration via Ollama (free, unlimited)
- `serde` + `serde_json` - JSON serialization for API data
- `anyhow` - Simplified error handling
- `tracing` + `tracing-subscriber` - Structured logging
- `dotenvy` - Environment variable loading
- `uuid` - Unique identifier generation