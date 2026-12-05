---
name: refine-interface
description: Diagnose and refine an existing app screen or flow that feels generic, cluttered, or awkward. Use for interface polish requests where the product has an established purpose and the current design can be inspected.
license: MIT
---

# Refine an existing interface

Identify the screen, the user's main task, and whether the request is for critique or edits. Read the relevant design conventions and shared components. Use the named scope. When the request names no screen, start with the main surface relevant to the reported problem.

## Observe the task

When the product is runnable, capture the current view at a relevant size and try the main task with representative content. Check the state in which the problem appears and the input method the task depends on. Where relevant, compare loading, empty, and failure states. A table that looks empty because its request failed needs a truthful state and a way to recover.

Record what you observed and how it affects the task. A screenshot supports a finding about hierarchy or visible content. Source can show a missing label or handler. Interaction and performance claims need runtime evidence. Call out checks you could not perform.

Look at task completion, truthful feedback, and accessibility before adjusting the visual finish. For a generic-looking screen, name the concrete mismatch. For example, a shift scheduler that leads with four equal summary cards makes an uncovered shift as hard to spot as a routine count. Check whether the real schedule or assignment gap can lead the composition.

## Choose the smallest useful change

Keep decisions that serve the task or express the established identity. Fix isolated issues in place. If the problem spans the whole surface, propose a hierarchy organized around the user's task and the product's actual content. A recurring brand motif or a familiar platform control can be the right choice even when it appears on a heuristic checklist.

For critique, return prioritized findings with the observed location, impact, and a proposed change. When edits are in scope, reuse the existing tokens and components wherever they fit. Before revising a shared component, inspect the affected uses and confine the edit when the issue belongs to one screen. Confirm changes that would expand the agreed scope, such as moving established navigation.

## Recheck the changed surface

Repeat the original task with the same content, view size and state where possible. Exercise affected controls, including keyboard access where applicable, and check the changed layout at the most relevant constrained size or text scale. For a broad visual pass, ask which visible decision still depends on this product's data, language or workflow when the logo is covered. Report the observed improvement and meaningful gaps in coverage.
