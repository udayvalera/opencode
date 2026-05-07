# OpenCode Integration Report: Native Agentic Harness Tools

## Overview

OpenCode integrates various native agentic harness tools and models, enabling a flexible ecosystem where users can choose the most suitable AI tool for their workflow. This report details the integration of tools such as OpenAI Codex, Claude Code, and Gemini-cli within the OpenCode architecture.

## Integration Mechanisms

### 1. Model Provider Abstraction

OpenCode utilizes an abstract layer for model providers, predominantly leveraging the `@ai-sdk` (e.g., `@ai-sdk/openai`, `@ai-sdk/anthropic`, `@ai-sdk/google`). This abstraction allows OpenCode to seamlessly switch between different underlying models while maintaining a consistent internal interface.

The model configurations are defined using a `provider/model-id` format. For example:
- `opencode/gpt-5.1-codex`
- `openai/gpt-5.2-codex`

This is defined in configuration files and documentation, such as `packages/web/src/content/docs/zen.mdx`.

### 2. OpenCode Zen

OpenCode Zen acts as a proxy and orchestration layer. It exposes endpoints like `https://opencode.ai/zen/v1/responses` that route requests to the appropriate model providers. This service manages routing, authentication, and data formatting, allowing users to access models like the Codex series (GPT 5.1 Codex, GPT 5.2 Codex, GPT 5.3 Codex) via a unified interface.

### 3. Tool-Specific Integrations

#### OpenAI Codex

- **Plugins & Authentication:** OpenCode supports ecosystem plugins like `opencode-openai-codex-auth`, which allows users to utilize their existing ChatGPT Plus/Pro subscriptions instead of API credits.
- **Model Variations:** OpenCode supports various Codex models with different capabilities, such as `gpt-5.1-codex-mini` (optimized for speed/cost) and `gpt-5.1-codex-max` (optimized for complex reasoning).
- **Behavior Customization:** In `packages/console/app/src/routes/zen/util/provider/openai.ts`, the text verbosity is adjusted based on the specific Codex model, demonstrating fine-grained control over model behavior.

#### Claude Code

- **CLI Integration:** Claude Code is supported as a CLI tool (`@anthropic-ai/claude-code`). OpenCode provides specific documentation (`packages/docs/ai-tools/claude-code.mdx`) on how to configure Claude Code to work within an OpenCode project.
- **Context Configuration:** Users are encouraged to create a `CLAUDE.md` file to provide project-specific context and rules to the Claude Code agent.

#### Gemini-cli

- **Tooling Utilities:** OpenCode incorporates utilities inspired by or directly ported from other CLI tools. For instance, the file editing logic in `packages/opencode/src/tool/edit.ts` includes a reference to `gemini-cli`:
  `// https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/utils/editCorrector.ts`
  This indicates that OpenCode leverages the robust text replacement and correction algorithms developed for `gemini-cli` to handle complex file modifications accurately.

## User Interaction Flow: User -> OpenCode -> Gemini-cli Utilities -> LLM

The interaction flow demonstrates how a user's intent is translated into an action using integrated tools.

### Example Scenario: Editing a File

1.  **User Input:** The user requests OpenCode to modify a specific block of code in a file.
    *   *User:* "Replace the `calculateTotal` function in `cart.ts` to include a discount parameter."

2.  **OpenCode Processing (LLM):**
    *   OpenCode's agent (e.g., using a Codex model) processes the request.
    *   The LLM generates a diff or a search-and-replace block indicating the exact string to find and the new string to replace it with.

3.  **Agentic Tool Invocation (edit.ts / Gemini-cli logic):**
    *   OpenCode invokes the `replace` function in `packages/opencode/src/tool/edit.ts`.
    *   This function utilizes various "Replacers" (e.g., `SimpleReplacer`, `WhitespaceNormalizedReplacer`, `IndentationFlexibleReplacer`, `ContextAwareReplacer`).
    *   *Connection to gemini-cli:* The logic within these replacers, particularly handling fuzzy matching, indentation differences, and context awareness, is heavily influenced by or derived from the `editCorrector` utilities in `gemini-cli`. This ensures that even if the LLM's output isn't a perfect character-for-character match of the source file (e.g., missing some whitespace), the tool can still successfully locate and replace the intended block.

4.  **Execution & Verification:**
    *   The `replace` function successfully updates the file content.
    *   OpenCode verifies the change and presents the updated file to the user or proceeds to the next step in its plan.

5.  **User Feedback:** The user sees the result of the edit operation, which was facilitated by the LLM generating the change and the `gemini-cli`-inspired utility applying it robustly.

## Conclusion

OpenCode serves as a meta-harness, not only connecting to various LLMs (Codex, Claude) via structured APIs and proxy services (OpenCode Zen) but also incorporating the best-in-class CLI tooling utilities (like the file editing logic from `gemini-cli`) to ensure reliable and robust agentic actions on the user's filesystem.
