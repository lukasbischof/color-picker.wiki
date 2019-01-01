# Color

## Properties

### `r` - Red component
```ts
public r: number;
```

Ranges from 0 to 255.

### `g` - Green component
```ts
public g: number;
```

Ranges from 0 to 255.

### `b` - Blue component
```ts
public b: number;
```

Ranges from 0 to 255.

### `a` - Alpha component
```ts
public a: number;
```

Ranges from 0 to 1.

## Getters

### `hex` - Hexadecimal representation of the color
```ts
readonly hex: number;
```

Ranges from `0x0` to `0xffffff`.

### `cssRgba` - The rgba representation of the color accordingly to CSS specs
```ts
readonly cssRgba: string;
```

Color in the format of `rgba(${r}, ${g}, ${b}, ${a})`

### `cssHex` - The hex representation of the color accordingly to CSS specs
```ts
readonly cssHex: string;
```

Color in the format of `#{this.hex in hexadecimal format}`

### `cssHsl` - The hsl representation of the color accordingly to CSS specs
```ts
readonly cssHsl: string;
```

Color in the format of `hsl(${hue}, ${saturation}, ${lightness})`

## Methods

### `toString` - Extracts color values into a string
```ts
public toString(): string;
```

Returns the color with the following format:
`[Color: ${this.cssRgba}, (${this.cssHex})]`

### `toHsl` - Converts color to a hsl representation
```ts
public toHsl(): number[];
```

Returns an array with the following format:
`[${hue}, ${saturation}, ${lightness}]`