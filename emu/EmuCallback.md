Many Emu elements use [callbacks](https://en.wikipedia.org/wiki/Callback_%28computer_programming%29) to define their behavior when they receive input such as a mouse click or value change. This is an intermediate (pseudo-[abstract](https://en.wikipedia.org/wiki/Class_%28computer_programming%29#Abstract_and_Concrete)) class with some additional helpful methods which are only really important if you are adding new elements types.

It is not meant to be instantiated directly, and as such its methods will not be documented here.

## Relevant Methods

### EmuCallback::SetValue(value)

*Returns: N/A*

| Parameter      | Type           | Description |
| :-             | :-             | :- |
| value          | depends on the element type | The new value you wish to set |

Set the value of the element. The type of the value (real number, integer, boolean, color, string, etc) depends on the element.

## Derived classes

EmuCallback is the base class for all elements that can receive and / or store input.