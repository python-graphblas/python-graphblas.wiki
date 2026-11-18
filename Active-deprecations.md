Our current deprecation policy is to remove deprecations after 8 months (as discussed in [#330](https://github.com/python-graphblas/python-graphblas/issues/330)). Deprecations must be discussed and have approval consensus of active maintainers.

Deprecations should be in docstrings and raise a `DeprecationWarning`. The docstring should indicate what is deprecated, when it was deprecated, what to use instead, and when the deprecation will be removed. For example:
```rst
    .. deprecated:: 2023.2.0
        `this_method` will be removed in a future release.
        Use `some_other_function` instead.
        Will be removed in version 2023.10.0 or later
```
The warning message should be similar:
```python
    warnings.warn(
        "`this_method` is deprecated; please use `some_other_function` instead.",
        DeprecationWarning,
        stacklevel=2,
    )
```
If the deprecation occurs within a method or function, then typically use `stacklevel=2`, or `stacklevel=3` if the warning is emitted from a private helper function called within the deprecated function. If an entire module is deprecated, then use `stacklevel=1`. Our pre-commit linters will let you know if you forgot to add `stacklevel=`.

All deprecations should be tested with `with pytest.warns(DeprecationWarning, match="..."):`.
Be sure to check notebooks and documentation for deprecated usage and update as necessary.
Also, be sure to include new (and removed) deprecations in release notes.

Active deprecations:
- `gb.binary.firsti` and other SuiteSparse-specific operators
  - Deprecated on 2023-01-25
  - Remove after 2023-09-25
  - PR for removing: https://github.com/python-graphblas/python-graphblas/pull/678
- SuiteSparse-specific operators outside the `ss` namespaces, such as `gb.binary.firsti`, `gb.unary.positioni`,
`gb.semiring.min_firsti` and `gb.agg.argmin`
  - Use them from `ss` instead, such as `gb.binary.ss.firsti`
  - Deprecated in 2023.1.0 (2023-01-25)
  - Remove after 2023-09-25 (overdue)
- `engine="fmm"` and `engine="fast_matrix_market"` in `gb.io.mmread` and `gb.io.mmwrite`, and `engine="auto"` choosing
fast_matrix_market when it is installed
  - fast_matrix_market is no longer maintained; use `engine="scipy"` instead
  - Deprecated in 2026.11.0 (2026-11-17; #571)
  - Remove in 2027.7.0 or later
- Converting a literal or Scalar into a UDT element when it fits only by value, such as `2.0` for an integer field or
`0` for a bool field
  - Give values of each field's dtype instead; this will raise `ValueError`
  - Deprecated in 2026.11.0 (2026-11-17; #591)
  - Remove in 2027.7.0 or later (`_refuse_unless_exact` in `graphblas/core/literals.py`)