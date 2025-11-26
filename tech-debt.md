---
argument-hint: "[path|--full]"
description: "Analyze codebase for technical debt and complexity"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Analyze the current directory for technical debt indicators.

**Usage:** `/tech-debt [target]`

**Examples:**

- `/tech-debt` - Analyze current directory
- `/tech-debt src/` - Analyze specific directory
- `/tech-debt src/auth/login.ts` - Analyze specific file
- `/tech-debt --full` - Comprehensive analysis (slower)

**Workflow:**

1. Scan for complexity hotspots (long functions, deep nesting)
2. Detect code duplication patterns
3. Identify large files and god classes
4. Find outdated patterns and TODO/FIXME comments
5. Generate prioritized remediation report

Proceed with analysis of current directory.

---

**If `$ARGUMENTS` is provided:**

Analyze the specified path for technical debt indicators and code quality issues.

## Configuration

- **Target**: `$ARGUMENTS` (directory, file, or `--full` for deep analysis)

## Steps

1. **Identify Codebase Structure**
   - Detect primary language(s)
   - Find source directories (exclude node_modules, vendor, etc.)
   - Count total files and lines of code

2. **Complexity Analysis**

   **Cyclomatic Complexity** - Count decision points:
   - `if`, `else`, `switch`, `case`
   - `for`, `while`, `do`
   - `&&`, `||`, `?:`
   - `catch`, `throw`

   Flag functions with complexity > 10 (high), > 20 (critical).

   **Cognitive Complexity** - Measure understandability:
   - Nested structures add exponentially
   - Breaks in linear flow (early returns, continues)
   - Recursion

3. **Code Duplication Detection**

   Search for:
   - Identical code blocks (copy-paste)
   - Similar structures with minor variations
   - Repeated patterns across files

   ```bash
   # Find potential duplicates by searching for repeated unique lines
   sort file.ext | uniq -d | head -20
   ```

   Flag if duplication > 5% of codebase.

4. **Size Metrics**

   **Long Functions** (smell: "Long Method"):
   - Warning: > 50 lines
   - Critical: > 100 lines

   **Large Files** (smell: "God Class"):
   - Warning: > 300 lines
   - Critical: > 500 lines

   **Deep Nesting**:
   - Warning: > 3 levels
   - Critical: > 5 levels

   **Parameter Count**:
   - Warning: > 4 parameters
   - Critical: > 7 parameters

5. **Code Smell Detection**

   Search for patterns indicating debt:
   - `TODO`, `FIXME`, `HACK`, `XXX` comments
   - `@deprecated` annotations
   - Empty catch blocks
   - Magic numbers (unexplained numeric literals)
   - Long parameter lists
   - Feature envy (excessive use of another class's data)

6. **Dependency Analysis**

   - Check for circular dependencies
   - Identify tightly coupled modules
   - Find unused imports/dependencies

7. **Generate Report**

   ```markdown
   # Technical Debt Analysis

   **Scanned**: 150 files, 12,500 lines
   **Language**: TypeScript

   ## Summary

   | Metric | Value | Status |
   |--------|-------|--------|
   | Avg Cyclomatic Complexity | 8.2 | OK |
   | Max Cyclomatic Complexity | 45 | CRITICAL |
   | Code Duplication | 3.2% | OK |
   | Long Functions (>50 lines) | 12 | WARNING |
   | Large Files (>300 lines) | 5 | WARNING |
   | TODO/FIXME Count | 23 | INFO |

   ## Critical Issues (Fix First)

   ### 1. `src/services/payment.ts` - Complexity: 45
   - Function `processPayment()` at line 120
   - 15 nested conditions, handles too many cases
   - **Recommendation**: Extract into strategy pattern

   ### 2. `src/utils/helpers.ts` - 650 lines
   - God file with unrelated utilities
   - **Recommendation**: Split by domain (string, date, validation)

   ## High Priority

   ### Long Functions
   | File | Function | Lines | Complexity |
   |------|----------|-------|------------|
   | auth.ts | validateUser | 85 | 12 |
   | api.ts | handleRequest | 120 | 18 |

   ### Duplication Detected
   - `src/api/users.ts:45-60` duplicates `src/api/posts.ts:30-45`
   - **Recommendation**: Extract to shared utility

   ## Technical Debt Items (from comments)

   - [ ] TODO: Refactor authentication flow (auth.ts:23)
   - [ ] FIXME: Race condition in cache (cache.ts:89)
   - [ ] HACK: Workaround for API bug (api.ts:156)

   ## Recommendations

   1. **Immediate**: Refactor `processPayment()` - highest complexity
   2. **This Sprint**: Split `helpers.ts` into domain modules
   3. **Backlog**: Address 12 long functions systematically
   4. **Process**: Add complexity checks to CI pipeline
   ```

8. **Prioritization**

   Rank issues by:
   - **Severity**: Critical > High > Medium > Low
   - **Change Frequency**: Files changed often should be fixed first
   - **Business Impact**: Core functionality over edge features

## Thresholds

| Metric | OK | Warning | Critical |
|--------|-----|---------|----------|
| Cyclomatic Complexity | < 10 | 10-20 | > 20 |
| Function Length | < 50 | 50-100 | > 100 |
| File Length | < 300 | 300-500 | > 500 |
| Nesting Depth | < 4 | 4-5 | > 5 |
| Parameters | < 5 | 5-7 | > 7 |
| Duplication | < 5% | 5-10% | > 10% |

## Notes

- This is a heuristic analysis, not a replacement for tools like SonarQube
- Some complexity is unavoidable - focus on the worst offenders
- Consider business context when prioritizing fixes
- Track metrics over time to measure improvement
