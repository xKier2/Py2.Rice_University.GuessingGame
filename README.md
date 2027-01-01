# Guess the Number

A Rice University mini-project where Python's `random` module picks a secret number in `[0, num_range)` and I type guesses into a box while the replies show up in the console.

## Compatibility

- **CodeSkulptor / Python 2 only:** Will **not** run as-is on Python 3 because it uses Python 2 `print` statements and CodeSkulptor's `simplegui` module.

## How I Built It

1. Created a `simplegui` frame, connected the input box to `input_guess(guess)`, and set up `new_game()` so a round starts right away in `[0, 100)`.
2. Used `random.randrange(0, num_range)` inside `new_game()` to pick the secret number without including `num_range`.
3. Set `guesses_left` in `new_game()` with `int(math.ceil(math.log(num_range, 2)))`. `math.log(num_range, 2)` gets the base-2 log (how many times you can halve the range), `math.ceil` rounds up so partial steps aren't dropped (`6.64` -> `7` for `[0, 100)`, `9.97` -> `10` for `[0, 1000)`), and `int` converts it to a whole number.
4. Converted the text input with `int(guess)`, subtracted `1` from `guesses_left`, printed the guess and remaining tries, and replied with `Higher!`, `Lower!`, or `Correct!`.
5. Handled round endings so winning prints `Correct!` and starts a new round in the same range, while hitting `0` guesses prints the secret number and starts a new round in the same range.
6. Linked `Range is [0,100)` and `Range is [0,1000)` to `range100()` and `range1000()` so I can switch ranges and restart anytime without hitting **Run** again.
