# ColorPicker

### Constructor

```ts
public constructor(options: object);
```

#### Arguments
* options: An object used to configure the colorpicker

## Methods

### `present` - Display the color picker

```ts
public present(callback?: (color: Color | undefined) => {}): void;
```

Adds the color picker DOM element to the current page

#### Arguments
* callback: A lambda function which gets called when the user either chooses a color or dismisses.
  * color: The color which the user chose, if he hasn't cancelled the action.

### `dismiss` - Hide the color picker forcibly

```ts
public dismiss(): void;
```

Hides the color picker forcibly, before the user made a decision.