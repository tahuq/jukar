# jukar design notes

These design notes explain why jukar keeps its section dupe report sorted, small and free of runtime dependencies.

Goal: section dupe for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Inline comments after a value are part of the value for some parsers, so this case is handled explicitly.
