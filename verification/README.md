# Verification

Only the table of growth constants in the paper rests on computation. Run both programs from the repository root.

| Command                                         | Needs           | What it shows                                                  |
|-------------------------------------------------|-----------------|----------------------------------------------------------------|
| `python3 verification/transfer.py 3`            | Python 3, SymPy | The table: denominators and growth constants for k = 0 to 3    |
| `python3 verification/check_enumeration.py`     | Python 3        | The formula for k = 1, and the denominators by a second route  |

`transfer.py` builds the transfer system in the proof of the rationality theorem, with one state for each composition
of an integer at most k + 1, and solves it symbolically over the rationals. It compares the series with an exhaustive
count of k-thin sets on small grids. The growth constants are printed in floating point from the exact denominators.

`check_enumeration.py` counts k-thin sets by a row recursion, compares the counts for k = 1 with the explicit formula,
and fits the denominators of the generating functions to the counts.

The denominator for k = 3, which the table does not print, is

```text
x^7*y^3 - 3*x^7*y^2 + 3*x^7*y - x^7 + 3*x^6*y^4 - 14*x^6*y^3 + 25*x^6*y^2 - 21*x^6*y + 7*x^6 + 4*x^5*y^5 -
25*x^5*y^4 + 65*x^5*y^3 - 90*x^5*y^2 + 66*x^5*y - 21*x^5 + 3*x^4*y^6 - 25*x^4*y^5 + 85*x^4*y^4 - 163*x^4*y^3 +
186*x^4*y^2 - 120*x^4*y + 35*x^4 + x^3*y^7 - 14*x^3*y^6 + 65*x^3*y^5 - 163*x^3*y^4 + 250*x^3*y^3 - 241*x^3*y^2
+ 136*x^3*y - 35*x^3 - 3*x^2*y^7 + 25*x^2*y^6 - 90*x^2*y^5 + 186*x^2*y^4 - 241*x^2*y^3 + 198*x^2*y^2 -
96*x^2*y + 21*x^2 + 3*x*y^7 - 21*x*y^6 + 66*x*y^5 - 120*x*y^4 + 136*x*y^3 - 96*x*y^2 + 39*x*y - 7*x - y^7 +
7*y^6 - 21*y^5 + 35*y^4 - 35*y^3 + 21*y^2 - 7*y + 1
```

No other statement of the paper rests on computation. The asymptotic statements are proved in the text.

`SHA256SUMS` lists the two programs. `sha256sum -c verification/SHA256SUMS` checks them. The paper prints the SHA-256 of
that file, and `make check` compares the two.
