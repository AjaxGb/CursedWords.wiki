# Concepts

## Skull Pair

An array containing either one or two `Skull`s. A skull pair containing only one `Skull` is an anomaly,
resulting from an odd number of skulls in the markup.

## "Words"

As used by the translator, a "words" is an array of lowercase strings. Passing non-lowercase strings is
incorrect.

If you attempt to translate skull pairs that contain special skulls, you will get `{notfound}` (missing skull)
or `{pirate}` (pirate skull).