# Ściąga: IO, funktory i monoidy

| Potrzebujesz… | Użyj… |
| --- | --- |
| Wykonać dwie akcje i zignorować pierwszy wynik | `a >> b` |
| Wybrać drugą akcję po uzyskaniu wyniku pierwszej | `a >>= f` lub odpowiednie `do` |
| Zmienić jeden wynik w kontekście | `f <$> x` |
| Zastosować opakowaną funkcję do opakowanego argumentu | `ff <*> x` |
| Podnieść wartość do kontekstu | `pure x` |
| Połączyć elementy jednego monoidu | `mconcat xs` |
| Zamienić każdy element na monoid i połączyć | `foldMap f xs` |

```text
fmap  : (a -> b)       -> f a -> f b
<*>   : f (a -> b)     -> f a -> f b
>>=   : IO a -> (a -> IO b)  -> IO b     [dla IO]
<>    : a -> a -> a                    [dla Semigroup]
```

## Najczęstsze pułapki

- `IO a` jest akcją, nie jej wynikiem. `map print xs` tworzy listę akcji i sam nie drukuje.
- `return` i `pure` nie przerywają bloku `do`.
- `Functor Tree` oczekuje konstruktora typu; `Eq (Tree a)` oczekuje gotowego typu.
- `(+ ) <$> Just 1` ma w środku funkcję, nie liczbę.
- `Just Nothing` różni się od `Nothing`.
- Listowe `<*>` daje wszystkie kombinacje; `Either` zachowuje pierwszy lewy wynik.
- Łączność dotyczy nawiasów, przemienność kolejności. GHC samych praw instancji nie sprawdza.
- `length (Just xs)` liczy jedno opakowane pole; `length <$> Just xs` liczy elementy w `xs`.

## Jak sprawdzać w GHCi

- `:type (length <$> getLine)` pokaże `IO Int`; nie uruchamia akcji.
- `:kind Either String` pokaże konstruktor z brakującym jednym parametrem.
- `:info Applicative` pokaże klasę, metody i widoczne instancje.
- `import Data.Monoid` udostępni m.in. `Sum`, `Product`, `Any` i `All`.
