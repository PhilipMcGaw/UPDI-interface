# Repository agent instructions

## Software engineering standard

Apply the common [Embedded and Robotic Software Engineering Standard (ERSES) v1.0](https://github.com/PhilipMcGaw/labbook/blob/main/.agents/engineering_software_standard.md) to all new and materially changed software in this repository.

Existing code is grandfathered. Refactor it only when that code is edited, or when extracting/moving it into an external file or reusable module materially improves reuse, testing, or maintainability. Do not perform wholesale legacy refactoring solely for compliance. Keep unrelated legacy code unchanged and preserve behaviour unless a change is explicitly required and tested.

Apply software rules to source code, build scripts, test code, and automation where relevant. Do not apply software-specific rules mechanically to hardware design files, generated artefacts, or documentation. Project-specific safety and interface requirements may strengthen the baseline but must not silently weaken it. Record justified deviations.
