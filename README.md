I computed the linear transformation using Y = X @ W + b without using any loops and relied on vectorized operations.
Then I printed the shapes of X, W, b, and Y to make sure the dimensions are compatible and the result is correct. Finally,
I printed Y to check the final output and confirm that the bias was added to all rows using broadcasting.
