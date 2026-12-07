# Ćwiczenia do wykładu 5

Zapisz odpowiedzi na kartce, zanim rozwiniesz rozwiązania. Przy pytaniach o IO podaj osobno efekt i zwracany wynik.

## A. IO i do

1. Jakie typy mają `getLine`, `getLine >>= putStrLn` i `putStrLn "?" >> getLine`?
2. Czy `length (map print [3,4])` wypisuje 3 i 4?
3. Co zrobi `pure () >> putStrLn "dalej"`?
4. Zapisz `do { s <- getLine; putStrLn (s ++ "!") }` przez operator i lambdę.
5. Dlaczego `do { let s = getLine; putStrLn s }` nie działa?

## Rozwiązania A

1. Odpowiednio `IO String`, `IO ()`, `IO String`.
2. Nie. Wynik to liczba 2, a elementy listy to opisy akcji.
3. Wypisze `dalej`. Pierwsza akcja nie ma efektu.
4. `getLine >>= \s -> putStrLn (s ++ "!")`.
5. Nazwa `s` ma typ `IO String`, a funkcja potrzebuje `String`. Użyj `s <- getLine`.

## B. Functor i Applicative

6. Co daje `fmap (fmap (+1)) [Just 2, Nothing]`?
7. Jakiego rodzaju wymaga `Functor`: `Type` czy `Type -> Type`? Który nagłówek pasuje do drzewa?
8. Rozpisz wynik `(,) <$> [1,2] <*> ['x','y']`.
9. Wyjaśnij różnicę między `safeDiv <$> Just 6 <*> Just 0` a `safeDiv <$> Just 6 <*> Nothing`.
10. Co daje `(+) <$> (Left "x" :: Either String Int) <*> Left "y"`?
11. Które prawo łamie `fmap`, które odwraca listę nawet dla `id`?

## Rozwiązania B

6. `[Just 3,Nothing]`: pierwsze mapowanie przechodzi listę, drugie przekształca ewentualną liczbę.
7. `Type -> Type`: `instance Functor Tree where ...`, bez parametru wartości.
8. `[(1,'x'),(1,'y'),(2,'x'),(2,'y')]`. Każde połączenie w tej kolejności.
9. `Just Nothing` oznacza że oba argumenty były dostępne, ale dzielenie nic nie zwróciło. `Nothing` oznacza brak argumentu.
10. `Left "x"`. Standardowe `Either` zachowuje pierwszy błąd.
11. Identyczność. Taka implementacja zazwyczaj łamie też złożenie.

## C. Monoid i Foldable

12. Podaj `mempty` dla listy, `Sum Integer`, `Product Integer`.
13. Podaj kontrprzykład wykazujący, że odejmowanie nie jest łączne.
14. Jakie są wyniki `length (Just "abc")` oraz `length <$> Just "abc"`?
15. Co daje `foldMap show t` dla drzewa z 1 po lewej, 2 w korzeniu i 3 po prawej, jeśli `foldMap` używa porządku inorder?
16. Policz `Stats` dla `[2,4]` i `[9]`, a potem średnią całości.

## Rozwiązania C

12. `[]`, `Sum 0`, `Product 1`.
13. `(8-3)-2 = 3`, ale `8-(3-2) = 7`.
14. `1` i `Just 3`: pierwszy liczy elementy w `Maybe`, drugi długość opakowanego tekstu.
15. `"123"`. Każdy wynik `show` jest napisem, łączymy je przez konkatenację.
16. `Stats 2 6 <> Stats 1 9 = Stats 3 15`, czyli średnia 5.

[Przejdź do quizu z wykładu 5](../quizy/index.html?wyklad=5).
