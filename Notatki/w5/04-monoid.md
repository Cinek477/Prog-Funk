# Semigroup, Monoid i Foldable

## Prawa i przykłady

```text
(<>)   :: Semigroup a => a -> a -> a
mempty :: Monoid a => a
mconcat :: Monoid a => [a] -> a

(x <> y) <> z = x <> (y <> z)
mempty <> x = x
x <> mempty = x
```

`Semigroup` daje operację łączną; `Monoid` dodaje neutralny element z obu stron. **Łączność nie oznacza przemienności.** Napisy można przegrupować, ale zamiana kolejności zmienia wynik: `"ab" <> "cd"` daje `"abcd"`, nie `"cdab"`. Odejmowanie nie jest łączne: `(8-3)-2 = 3`, ale `8-(3-2) = 7`.

| Typ | Operacja | Element neutralny |
| --- | --- | --- |
| Lista (także String) | `++` | `[]` |
| `Sum Integer` | Dodawanie | `Sum 0` |
| `Product Integer` | Mnożenie | `Product 1` |
| `Any` | Logiczne lub | `Any False` |
| `All` | Logiczne i | `All True` |

`Sum`, `Product`, `Any` i `All` są w `Data.Monoid`. Opakowania rozróżniają operacje na tej samej reprezentacji; `getSum` i `getProduct` wydobywają liczbę.

## Średnia: gromadź sumę i licznik, nie średnie

```haskell
data Stats = Stats Integer Integer deriving (Show, Eq)

instance Semigroup Stats where
  Stats c s <> Stats d t = Stats (c+d) (s+t)

instance Monoid Stats where
  mempty = Stats 0 0

single :: Integer -> Stats
single x = Stats 1 x

mean :: Stats -> Maybe Double
mean (Stats 0 _) = Nothing
mean (Stats c s) = Just (fromInteger s / fromInteger c)
```

Dla grup `[1,2]` i `[6]` powstaje `Stats 2 3 <> Stats 1 6 = Stats 3 9`, więc średnia to 3, a nie średnia 1,5 i 6. Pusta grupa sama w sobie nie ma średniej. Tutaj suma jest w `Integer`, co unika błędów zaokrąglenia przy składaniu. Na slajdzie suma jest w `Double`: zmiana nawiasów przy liczbach zmiennoprzecinkowych może zmienić wynik.

## foldMap: mapowanie plus łączenie

```haskell
import Data.Monoid (Sum(..))

data Tree a = Empty | Node (Tree a) a (Tree a)

instance Foldable Tree where
  foldMap _ Empty = mempty
  foldMap f (Node l x r) = foldMap f l <> f x <> foldMap f r

t :: Tree Int
t = Node (Node Empty 1 Empty) 2 (Node Empty 3 Empty)

-- getSum (foldMap Sum t) = 6
-- foldMap show t = "123"
```

`foldMap :: (Foldable t, Monoid m) => (a -> m) -> t a -> m`. W tym drzewie kolejność to **lewo–korzeń–prawo**. Zmiana kolejności zmieni napis, choć suma zwykłych liczb pozostanie ta sama. `length (Just "abc")` daje 1 (jeden element w `Maybe`), a `length <$> Just "abc"` daje `Just 3` (liczysz znaki wewnątrz). Funkcje takie jak `maximum` mogą nadal być częściowe dla pustej struktury.
