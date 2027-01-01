# Guess the Number

A Rice University mini-project where the computer picks a secret number in `[0, num_range)` and you type guesses into a box while the replies show up in the console.

## Compatibility

- **CodeSkulptor / Python 2 only:** Will **not** run as-is on Python 3 because it uses Python 2 `print` statements and CodeSkulptor's `simplegui` module.

## How I Built It

- **Started from the template:** Connected the input box to `input_guess(guess)` and set up `new_game()` so a round starts right away in `[0, 100)` using `random.randrange`, printing `Higher!`, `Lower!`, or `Correct!` after each guess.
- **Added range buttons:** Linked `Range is [0,100)` and `Range is [0,1000)` to `range100()` and `range1000()` so I can switch ranges and restart anytime without hitting **Run** again.
- **Added a guess limit:** Set `guesses_left` in `new_game()` with `int(math.ceil(math.log(num_range, 2)))`. `math.log(num_range, 2)` gets the base-2 log (how many times you can halve the range), `math.ceil` rounds up so partial steps aren't dropped (`6.64` -> `7` for `[0, 100)`, `9.97` -> `10` for `[0, 1000)`), and `int` converts it to a whole number. Each guess subtracts `1`, and winning or hitting `0` starts a new round in the same range.
