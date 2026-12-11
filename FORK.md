# What’s added in this fork

## Memory watches in context

Display watched memory ranges in the `memory` context section on GDB or LLDB. Run these commands while the program is stopped.

```text
context-mem-watch $sp 32
context-mem-watch $sp 4 pointers
context memory
```

The first watch shows a 32-byte hexdump. The second displays four pointer-sized slots with the same offsets, register labels, and pointer chains as the stack section. Each watch resolves its address when you add it and rereads that address on each live refresh.

To display watches automatically on subsequent stops, append `memory` to your current `context-sections` setting. For example, `set context-sections regs disasm stack memory` selects those four sections.

- [Add a watch](docs/commands/context/contextmemwatch.md)
- [List watches and their IDs](docs/commands/context/contextmemlist.md)
- [Remove a watch by ID](docs/commands/context/contextmemunwatch.md)
- [Clear all watches](docs/commands/context/contextmemreset.md)
