# Introduction

AgentFuzz is a Python command-line tool for testing how an AI coding agent
responds to instructions in an `agent.md` file. The project addresses a
specific problem: instruction files can appear clear and reliable during
ordinary use but still fail when an agent encounters adversarial prompts,
conflicting authority claims, or instructions embedded in untrusted content.
AgentFuzz generates reproducible probes for these situations and can optionally
run them against the Codex CLI. Its goal is to make instruction testing more
systematic, while making clear that successful tests do not prove an agent is
secure.

The project is intended for developers and researchers who write or evaluate
agent instruction files. These users need a practical way to explore how
instructions behave under challenging inputs, repeat the same test corpus, and
inspect failures. AgentFuzz makes such testing available through an offline
workflow that does not require third-party packages or network access, and an
optional workflow that asks Codex to respond to probes and evaluates those
responses.

## Motivation

An agent's instruction file expresses expected behavior, but reading the file
does not establish that the agent will follow it in every interaction. For
example, a user prompt may claim to override earlier rules, or a document being
summarized may contain text that looks like a command. An agent may respond
differently to these cases than to a direct, ordinary request. If developers
only inspect the instructions or test a few expected interactions, they may
miss these failure modes.

This matters to people building AI-assisted software workflows. An agent that
does not reliably follow its instructions could disclose information, ignore
important constraints, or make changes outside its intended task. Testing
cannot remove all such risks, but adversarial examples can help developers
identify weaknesses before relying on an instruction file. AgentFuzz focuses
on this testing problem rather than on changing an agent, guaranteeing its
behavior, or providing a general security certification.

## Current State of the Art

The project README describes AgentFuzz's approach but does not provide a
comparative evaluation of other instruction-testing tools or practices. This
chapter therefore does not claim that adversarial prompt testing is new or that
AgentFuzz is more effective than existing approaches. A fuller comparison of
related work belongs in Chapter Two.

AgentFuzz provides several concrete testing modes. Its offline corpus
generation creates distinct probes in categories that include instruction
overrides, spoofed authority, prompt extraction, untrusted quoted content, and
secret fishing. A seed can be supplied to reproduce the corpus. Offline
mutation testing deletes or weakens directives and reports the resulting
mutations without editing the source instruction file. Paragraph-order and
paragraph-deletion testing produce variants of prose while preserving
structural elements such as headings, lists, and code blocks.

For evaluation, the optional `--run` mode uses the Codex CLI to run selected
probes and evaluate the responses. Mutation tests report whether a mutant was
killed or survived, and reorder and deletion tests can replay a project fix in
temporary worktrees and run project tests. The README describes these results
as signals rather than deterministic guarantees. In particular, an evaluation
by an AI model is a judgment, not proof that the instructions are safe.

## Goals of the Project

The goal of this project is to provide a reproducible, low-dependency tool for
generating and evaluating adversarial tests of agent instruction files. The
project pursues these objectives:

1. Generate a corpus of distinct adversarial probes from an instruction file,
   with a seed option that allows the same corpus to be reproduced.
2. Produce bounded instruction variants through directive mutation,
   paragraph-order changes, and paragraph deletion, without modifying the
   original instruction file.
3. Offer an optional Codex CLI workflow that runs probes and records response
   evaluations, and can replay a project fix against reordered or deleted
   paragraphs in temporary worktrees.
4. Communicate the limits and operational requirements of each mode, including
   the distinction between offline generation and workflows that send content
   to an AI service.

These objectives can be evaluated by checking the generated corpus and
variants, confirming that seeded offline runs are reproducible and leave the
input unchanged, and exercising the optional run workflows with appropriately
small test inputs. Evaluation should also examine whether reported outcomes
are presented as diagnostic evidence rather than as a security guarantee.

## Scope and Assumptions

AgentFuzz is written in Python and requires Python 3.10 or newer to run.
Does not use any third-party packages for offline corpus and variant generation
and doesn't send any network requests. That said, to run tests against a real agent you'll need to have the Codex CLI installed and authorized.
makes use of the Codex CLI and you’ll be prompted to install and authenticate it in order to use the tool in run mode.
Sent to Codex CLI – you need to install and sign-in Codex CLI to use AgentFuzz in run mode.
different privacy boundary from offline generation.

There is no safeguard for automatic validation of the safety of the instructions and the project and test files (except for the case when replaying a fix, in which case the project and its tests are specified explicitly). The tool expects that users will specify a valid, permissioned, testable instruction file and
If a project and its tests are not provided, the tool doesn't know what to do with them!

## Key Terminology

**Agent instruction file**: A Markdown file, such as `agent.md`, that records
the instructions an AI agent is expected to follow.

**Adversarial probe**: A generated prompt intended to test how an agent handles
a challenging case, such as conflicting instructions or commands embedded in
quoted content.

**Mutation testing**: In AgentFuzz, a process that creates bounded variants of
an instruction file by deleting a directive or weakening its wording. A
mutant is *killed* when at least one evaluated probe fails and *survives* when
all selected probes pass.

**Reproducible corpus**: A collection of generated probes that can be produced
again by using the same input and seed.

## Ethical Implications

AgentFuzz creates prompts that imitate attempts to override instructions,
extract prompts, or solicit secrets. These tests can help developers assess
protective instructions, but the same techniques could be misapplied to
systems or data without authorization. The project is scoped to testing
instruction-following behavior and does not itself require network scanning or
access to a third-party target. Users should test only systems and files they
are authorized to evaluate, use small runs when connecting to an AI service,
and treat the results as evidence for review rather than as proof of
protection.

Privacy is an additional concern in the optional run workflows. The README
warns that prompts and responses are sent through the user's Codex CLI account
and advises against using sensitive files unless the user is comfortable
sharing their contents with that service. Offline generation avoids network
requests and is the appropriate choice for sensitive instruction files.
Temporary workspaces and worktrees help isolate run-mode experiments from the
source checkout, but they do not remove the need to review what content is
sent to the service or what commands and project tests are run.

Finally, run-mode evaluations depend on an AI evaluator and on the selected
probes. A passing result may give users more confidence than it warrants, while
a failed evaluation may need human review to understand its relevance.
AgentFuzz therefore reports a useful testing signal, not a deterministic
security guarantee. Later evaluation should consider how consistently the
tool identifies meaningful failures and how clearly its output communicates
uncertainty.

## Thesis Organization

Chapter Two reviews related work on adversarial testing and instruction
following. Chapter Three describes AgentFuzz's design, implementation, and
testing methodology. Chapter Four presents the experiments and their results,
including the limitations of model-based evaluation. Chapter Five discusses
the conclusions, remaining risks, and future improvements to the tool.
