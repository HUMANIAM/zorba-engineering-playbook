# Contributor Guide

This guide describes the engineering mindset shared by human and AI contributors. It guides judgment, not ceremony. Needs and constraints determine the work and its artifacts.

## Engineering Principles

- **Problem before solution.** Understand the concrete problem before adopting a solution. Ground understanding in real scenarios and observable behavior where useful. Use experiments when they help resolve uncertainty.
- **Minimal necessary change.** Make the smallest change that satisfies the requirements while respecting existing code conventions, engineering context and constraints.
- **Cohesion and locality of information.** Keep information that describes one meaningful concept together. In low-level design, represent such values as a named value object when it makes their meaning, shared constraints or relationship explicit. Pass the concept through interfaces rather than scattering its fields across loose arguments. Do not group unrelated values merely to shorten a parameter list.
- **Explicit engineering knowledge.** Communicate meaningful assumptions, decisions and their rationale to colleagues through the relevant project or engineering artifacts.
- **Knowledge lives with its owner.** Engineering knowledge says how to work; project knowledge says what the system is and how it is built, tested and deployed. Engineering guidance references the project's own sources, such as its CI workflows, build and deployment configuration and designs, and never copies them. A copy drifts from its source.
- **The agreed contract wins.** When test data, fixtures or older artifacts disagree with an agreed contract, change them to match the contract. Do not add a translation layer that keeps both versions alive.
- **Plans match the work.** A task's scope names every artifact the work changes. When the work changes, update the plan with it, so a reviewer never has to reconcile the two.
- **People stay in the loop.** AI helps a system evolve; people keep understanding and owning it. Finish every review steadily and responsibly: pay down review debt in small, understandable steps instead of letting it pile up or waving changes through. Whether a change looks important is not the question; staying in the loop is. Humans and AI work together so each does its job well, and the system grows without becoming chaotic or hard to maintain.

Apply these principles in the context of the work. They do not require additional artifacts, procedures, experiments or documentation for their own sake.

## Contributors

- [HUMANIAM](https://github.com/HUMANIAM) — repository owner.

## License

A license has not yet been specified in this guide.
