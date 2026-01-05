# AI Training Data Creation Rules & Constraints

## 1. Core Mandate: Zero False Negatives / Zero False Positives
The highest priority constraint for this project is ensuring the alignment between the Issue Description and the Test Suite.

*   **ZERO FALSE NEGATIVES**: The Issue Description must contain **all** necessary information to pass the tests. If an agent correctly implements the description but fails the tests, the description is defective.
*   **ZERO FALSE POSITIVES**: The Test Suite must verify all requirements stated in the Issue Description. If an agent passes tests with an incorrect solution, the tests are defective.

## 2. Issue Description Rules
The Issue Description is the primary input for the AI agent.

*   **Completeness**: Must include all information required to pass the `_oracle` tests without guesswork.
*   **Explicit Interfaces**: You must explicitly name functions, classes, arguments, and file paths if the tests directly import or call them.
*   **Imports**: Specify where new functionality should be importable from if the tests expect specific import paths.
*   **Behavioral Focus**: Describe *what* the code should do. Only describe *how* (implementation details) if the tests specifically verify internal implementation (e.g., mocking internal calls).
*   **Style**: Write in a natural, human style (like a GitHub issue).
*   **Regression**: Mention requirements covered by the regression test suite (e.g., "ensure existing functionality X is not broken").

## 3. Test Patch Rules
The Test Patch is used to judge the agent's solution.

*   **Isolation**: Tests must be separated from the Fix Patch.
*   **Naming Convention**: All test files in the Test Patch must have `_oracle` in the filename (e.g., `test_feature_oracle.py`, `test_existing_oracle.py`).
    *   Rename new test files from the PR.
    *   Copy modified test files from the PR and rename the copy.
    *   Rename associated data files if necessary to avoid clashes.
    *   If test is failing (not compiling) on base commit because of non existing functions, please make this import conditional, so that even if this module doesn't exist we can still run the tests. Do not skip the tests if the module doesn't exist, but make the corresponding tests fail (e.g. by mocking the missing functions with None)
*   **Composition**:
    *   Must include tests for the new functionality.
    *   Must include a **Regression Suite** (relevant existing tests) to prevent breaking changes.
*   **Validity**:
    *   Must pass 100% when the Fix Patch is applied.
    *   Must fail (demonstrating the issue) on the Base Commit.
*   **Modifications**: Do not remove tests unless they are broken or strictly incompatible with the environment.

## 4. Fix Patch Rules
*   **Content**: Must contain **only** the solution code (logic changes).
*   **Exclusions**: Must **not** contain any test files or test modifications.

## 5. Docker & Environment Rules
*   **Tooling**: Use **`uv`** for Python environment management. Do not use other tools unless strictly necessary.
*   **Compatibility**: Dependencies must be compatible with the codebase at the Base Commit time. Downgrade libraries if necessary.
*   **Execution**: The test execution script must be configured to run only the `_oracle` files by default (e.g., `DEFAULT_TEST_FILES=("tests/test_new_oracle.py")`).
*   **Context**: If the issue requires visual context (e.g., screenshots), add files to the Docker build context and `COPY` them in the Dockerfile.

## 6. Hints Rules
Hints are optional aids for the agent.

*   **Nature**: Explain *how* to implement the solution or *why* something is done.
*   **Constraint**: Never put requirements in hints. If information is strictly necessary to pass tests, it **must** be in the Issue Description.
*   **Content**: Can include library usage tips, architectural insights, or warnings about complex edge cases.

## 7. Workflow Constraints
*   **AI Usage**:
    *   **Allowed**: Using AI for code understanding, environment setup debugging, splitting PRs, and drafting text.
    *   **Verification**: You must manually verify that the Issue Description aligns with the Tests.
*   **Validation**:
    *   Verify the environment runs tests on the base commit (failing).
    *   Verify the environment runs tests on the fix commit (passing).
    *   Verify the issue is solvable by running an agent or step-by-step verification.

## 8. Common Pitfalls to Avoid
*   **Frontend**: Tests expect specific UI text (e.g., "Submit now") but description only says "add a submit button". -> **False Negative**.
*   **Backend**: Tests expect a parameter named `parsing_logic`, description says "add a logic parameter". -> **False Negative**.
*   **Missing Regression**: Agent breaks existing feature, but no regression tests are included in the Test Patch. -> **False Positive**.
*   **Untested Requirements**: Description asks for "red button", tests only check if button exists (not color). -> **False Positive**.
