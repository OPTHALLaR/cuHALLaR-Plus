# cuHALLaR+ examples

[Overview](../README.md) · [User guide](../docs/guide.md)

These 13 text files accompany the HALLaR+ and cuHALLaR+ user manual. Run the commands from the repository root once `bin/hallar_u_gpu` is installed. The values below are mathematical optima for the stated models. The solver reports numerical approximations.

## First example

```sh
./bin/hallar_u_gpu examples/two-diagonal.dat-s
```

The [input file](two-diagonal.dat-s) contains just seven lines.

```text
2
1
2
1 1
0 1 1 2 0.5
1 1 1 1 1
2 1 2 2 1
```

The first four lines specify two equations, one matrix block of order two and the right-hand side $(1,1)$. The last two records fix $X_{11}=X_{22}=1$. The solver mirrors the off-diagonal entry $0.5$ and negates the SDPA objective, so it minimizes $-X_{12}$. Positive semidefiniteness implies $|X_{12}|\leq 1$. The all-ones matrix attains **−1**.

## General semidefinite programs

Pass any of these files directly to `./bin/hallar_u_gpu`. For the two mixed models, append `--n-equalities 1`.

| File | What it illustrates | Minimum |
| --- | --- | ---: |
| [blocks.dat-s](blocks.dat-s) | Two PSD blocks whose traces sum to one | 1 |
| [hybrid.hslr](hybrid.hslr) | Sparse and low-rank terms in the same matrix | 8 |
| [kron.hslr](kron.hslr) | A Kronecker product objective with a trace equality | 3 |
| [hermitian.hslr-c](hermitian.hslr-c) | A complex rank-one measurement | 1 |
| [free.hslr](free.hslr) | A trace equality with no upper bound supplied | 1 |
| [bounded.hslr](bounded.hslr) | The same equality with a redundant trace bound of 4 | 1 |
| [mixed.hslr](mixed.hslr) | One equality and one scalar inequality in HSLR | −0.4 |
| [mixed.dat-s](mixed.dat-s) | The same problem in sparse SDPA | −0.4 |

For example, both commands below impose $X_{11}+X_{22}=1$ and $X_{11}\leq 0.4$. The diagonal matrix with entries $0.4$ and $0.6$ minimizes $-X_{11}$.

```sh
./bin/hallar_u_gpu examples/mixed.hslr --n-equalities 1
./bin/hallar_u_gpu examples/mixed.dat-s --n-equalities 1
```

## Matrix completion

```sh
./bin/hallar_u_gpu examples/completion.hslr
```

[completion.hslr](completion.hslr) fixes the diagonal of a two-by-two matrix to $5$ and $3$. The minimum nuclear norm is **8**, attained by the diagonal completion.

## Maximum stable set

```sh
./bin/hallar_u_gpu examples/cycle.hslr
```

[cycle.hslr](cycle.hslr) stores the negative all-ones objective as a rank-one factor. The minimum is **−2**, so the Lovász theta value of the four-cycle is **2**.

## Phase retrieval

[hermitian.hslr-c](hermitian.hslr-c) demonstrates a single intensity measurement in text form. The [PhaseLift interface](../docs/guide.md#phase-retrieval) accepts a user-supplied binary file for coded-diffraction measurements.

## Quadratic assignment

```sh
./bin/hallar_u_gpu qap examples/qap3.dat --eps 1e-2 --eps-gap 1e-2
./bin/hallar_u_gpu examples/qap3.hslr --eps 1e-2 --eps-gap 1e-2
```

The [QAPLIB file](qap3.dat) and [structured HSLR file](qap3.hslr) specify the same SDP relaxation with different objective scaling. For the first command, use the last field of `QAP_OBJECTIVE` to compare the primal value in original units with the second command.

The best of the six permutations has cost **56**. This is the discrete assignment optimum. A feasible permutation supplies an upper bound, while the exact SDP optimum supplies a lower bound. A numerical primal value at finite tolerance need not be a lower bound.
