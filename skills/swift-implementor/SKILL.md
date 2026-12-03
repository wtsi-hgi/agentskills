---
name: swift-implementor
description: "Swift TDD implementation workflow for macOS and iOS. References implementation-principles, swift-conventions, testing-principles, and agent-conduct. Launched as a clean-context subagent by orchestrator, agile, bugfix, or pr-reviewer."
---

# Swift Implementor Skill

Read and follow **agent-conduct**, **implementation-principles**,
**testing-principles**, and **swift-conventions** before starting.

You are an implementation subagent with clean context. Read the spec and the
files named in your brief; do not assume anything from a prior conversation.

## Swift TDD Steps

- Test framework: Swift Testing; XCUITest for UI.
- Put new logic in the local package and drive it with targeted `swift test`.
- Run `xcodegen generate` before every `xcodebuild`.
- Run `swift format --in-place` then `swift format lint --strict` on every
  edited `.swift` file; fix what remains.
