# ADR-001: Project layout

Status: Accepted
Date: 2026-06-14

## Context
‹What were we deciding? One or two sentences: we're starting goelyng and need
a directory structure that holds a binary entrypoint plus growing internal code.›

## Options considered
- **cmd/ + internal/** — We use internal since go compiler enforces a rule on the imports. Package can only be imported by a module rooted at the directory containing internal. 
- cmd  mian.go serves as entry point, it loads configs and dependencies. All the logic should be contained within the internal folder. Creating tests for main.go is nearly impossible.
- flat structure is a simple one but it makes us operate under assumption the everything is accesable 
- from the outside, making changes within harder.


