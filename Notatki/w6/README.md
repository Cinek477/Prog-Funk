# Wykład 6 — Monady

[Quiz z wykładu 6](../quizy/index.html?wyklad=6)

## Jak połączyć dwa kroki, które mogą się nie udać?

Spójrz na typy. Obie funkcje przyjmują liczbę, ale każda zwraca wynik w kontekście Maybe. Dlatego zwykłe składanie dec . half nie działa: dec oczekuje Int, a nie Maybe Int.

```haskell
import Control.Monad (join, (>=>), (<=<))

half, dec :: Int -> Maybe Int
half x | even x    = Just (x `div` 2)
       | otherwise = Nothing
dec x | x > 0     = Just (x-1)
      | otherwise = Nothing

chain :: Int -> Maybe Int
chain = half >=> dec >=> half
```

| Wejście | Pierwsze half | dec | Drugie half |
|---|---|---|---|
| 10 | Just 5 | Just 4 | Just 2 |
| 5 | Nothing | — | — |
| 0 | Just 0 | Nothing | — |
| 8 | Just 4 | Just 3 | Nothing |

## Który operator wybrać?

- `fmap` stosuje zwykłą funkcję do zawartości. Jeśli funkcja zwraca Maybe, dostajesz dwie warstwy: `half <$> Just 7` daje `Just Nothing`.
- `>>=` łączy gotowe obliczenie z funkcją. `Just 7 >>= half` daje `Nothing`. To samo co `join (fmap half (Just 7))`.
- `>=>` składa dwie funkcje. `(half >=> dec) 8` to `half 8 >>= dec`. W wersji `dec <=< half` kolejność zapisu jest odwrotna.
- `>>` odrzuca wartość pierwszego kroku, ale zachowuje jego efekt. `Nothing >> Just 9` nadal daje `Nothing`.

## Notacja do

```haskell
safeDiv :: Int -> Int -> Maybe Int
safeDiv _ 0 = Nothing
safeDiv x y = Just (div x y)

calc :: Int -> Int -> Maybe Int
calc a b = do
  x <- safeDiv 100 a
  let y = x + 1
  z <- safeDiv y b
  return (x + z)
```

W `calc 5 3` dostajesz kolejno x = 20, y = 21 i z = 7. Ostatnie wyrażenie daje Just 27. Zapis `x <- e` odpowiada `e >>= \x -> ...`, natomiast let nazywa zwykłą wartość. Return nie przerywa funkcji: wprowadza wynik do kontekstu, tak jak pure.

W Either String pierwsze Left kończy obliczenie jak Nothing, ale zachowuje komunikat. W liście każdy kolejny krok działa dla każdej dostępnej wartości, a pusta lista usuwa daną gałąź.

## Trzy podobne wyrażenia

```haskell
map  (safeDiv 12) [2,0,3]  -- [Just 6,Nothing,Just 4]
mapM (safeDiv 12) [2,0,3]  -- Nothing
mapM (safeDiv 12) [2,3]    -- Just [6,4]
```

Map zachowuje osobne wyniki. MapM zbiera je w jednym kontekście. Dla list oznacza to wszystkie kombinacje: `mapM (\x -> [x,-x]) [1,2]` daje cztery listy, nie dwie.

## Stan, parser i dziennik

- `runState :: State s a -> s -> (a,s)` zwraca wynik i nowy stan. Gdy pierwszy krok zwraca (x,s1), następny to `runState (f x) s1`, nie `runState (f x) s0`.
- `runParser :: Parser a -> String -> Maybe (a,String)` zwraca też resztę tekstu. Dla parsera sci wejście `"25e3x"` daje `Just (25000,"x")`. Funkcja parseAll odrzuci ten wynik, bo pozostał znak x.
- W Logged operator bind łączy wpisy w kolejności wykonania. Nawet przy `record "a" >> record "b"` w dzienniku zostają oba wpisy.

## Prawa monady

```haskell
return x >>= f   = f x
m >>= return     = m
(m >>= f) >>= g  = m >>= (\x -> f x >>= g)
```

Dwa pierwsze prawa mówią, że return nie wprowadza dodatkowych efektów. Trzecie pozwala zmieniać nawiasy bez zmiany kolejności kroków. Kompilator sprawdza typy, ale nie dowodzi tych równości.

## Ćwiczenia

1. Oblicz `(dec >=> half) 9` i `(half >=> dec) 9`.
2. Co zwróci `mapM half [2,4,5]`? Co zmieni zastąpienie mapM przez map?
3. Czy `parseAll sci "25e3"` zwróci tę samą wartość co `runParser sci "25e3"`?

## Rozwiązania

1. Pierwsze wyrażenie daje Just 4, bo 9 przechodzi w 8. Drugie daje Nothing, bo 9 jest nieparzyste.
2. MapM zwraca Nothing dla całego obliczenia. Map zwraca [Just 1,Just 2,Nothing].
3. Oba rozpoznają liczbę 25000. ParseAll zwraca Just 25000, a runParser zwraca Just (25000,"") z pustą resztą.
