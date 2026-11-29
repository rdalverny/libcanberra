
# Contributing

Thanks for contributing to libcanberra.

This is a maintained fork of the original project by Lennart Poettering,
initially available at https://0pointer.de/lennart/projects/libcanberra/

We welcome contributions made with any workflow as long as a human developer
stands behind the final result.

You are personally responsible for everything you submit, and you should be
able to understand and explain both how it works and its potential trade-offs.

## Code quality

To ensure the reliability and maintainability of the library,
please consider these guidelines:

- *keep changes focused:* submit targeted, intentional changes that
  solve one clear problem;
- *test locally first:* compile, run and verify each change before
  submitting; the full test suite must pass;
- *include reproducers for fixes:* non-trivial bug fixes should include
  a test that fails before the patch and passes after;
- *prioritize clarity:* write clean, readable C code that matches
  the surrounding style.

## Provenance

- *human sign-off required:* add a `Signed-off-by` trailer (`git commit -s`)
  to every commit.
  This certifies that you, a human, authored or verified the work and
  have the legal right to submit it under **LGPL-2.1**.
  AI agents may not sign off on commits.
- *respect licensing:* submit only original code or third-party code
  compatible with LGPL-2.1.
  If you adapt or borrow code, credit the source and its license
  in the commit message.

## AI-assisted contributions

If you use AI, please mention it in the PR description, the cover letter,
or below the `---` tear-off line in emailed patches, rather than
in the commit message.

Automated bug reports without a verified reproducer or a stack trace
may be closed without review.

---