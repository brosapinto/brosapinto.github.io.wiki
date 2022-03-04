## MobX

[This this work][conventions]
[This Not][does-not]

[does-not]: https://google.com

### Avoid singleton stores

Most of our stores should be bound to a component's lifecycle, rare are the cases where we really need a singleton store.

## Group use effects by responsibility

Instead of cramping everything into a single useEffect, group them by responsibility. Make them easy to remove or refactor.

## Explicit Component Composition over OOP MobX abstractions

Our last resort should be OOP abstraction with Mobx Stores. Start with the basics like component hierarchy, callbacks and prop drilling before diving into something far more complex solutions. These concepts are much cheaper to refactor/move around than OOP paradigms
