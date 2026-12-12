---
targets: ["*"]
description: "Code comments only on request"
globs: ["**/*.java", "**/*.kt", "**/*.kts", "**/*.gradle", "**/*.py", "**/*.js", "**/*.jsx", "**/*.ts", "**/*.tsx", "**/*.go", "**/*.rs", "**/*.c", "**/*.cpp", "**/*.h", "**/*.cs", "**/*.rb", "**/*.sh", "**/*.sql"]
---
# Code comments

Do not write comments in code unless the user asks for them. Code is not documentation:
explain things through clear names and small methods, and explain your changes in the chat or
the commit message, not in the code.

This covers every kind of comment: inline, block, doc comments (Javadoc, docstrings, JSDoc),
section dividers and notes about what was changed.

Leave existing comments as they are. Do not delete or rewrite them unless asked, except when
the code they describe changes and they would become wrong: then update them.
