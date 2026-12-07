# Applicative: połącz wartości z tego samego kontekstu

## Po pierwszym argumencie zostaje funkcja

```haskell
pure  :: Applicative f => a -> f a
(<*>) :: Applicative f => f (a -> b) -> f a -> f b
```

Dla `(+)` i `Just 2` użycie `(+ ) <$> Just 2` daje funkcję dodającą 2 **wewnątrz** `Maybe`. Typ wyniku to `Num a => Maybe (a -> a)`. Dopiero `<*>` potrafi użyć tak opakowanej funkcji. `f <$> x <*> y` grupuje się jako `(f <$> x) <*> y`. Wszystkie konteksty muszą być tego samego rodzaju.

```haskell
(+) <$> Just 2 <*> Just 4                         -- Just 6
(*) <$> Just 2 <*> Nothing                        -- Nothing
(+) <$> [1,2] <*> [10,20]                         -- [11,21,12,22]
(+) <$> (Left "imie" :: Either String Int)
    <*> (Left "wiek" :: Either String Int)        -- Left "imie"
```

Zwykły listowy `Applicative` bierze wszystkie kombinacje, nie paruje pozycji jak `zipWith`. `Either` zwraca pierwszy `Left` od lewej; standardowa instancja nie zbiera wszystkich komunikatów. `pure 7 :: Maybe Int` daje `Just 7`; `pure 7 :: [Int]` daje `[7]`; `pure 7 :: IO Int` daje akcję bez efektu z wynikiem 7. Każdy `Applicative` musi też być funktorem.

## Walidacja formularza

```haskell
import Text.Read (readMaybe)

data Person = Person String Int deriving (Show, Eq)

validName :: String -> Maybe String
validName "" = Nothing
validName xs = Just xs

validAge :: String -> Maybe Int
validAge s = case readMaybe s of
  Just n | n >= 0 -> Just n
  _               -> Nothing

mkPerson :: String -> String -> Maybe Person
mkPerson n a = Person <$> validName n <*> validAge a
```

`Person` jest funkcją dwóch argumentów. Po pierwszym etapie masz `Maybe (Int -> Person)`, po drugim `Maybe Person`. `mkPerson "Ada" "20"` daje `Just (Person "Ada" 20)`, a pusty tekst zamiast imienia lub niepoprawny wiek daje `Nothing`.

## Granica: niezależne konteksty, zależny wynik

```haskell
safeDiv :: Integer -> Integer -> Maybe Integer
safeDiv _ 0 = Nothing
safeDiv x y = Just (x `div` y)

-- safeDiv <$> Just 6 <*> Just 0  daje Just Nothing
-- safeDiv <$> Just 6 <*> Nothing daje Nothing
```

W pierwszym przypadku oba argumenty są dostępne, więc wywołanie dochodzi do skutku i samo zgłasza brak wyniku. W drugim brakuje argumentu. To dwa różne miejsca w typie `Maybe (Maybe Integer)`.

Dwie akcje odczytu można połączyć jako `(,) <$> getLine <*> getLine`: dla `IO` wykonają się kolejno, a obie są już określone. Jeśli drugi krok ma zależeć od treści pierwszego (np. po odczytaniu imienia wypisz powitanie), użyj `>>=` lub `do` z wiązaniem wyniku.
