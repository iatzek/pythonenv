🇵🇱 Polski | 🇬🇧 [English](README.md)

# Przygotowanie środowiska dla MS Windows

## 1. Interpreter Python

1. Uruchom terminal (cmd.exe).
2. Wydaj polecenie ```python```. Jeżeli interpreter jest dostępny (i się uruchomi), można z niego wyjść np. poprzez ```exit```. Jeżeli nie, system zaproponuje instalację Pythona przygotowaną przez producenta Windows.
3. Instalacja z ustawieniami domyślnymi nie wymaga uprawnień administratora. Innymi słowy: _w trakcie instalacji należy zaakceptować domyślne odpowiedzi na pytania instalatora_.

__Uwaga:__ zainstalowany pakiet dostarcza zarówno intrpreter ```python```, jak i metainterpreter ```py``` (pozwala na wykonywanie pewnych operacji w oderwaniu od konkretnej wersji pythona, np. 3.12 vs 3.13).

## 2. Środowisko wirtualne

Zainstalowany jw. interpreter nie dostarcza bibliotek. Zgodnie z zaleceniami powinno się instalować w tzw. środowiskach wirtualnych.

Środowisko można utworzyć np. _ręcznie_:

1. otworzyć terminal w katalogu projektu ```cd katalog_projektu```
2. utworzyć środowisko: ```python -m venv .venv```
3. aktywować ```.venv\Scripts\activate.bat```

## 3. VS Code

1. Zainstaluj VS Code ze [strony producenta](https://code.visualstudio.com/).

![Wybór wersji](img/1_instalator.png)
2. Wybierz język.

![Wybór języka](img/2_jezyk.png)

3. Zainstaluj rozszerzenie dla języka Python:
    1. Skrót: ```CTRL-SHIFT-x```
    2. Python (Python language support...; Microsoft).
    3. __opcjonalnie:__ zainstaluj rozszerzenie Jupyter (Microsoft).

   ![Instalacja rozszerzenia](img/3_pythonext.png)

## 4. Przygotowanie projektu

1. Otwórz folder z projektem (np. ```oi_python```) i (przynajmniej w tym przypadku) zaufaj autorowi.

![Otwarcie folderu](img/4_openfolder.png)

![Otwarcie folderu - potwierdzenie](img/5_openfolder.png)

2. Utwórz/odtwórz środowisko wirtualne:
    1. ```CTRL-SHIFT-p```
    2. ```Python: Create environment``` (tutaj można zaznaczyć uwzględnienie pliku zależności: ```requirements.txt``` do automatycznej instalacji).
    3. Zależności można też instalować ręcznie:
       - otwórz terminal z aktywowanym środowiskiem ```CTRL + ` ```;
       - zainstaluj zależności z projektu ```pip install -r requirements.txt```;
       - zainstaluj zależności _ręcznie_ (np. obsługę modeli Yolo): ```pip install ultralytics```.

![Utworzenie środowiska](img/6_createenv.png)

![Terminal z aktywowanym środowiskiem](img/7_pip.png)