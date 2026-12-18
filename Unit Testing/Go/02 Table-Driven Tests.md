---
tags: [testing, go, interview]
---
# 2. Table-driven tests

**Idea:** define test cases as data (a slice of structs), then loop and run each as a subtest. Adding a case = adding a row.

```go
func TestDivide(t *testing.T) {
    tests := []struct {
        name    string
        a, b    float64
        want    float64
        wantErr bool
    }{
        {"normal", 6, 3, 2, false},
        {"negative", -6, 3, -2, false},
        {"by zero", 1, 0, 0, true},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got, err := Divide(tc.a, tc.b)
            if (err != nil) != tc.wantErr {
                t.Fatalf("err = %v, wantErr %v", err, tc.wantErr)
            }
            if got != tc.want {
                t.Errorf("got %v, want %v", got, tc.want)
            }
        })
    }
}
```

## Why use them
- Less duplication, one assertion block for many inputs.
- Each case is a named subtest: run one with `-run TestDivide/by_zero`, see exactly which case failed.
- Easy to extend with edge cases (empty, nil, negative, boundary).

## Variations
- **Map instead of slice** (`map[string]struct{...}`): name is the key, but iteration order is random (can surface order-dependent bugs).
- **Parallel subtests:**
```go
 t.Run(tc.name, func(t *testing.T) {
      t.Parallel()
      // ...
  })
```
- Compare complex values with `reflect.DeepEqual`, `cmp.Diff` (google/go-cmp, gives readable diffs), or testify's `assert.Equal`.
- Function fields in the struct for setup or custom checks per case.

## Good practices
- Always give each case a descriptive name.
- Test happy path, error paths, and edge/boundary values.
- Don't put heavy logic in the table loop; if cases need very different setup, use separate tests.

---
Previous: [[01 Go Testing Package Conventions]] | Next: [[03 Mocking Interfaces]] | Up: [[00 Go Testing - Index]]
