# Functor: zmień wynik w kontekście

## Typ i rodzaj typu

```haskell
fmap :: Functor f => (a -> b) -> f a -> f b
(<$>) :: Functor f => (a -> b) -> f a -> f b
```

`f` jest konstruktorem typu o rodzaju `Type -> Type` (w GHCi często `* -> *`). Polecenie `:kind Maybe` opisuje konstruktor czekający na parametr, a `:kind Maybe Int` gotowy typ. `Either` potrzebuje dwóch parametrów, więc jego instancja to `Functor (Either e)`: typ błędu jest już ustalony.

| Kontekst | Co robi fmap? |
| --- | --- |
| `[]` | Przekształca elementy jak map, zachowując pozycje. |
| `Maybe` | Działa na polu Just, pozostawia Nothing. |
| `Either e` | Zmienia Right, zachowuje Left. |
| `IO` | Buduje akcję wykonującą pierwotną akcję i przekształcającą jej wynik. |

```haskell
fmap (+1) (Just 3)                         -- Just 4
fmap (+1) (Left "blad" :: Either String Int) -- Left "blad"
fmap (fmap (*2)) [Just 1, Nothing, Just 3] -- [Just 2,Nothing,Just 6]
lineLength = length <$> getLine           -- IO Int
```

Dwa `fmap` odpowiadają dwóm warstwom: zewnętrzne obsługuje listę, wewnętrzne `Maybe`. Gdy masz `IO (Maybe Int)`, do zmiany liczby też potrzebujesz dwóch warstw.

## Własny funktor dla drzewa

```haskell
data Tree a = Empty | Node (Tree a) a (Tree a)
  deriving (Show, Eq)

instance Functor Tree where
  fmap _ Empty = Empty
  fmap f (Node l x r) = Node (fmap f l) (f x) (fmap f r)
```

Nie pisz `instance Functor (Tree a)`: `Tree a` jest gotowym typem, a klasa potrzebuje konstruktora. Porównaj z `instance Eq a => Eq (Tree a)`, gdzie `Eq` oczekuje gotowego typu. Mapowanie zachowuje kształt, ale nie porządek wartości: `fmap negate` może zniszczyć porządek BST.

## Prawa: kompilacja to za mało

- Identyczność: `fmap id = id`.
- Złożenie: `fmap (g . f) = fmap g . fmap f`.

Implementacja `Rev (reverse (map f xs))` dla opakowania listy ma właściwy typ, ale odwraca listę nawet dla `id`. Łamie też złożenie: jedno mapowanie odwraca raz, a dwa mapowania odwracają dwa razy. GHC nie udowadnia tych praw przy kompilacji.
