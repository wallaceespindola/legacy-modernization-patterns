# Prompt: explain before you rewrite

Use it on one legacy module before anyone converts it. The answer is a list of candidates for a person to check, not a specification.

```text
Read the module in <path>. Don't write any new code.

1. List each business rule as one sentence a domain expert can
   confirm. Give the file and line range for each one.
2. List what calls this module, and which files, tables and queues
   it reads or writes.
3. Group the rules by business capability, not by class or program.
4. List inputs that would show each rule at work, with the edge
   cases. Leave the expected output empty.
5. List what you can't explain from the code alone.
```
