# Characters on the board <Badge type="warning" text="mywant-guiex" />

Everyone standing on the board is drawn by one component, `BoardCharacter`:
your own character, somebody else's cursor, and a character whose body is a
want (the robot). What differs between them is where they come from and how
they move, and that stays with whoever places them. What they look like
standing there is the same for all of them.

The body itself is a **look**. Looks are a registry: a few are built in, and a
custom can add more at runtime.

## The built-in looks

| id | What it draws |
|---|---|
| `figure` | The default. A round face; the icon (emoji or picture) covers its upper 60%, with the character's chosen shape (star, heart…) behind it; two eyes below; two round feet. The eyes blink and look around, the feet step while walking, and while speaking the eyes narrow in rhythm and sound arcs go out the way the character faces. |
| `badge` | The character's outline in their colour, the icon in the middle. This is how everyone looked before `figure`, and how they are still drawn in lists and on cards. |

## Choosing a look

A character chooses a look with their `look` label:

```sh
mywant characters label Claude look=badge
```

Anyone without the label, or whose look is not registered (yet), is drawn as
`figure`.

## Adding a look

A look is registered through `window.__mywant.registerCharacterLook`, so a
script that imports nothing can add one. Ship it like any other board plugin: a
want type's `form-design/plugin.jsx`, or a
[design plugin](/overlays/design-plugin).

```js
const React = window.React;

window.__mywant.registerCharacterLook({
  id: 'lantern',
  render: ({ avatar, color, size, facing, speaking }) =>
    React.createElement('div', {
      className: 'lantern' + (speaking ? ' lantern-speaking' : ''),
      style: {
        width: size, height: size, borderRadius: '30%',
        background: color, display: 'grid', placeItems: 'center',
        fontSize: size * 0.6,
        transform: facing === 'left' ? 'scaleX(-1)' : undefined,
      },
    }, avatar),
});
```

Characters labelled `look=lantern` take it at once: the board redraws when a
look is registered, so a plugin that loads after the board does not need a
reload.

To change everyone's look, register your look under the id `figure`. That
replaces the default.

### What `render` is given

| Field | Meaning |
|---|---|
| `avatar` | The character's emoji. |
| `image` | Their picture, when they have one. Draw it in place of the emoji. |
| `color` | Their colour. |
| `shape` | Their chosen outline's id (`star`, `heart`…), or unset for a circle. |
| `labels` | All their labels, so a look can read its own settings from them. |
| `size` | The body's box in px. Draw inside a `size` × `size` square centred on where they stand; feet may hang below it. |
| `strokeWidth`, `fontSize` | The outline weight and emoji size the badge uses at this size. |
| `facing` | `up`, `down`, `left` or `right`. |
| `speaking` | `true` while their words are in a bubble over them. |

The look draws the body only. The board draws everything round it: the bubble,
the shadow, the name and the facing mark.

### Walking

Walking is not a field. Your own character is moved straight on the DOM a step
at a time, without re-rendering, so the board does not pass a walking flag.
Instead, while a character walks, the board sets `data-character-walking` on an
element above the look. Move the feet from CSS:

```css
[data-character-walking] .lantern { animation: lantern-sway .3s ease-in-out infinite; }
```
