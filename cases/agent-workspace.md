# AI Agent Workspace

### Designing AI-assisted technical workflows with human oversight

**Agent orchestration · Execution reliability · Evaluation**

[← Back to profile](https://github.com/xinrusd)

## Overview

Technical investigations often require engineers to move between requests, documentation, terminal sessions and draft responses.

I built a local AI-assisted workspace to prepare investigations, preserve context across sessions and organise generated outputs for review.

**How can an engineer delegate preparation work to an AI agent while retaining visibility and control over consequential decisions?**

## The problem

When technical work spans multiple tasks and sessions, engineers need to reconnect each response to its request, distinguish confirmed facts from proposed explanations and recover from interruptions without duplicating work.

I designed the workspace to manage task state, generated content and human decisions separately.

## Preparing tasks before execution

A new technical request may require substantial reading before an engineer can decide what to do next.

I separated investigation preparation from consequential execution. The preparation workflow organises the original request, relevant context, confirmed observations, missing information and suggested next steps.

An engineer can review the material and decide how to continue. Behavioural instructions guide preparation. Enforcing access restrictions requires separate tool permissions and execution controls.

## Recovering interrupted work

A browser refresh, connection failure or interrupted model session can leave the actual execution state uncertain. Automatically resubmitting a request may cause the same operation to run twice.

I separated the state of the user interface from the underlying task. Before resuming, the workspace checks available session information and execution readiness. When the original request may already have been accepted, the workspace flags the uncertainty for confirmation before another submission.

An engineer can return to an existing task, reconnect to its session and review available outputs without automatically starting a new investigation.

## Keeping human review meaningful

A generated answer can sound convincing while containing an unsupported conclusion. I assigned different responsibilities to the model, the application and the reviewer.

| Responsibility | Primary control |
|---|---|
| Summarising unstructured information | Language model |
| Task identity and scheduling | Application logic |
| Duplicate detection | Application logic |
| Draft generation | Language model |
| Output persistence | Application logic |
| Accepting a technical conclusion | Human reviewer |
| Authorising external action | Human decision and applicable controls |

Feedback is associated with the relevant draft version so that subsequent revisions preserve the context of the original review.

## Evaluating generated responses

I began with a narrow, testable question. Does a required link actually appear in the final response that the recipient will see?

A valid link might appear only in preparation notes. Searching the entire draft would incorrectly accept that output.

I created synthetic examples with expected outcomes and tested the relevant section of each response.

| Synthetic scenario | Expected evaluation |
|---|---|
| The final response contains the required clickable link | Pass |
| The link appears only in preparation notes | Fail |
| The final response mentions a resource without providing its required link | Fail |

I explored Langfuse in a small local experiment with synthetic responses. I also compared responses between writing rules using fixed inputs and consistent model settings.

This established a repeatable check for a specific output requirement. Overall diagnostic accuracy on real customer requests remains unmeasured.

## Testing and reliability

I tested the workspace using isolated execution environments, synthetic tasks and browser-based regression checks. The tests covered clean installation, persistence across refreshes, draft discovery, terminal reconnection and session recovery.

Some execution paths used simulated model interfaces. External production operations were outside the scope of these tests.

## Next engineering priorities

I want to extend evaluation to complete investigations. Key questions include whether conclusions are supported by the available evidence, whether the agent recognises missing information, when it escalates to a human reviewer and whether a workflow change reintroduces a previously resolved failure.

## What I learned

A useful technical agent needs to preserve work across interruptions and make uncertainty visible. The most important design decisions concerned which responsibilities belong to the model, which belong to application logic and which require human judgement.

**Technology** · Python, Node.js, WebSockets, model CLI integrations and browser-based regression testing

[← Back to profile](https://github.com/xinrusd)
