With the Beat Machine, you can compose preexisting effects using [JSON](https://learnxinyminutes.com/docs/json/) without having to write a single line of code!

Effects are supplied in an object with an `effects` array:

```json
{
  "effects": [

  ]
}
```

Inside the array, effects are specified with at least one field, `type`:

```json
{
  "type": "randomize_all"
}
```

[Some effects](https://github.com/dhsavell/beat-machine#beat-effects) can be applied to certain beats with an additional `every` field, specifying the period in which to apply it. If this field is omitted from an effect that supports it, it defaults to a value of 1 (applying it to every beat).

The only other effect with parameters (as of writing) is the `swap` effect, which has `x` and `y` parameters specifying which beats to swap. Note that `x` must be less than `y` and both `x` and `y` must be greater than 0.

```json
{
  "type": "swap",
  "x": 1,
  "y": 3
}
```

When specifying multiple effects, they are applied in order. The following would randomize all beats and *then* remove every other beat:

```json
{
  "effects": [
    {
      "type": "randomize_all"
    },
    {
      "type": "remove",
      "every": 2,
    }
  ]
}
```

