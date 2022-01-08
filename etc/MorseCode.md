Normally, the game dev tools I made came about because I needed them for something, and then decided that some other people might have a use for them as well. This is not one of those things. I have no idea why I decided to make this. I was bored.

## Relevant Links

 - [itch.io](https://dragonite.itch.io/morse)

### morse_encode(str)

*Returns: string*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| str            | string         | The text string to convert to Morse code. |

Encodes a string as morse code. Supported characters [all of these except for the non-Latin character variants](https://en.wikipedia.org/wiki/Morse_code#Letters,_numbers,_punctuation,_prosigns_for_Morse_code_and_non-Latin_variants).

Characters are separated by a space; spaces are represented by a forward slash.

### morse_decode(str)

*Returns: string*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| str            | string         | The Morse-encoded string to convert back to text. |

Does the opposite of the other function.

Note that Morse code is case-insensitive; `abc` is considered to be the same as `ABC`. This function will return an all-lowercase string.