# Bug Report: go-subcommand migration issue

I attempted to migrate `git-barcode-sheet` to use `github.com/arran4/go-subcommand` as requested.
However, I discovered a limitation in `go-subcommand` (v0.0.11) that prevents maintaining the existing CLI interface.

## Issue Description

The existing `git-barcode-sheet` CLI executes its primary logic (generating the barcode sheet) when run without any arguments:

```bash
go run main.go
# Output: Saved: git-barcode-sheet-a4.png
```

When using `go-subcommand` to generate the CLI structure, the generated `RootCmd.Execute` method enforces that at least one argument (a subcommand) must be provided. If no arguments are provided, it defaults to printing usage and exiting:

```go
// Generated code in cmd/app/root.go
func (c *RootCmd) Execute(args []string) error {
	if len(args) < 1 {
		c.Usage()
		return nil
	}
    // ...
}
```

There is currently no mechanism in `go-subcommand` (based on documentation and experimentation) to:
1. Define a handler for the root command itself (e.g. `// Run is a subcommand myapp`).
2. Designate a default subcommand to execute when `len(args) == 0`.

## Impact

Migrating to `go-subcommand` would force a breaking change to the CLI interface. Users would be required to type a subcommand (e.g., `git-barcode-sheet generate`) instead of just `git-barcode-sheet`.

Since the requirement was to "maintain the cli without any functional loss or cli interface changes", I am submitting this bug report instead of proceeding with the migration.

## Proposed Fix for `go-subcommand`

To support this use case, `go-subcommand` could be enhanced to:
- Allow defining a root command handler using a specific syntax (e.g., `// Run is a subcommand root-cmd`).
- Or, allow flagging a subcommand as default (e.g., `// Run is a subcommand myapp --default`).
- Update the generated `Execute` method to invoke this default handler when `len(args) < 1` instead of calling `c.Usage()`.
