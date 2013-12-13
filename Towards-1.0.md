# Trimming the bonsai

## Goals
- better performance
- better test coverage
- better documentation (drawing APIs, internal/architectural APIs)
- slimmer API: reduce duplication and features
- offer a plugin API that allows to extend both the renderer and the runner

## Ideas
- Use **`requestAnimationFrame`** where possible

- Use one **global clock** (`requestAnimationFrame`-based when possible) for *all* movies.

  The clock should simply stop to run when not in use (no animations / timelines require it).
  It should be able to bridge larger gaps with setTimeout.

- **Start really small:** just offer images, transformations, opacity, and animations / tweens.

  Background: we have the impression that the current set of features is vast, neither comprehensive nor consistent. Starting small and build up from there should make the situation better. In addition, many features make things slow.

- Try an **HTML-based renderer** using **CSS3-3d-transforms** for this basic feature set.

- Try a different attribute system (sproutcore-inspired) that does not need `Object.defineProperty` (Objects that contain “non-traditional” properties cannot be optimized by some JavaScript VMs).

- <del>Use karma for test execution</del>

- Use a different **testing framework: mocha + chai, run from grunt.**

  Running unit tests in node allows quicker test runs and easier re-execution on save. Integration tests can still be run in browser environments.

- optional object pooling? This requires API changes (no `new` etc.)

## Next Steps

1. (Suggestion) implement the global clock. 

  > **da:** thought this might be too much for the first step, but maybe we should do it right now.

2. Cut down the API to the bare minimum (images, transforms, opacity, animation, timings)
3. Select / setup proper performance benchmarks / metrics we want to look at
3. Introduce `requestAnimationFrame` for the renderer
5. Automate collecting performance results
4. Write the simple HTML-based “texture renderer”

  > **wk:** is it not an HtmlRenderer? textuer-renderer confuses me #2cents

  > **da:** Yes, it’s an HtmlRenderer. The feature set will be small: Render rectangles with textures
