# exm-agent-core

Shared Rust contracts and reusable runtime components for Rust agents.

## Components

- Provider-neutral chat, tool-call, streaming, and model-provider types.
- OpenAI-compatible message and function-tool conversions.
- A bounded asynchronous model/tool loop with model fallback, cancellation,
  tool limits, and opt-in parallel execution for host-classified read-only tools.
- A single-turn `AgentEngine::complete` API for hosts that need shared provider
  fallback and streaming while retaining their own multi-turn orchestration.
- A replaceable tool registry. Tools can be registered, replaced, removed, or
  enabled per registry executor; execution is supplied through a host-defined
  `AgentTool` implementation.
- `PromptConfig` for per-mode system prompts, ordered optional fragments, and
  tool descriptions. `AgentEngine` accepts prepared messages and tool
  specifications; applications decide how to apply prompt configuration.
- A bounded context assembler for host-provided context blocks.

## Host integration

Add the crate as a workspace path dependency:

```toml
exm-agent-core = { path = "../ExM-Core" }
```

Add the crate to a workspace using the path dependency above. See the exported
types in `src/lib.rs` and their rustdoc comments for the public API.

## Choosing an execution boundary

- Use `AgentEngine::run` when the shared bounded model/tool loop fits the host.
  Implement `AgentToolExecutor` in the host; permission checks, approvals,
  auditing, workspace boundaries, and side-effect policy remain there.
- Use `AgentEngine::complete` when the host owns its conversation loop and tool
  lifecycle. It returns the model response, selected candidate and streamed
  deltas without executing model-requested tools. Hosts can supply
  `complete_with_failure_policy` to preserve provider-specific retry rules.
- `AgentEngineConfig::model_timeout = None` leaves request lifetime to host
  cancellation/deadline handling; a duration gives the shared engine a request
  timeout. Context-size and tool-call limits remain configurable per host.

ExM-Code uses the shared bounded loop. ExMachina uses the single-turn request
API inside its existing runtime, leaving its dispatch, authorization, approval,
tool batching, cancellation checkpoints and report validation in ExMachina.
