# Product scope

Product intent and boundaries for MeatyTimes. These are **not** Spec Kit
constitution principles: they change with product versions. Traceability and
food-safety rules that must hold for every spec and PR live in
[`.specify/memory/constitution.md`](../.specify/memory/constitution.md)
Principle VII.

## Primary users

Home cooks who roast large joints of meat occasionally and need reliable
temperature, timing, and resting guidance without consulting multiple sources.

## Current product scope

Calculate and display roasting instructions from meat type, weight, and
desired doneness; show an input summary with the last successful calculation;
optionally plan backwards from a serving time; show Fahrenheit equivalents
alongside Celsius in results. Prioritise simplicity, speed, and accuracy.

Canonical boundaries: [SCOPE.md](../SCOPE.md).

## Out of scope

Recipe management, meal planning, shopping lists, social sharing, multi-course
menus, and unattended cooking automation.

## Accuracy expectation

Instructions MUST reflect documented roasting conventions. Food-safety
minimums MUST NOT be compromised for convenience (constitution Principle VII).

## License and openness

The project is open source. Contributions MUST preserve clarity of cooking logic
and the test coverage expectations in the constitution and
[testing-standards.md](testing-standards.md).
