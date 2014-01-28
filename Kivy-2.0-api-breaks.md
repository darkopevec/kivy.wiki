This page is here to take note of all the api break we should think about when it will be time for a Kivy 2.0

This page is not a wishlist for new features of kivy, it's here to document API design decisions that proved to be limiting or inconsistent with other parts of the framework, and will be changed. It's meant for developers to discuss such changes, not for users to propose them, please report about issues in kivy tracker instead if you feel you found such an issue.

## Widgets

- `ModalView.background` / `ModelView.background_color` inconsistency: the `background_color` doesn't control the `background` image.
  - `background_color` should be linked to `background`, and introduce `window_color` for the color of the window layer.
- TextInput::
    - do_cursor_movements, do_* events need to be moved to normal events without `do_ preceding them.

## Kv lang

- Currently uses `hasattr(f, 'bind')` to check if it should create a binding, so other widgets with a bind method (including fbo) cause a crash. Could be `isinstance(f, EventDispatcher)` instead, or maybe some other solution to not bring in EventDispatcher.