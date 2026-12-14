# Code Comments

Comment the why, not the what. A comment restating the line above is noise that hides the one comment that mattered. Default to none — add one only for a non-obvious constraint, a workaround plus its reason, or a deliberate break from the surrounding pattern.

Match the file's existing comment density. No section banners, no step-by-step narration, no docstrings on self-evident functions.

## File headers and placement

- A file header is at most ~3 lines saying what the file creates or does. Rationale, design history, accepted risks, and retirement steps go in the module's or package's README, with a pointer from the parent README if one exists.
- A comment about one resource, function, or block sits on that thing, not in the header. If it's about something with no home in the code (a statement inside a template, an operational step), it goes in the README.
- A long header elsewhere in the repo is not precedent to copy. Match density, not bloat.
