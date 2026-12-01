# Repository Guidelines

## Scoop Manifest Conventions

### GitHub `checkver` Rate-Limit Prevention

- Prefer `"checkver": "github"` or `"checkver": { "github": "..." }` over `"checkver": { "url": "https://api.github.com/..." }`.
- In Scoop's `bin/checkver.ps1`, the `Authorization: token $GitHubToken` header is only attached in the `checkver.github` code path. Using `checkver.url` with `https://api.github.com/...` sends unauthenticated requests even in GitHub Actions (hitting the 60 req/hr shared runner IP limit).
- If you need to query the GitHub Releases API with custom `jsonpath` or `regex` (for example, extracting version info from asset URLs instead of `tag_name`), set `"github"` directly to `https://api.github.com/repos/<owner>/<repo>/releases/latest` (or `/releases`) alongside `"jsonpath"` and `"regex"`.

### File Formatting

- All non-YAML text files (including `bucket/*.json` and `*.md`) must use **CRLF** (`\r\n`) line endings, UTF-8 without BOM, 4-space indentation for JSON, no trailing whitespace, and end with a newline (enforced by CI via `bin/test.ps1`).
