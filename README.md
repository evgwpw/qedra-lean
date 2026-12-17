# qedra-lean

Machine-checked certificates for symbolic integration in [Lean 4](https://lean-lang.org/) with
[Mathlib](https://github.com/leanprover-community/mathlib4).

The [Qedra](https://github.com/evgwpw/Qedra) computer algebra system answers indefinite integrals.
This library certifies those answers in two ways:

* **Antiderivatives.** For an answer `F` to `∫ f(x) dx` there is a theorem `HasDerivAt F (f x) x`
  on an explicit domain, so the answer is proved correct, not just tested.
* **Non-elementary integrals.** For integrands such as `exp(x^2)`, `exp(-x^2)` or `r(x)·exp(x^2)`,
  theorems state that **no elementary antiderivative exists** (Liouville's theorem and the Risch
  equation over the rational function field `k(x)`).

The repository is being populated from the Qedra sources; the layout, the theorem index and the
API documentation will appear here.

## License

Our code is released under the [Zero-Clause BSD license](LICENSE): use it for any purpose, no
attribution required. Files copied or derived from other projects keep their original license; they
are listed with their source and license in `NOTICE`.
