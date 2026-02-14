# Bug Report: go-subcommand v0.0.17

Evaluated `github.com/arran4/go-subcommand` v0.0.17 for compatibility with `git-barcode-sheet`.

**Result:** The library cannot be upgraded to yet due to critical bugs in code generation that prevent the application from compiling or running correctly without manual intervention.

## Issues Found

1.  **Missing Template Files:**
    *   **Issue:** The `gosubc generate` command creates `templates/templates.go` which attempts to embed `*.txt` files (`//go:embed *.txt`), but it fails to generate the actual `.txt` template files in that directory.
    *   **Error:** `pattern *.txt: no matching files found` during compilation.
    *   **Workaround:** Manually creating dummy `.txt` files allows compilation but is not a sustainable solution.

2.  **Incorrect Package Qualification in Root Command Action:**
    *   **Issue:** When the annotated function is in a package (e.g., `test_gosubc`) and `gosubc` generates the `main` package (e.g., `cmd/testapp`), the generated `root.go` imports the package correctly but calls the function without the package qualifier.
    *   **Generated Code:** `Run()`
    *   **Expected Code:** `test_gosubc.Run()` (assuming `test_gosubc` is the imported package name).
    *   **Error:** `undefined: Run` and `imported and not used: "test_gosubc"`.

3.  **Mandatory Positional Arguments:**
    *   **Issue:** Parameters mapped to positional arguments (e.g., `@1`) are treated as mandatory, even if a default value is provided in the comments (e.g., `default: "World"`).
    *   **Behavior:** The generated code checks `len(remainingArgs) < 1` and returns an error if the argument is missing, preventing the default value from being used.
    *   **Impact:** This breaks the requirement to run the application without arguments (default root action) if any optional positional arguments are defined.

## Conclusion

While v0.0.17 appears to support a default root action (improving upon v0.0.11), the code generation bugs make it unsuitable for use at this time without significant manual patching of the generated code. Therefore, the upgrade was not performed.
