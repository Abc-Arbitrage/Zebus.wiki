We will be happy to integrate your changes in the project, but we have some expectations regarding the eventual proposals.

## Coding conventions
We don't have a written coding convention but we like things to be coherent, so you should browse the code base to get a hang of our coding style.

## Testing
We expect all features to be thoroughly tested, with explicit unit tests. Unit tests have to be clear and understandable in a glance, since they are as important as the actual code (if not more). We usually name our tests in plain English as explicitly as possible, regardless of the length of the method (`public void should_not_handle_replayed_message_with_unknown_replay_id()` is totally acceptable).

We try to apply the "Arrange Act Assert" pattern, but we don't necessarily write the `// Arrange`, `// Act `, `// Assert` comments, separating the code is enough.