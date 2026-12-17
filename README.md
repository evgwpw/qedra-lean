# qedra-lean

[English](#english) · [Русский](#русский)

## English

Machine-checked proofs, in [Lean 4](https://lean-lang.org/) with
[Mathlib](https://github.com/leanprover-community/mathlib4), of results computed by the
[Qedra](https://github.com/evgwpw/Qedra) computer algebra system. The goal is that every answer Qedra
gives can be backed by a proof anyone can re-check.

Current contents:

* **Antiderivatives.** For an answer `F` to `∫ f(x) dx` there is a theorem `HasDerivAt F (f x) x`
  on an explicit domain, so the answer is proved correct, not just tested.
* **Non-elementary integrals.** For integrands such as `exp(x^2)`, `exp(-x^2)` or `r(x)·exp(x^2)`,
  theorems state that **no elementary antiderivative exists** (Liouville's theorem and the Risch
  equation over the rational function field `k(x)`).

More areas (simplification, equations, limits and other symbolic results) will be added as their
proofs are ready. The repository is being populated from the Qedra sources; the layout, the theorem
index and the API documentation will appear here.

### License

Our code is released under the [Zero-Clause BSD license](LICENSE): use it for any purpose, no
attribution required. Files copied or derived from other projects keep their original license; they
are listed with their source and license in `NOTICE`.

## Русский

Машинно проверяемые доказательства на [Lean 4](https://lean-lang.org/) с
[Mathlib](https://github.com/leanprover-community/mathlib4) для результатов системы компьютерной
алгебры [Qedra](https://github.com/evgwpw/Qedra). Цель — чтобы каждый ответ Qedra подкреплялся
доказательством, которое может перепроверить любой.

Сейчас здесь:

* **Первообразные.** Для ответа `F` к `∫ f(x) dx` — теорема `HasDerivAt F (f x) x` на явно заданной
  области: ответ доказан, а не только проверен на примерах.
* **Неэлементарные интегралы.** Для подынтегральных функций вида `exp(x^2)`, `exp(-x^2)`,
  `r(x)·exp(x^2)` — теоремы о том, что **элементарной первообразной не существует** (теорема Лиувилля
  и уравнение Риша над полем рациональных функций `k(x)`).

Дальше — другие области (упрощение, уравнения, пределы и прочие символьные результаты), по мере
готовности доказательств. Репозиторий наполняется из исходников Qedra; раскладка, указатель теорем и
документация появятся здесь.

### Лицензия

Наш код — под [лицензией Zero-Clause BSD](LICENSE): любое использование, ссылка на авторов не
требуется. Файлы, скопированные или производные из других проектов, сохраняют исходную лицензию;
источник и лицензия каждого — в `NOTICE`.
