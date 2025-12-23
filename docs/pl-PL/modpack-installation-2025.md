# Instalacja modpacka

### Wymagania

- Serwer Minecraft wspierający modyfikacje **Fabric** / **Forge**  
(w przypadku Craftserve: pakiet Ametyst)

### Ogólne informacje

* Mody na serwerze można wgrać na 3 sposoby:

  - Pobierając paczkę serwerową z tego samego miejsca, co paczka kliencka

  - Szukając paczki serwera na innych stronach związanych z autorem

  - Samemu selekcjonując mody w paczce serwerowej i odrzucając te, które dotyczą klienta

* Każda metoda jest taka sama - różnica polega jedynie na pozyskaniu paczki serwerowej

* Podczas istalacji paczki **NIE** wrzucamy nastepujących elementów (są one tworzone automatycznie na serwerze):

  - folder: `libraries` (jeśli się znajduje)

  - pliki, które w archiwum nie znajdują się w folderach (są to pliki konfiguracyjne)

* Poniżej zostanie opisany każdy ze sposobów

### 1. Instalacja z paczki serwerowej

1. Poszukaj interesującej Cię paczki. Najczęściej można je znaleźć na stronie [Curseforge](https://www.curseforge.com/minecraft/search?class=modpacks&page=1&pageSize=20&sortBy=relevancy), lub bezpośrednio w `aplikacji Curseforge`.

    - Widok na stronie:

      ![Widok na stronie](./img/modpack-installation-2025/client-pack-web.png)

    - Widok w aplikacji:

      ![Widok w aplikacji](./img/modpack-installation-2025/client-pack-app.png)

2. Zainstaluj paczkę u siebie na komputerze i sprawdź, czy wszystko poprawnie działa.

3. Pobierz paczkę serwerową:

    - Widok na stronie - paczkę można pobrać na dwa sposoby:

      - Z poziomu listy plików:

        ![Widok na stronie - lista plików](./img/modpack-installation-2025/server-pack-web-files-list.png)

      - Z poziomu wybranej wersji:

        ![Widok na stronie - wybrana wersja](./img/modpack-installation-2025/server-pack-web-selected-version.png)

    - Widok w aplikacji:

      ![Widok w aplikacji](./img/modpack-installation-2025/server-pack-app-selected-version.png)

4. Zmień silnik na panelu serwera na taki sam, jaki wykorzystuje paczka i uruchom serwer. Dzięki temu zostaną wygenerowane wszystkie pliki, które są konieczne do poprawnego działania serwera.  
Po uruchomieniu serwera wyłącz go i usuń folder `world`, aby uniknąć problemów z generowaniem świata po wgraniu modów.

5. <a id="modpack-processing"></a>Jeżeli w paczce serwerowej znajduje się plik `server.properties` należy sprawdzić wartość przypisaną do `level-type`. Są to wskazania do generatora świata, więc jeśli paczka będzie wykorzystywała własne, a my ich nie podmienimy, to świat nie będzie kompletny.  
Tą wartość należy skopiować i podmienić w pliku `server-properties` na panelu `Craftserve`.

6. Usuń nadmiarowe pliki z paczki serwerowej.  
Paczka serwerowa najczęściej jest tak skonstruowana, że umożliwia uruchomienie serwera u siebie, lokalnie na komputerze. Instalując tę paczkę na `Craftserve` należy pominąć wszystkie pliki, które dotyczą uruchamiania serwera - hosting posiada je we włanym sakresie.  
Pliki, które będą usuwane, są tworzone bezpośrednio na stronie Craftserve. Jeśli zostałyby pozostawione, może to skutkować problemem podczas dołączania, lub niepoprawnym wyświetlaniem niekompatybilnych modów na liście serwerów.  
Z paczki należy usunąć wszystkie pliki, które są "luzem", a także folder `libraries`. Poniżej przykładowy widok archiwum:

    ![Widok plików do usunięcia](./img/modpack-installation-2025/server-pack-delete-files.png)

7. Po usunięciu plików należy spakować wszystko do archiwum `.zip` w taki sposób, aby wewnątrz nie było nadmiarowych zagnieżdżeń katalogów - to ważne, gdyż chcemy, aby po wypakowaniu na serwerze wszystkie pliki trafiły na właściwe miejsce.

8. Oczyszczoną paczkę należy wrzucić na serwer. Najlepiej wykorzystać do tego dedykowane narzędzia (takie jak `FileZilla`).

9. Po wrzuceniu paczki na serwer należy ją rozpakować z poziomu widoku plików na panelu craftserve.

    ![Rozpakowanie plików](./img/modpack-installation-2025/craftserve-unpack.png)

10. Ostatnim krokiem jest dostosowanie wrzystich parametrów serwera.  
Grając na modach, często mamy przedmioty, które umożliwiają latanie. Warto włączyć tę opcję (`allow-flight`), aby uniknąć wyrzucania z serwera za latanie.

11. Po wykonaniu wszystkich akcji, serwer **powinien** uruchomić się poprawnie.

### 2. Pozyskanie paczki serwerowej z innych źródeł - FTB

1. Jeżeli zdecydujemy się na instalację paczki modów typu FTB, to paczka serwerowa jest ukryta w instalatorze serwera.  
Należy wejść na stronę [FTB - Modpacks](https://www.feed-the-beast.com/modpacks?sort=featured) i wyszukać naszą paczkę.

2. Następnie trzeba pobrać instalator paczki  
(wybrać odpowiednią wersję, a następnie kliknąć `Windows`)

    ![Instalator paczki](./img/modpack-installation-2025/FTB-server-files.png)

3. Należy utworzyć nowy folder i wrzucić do niego pobrany plik.

4. Następnie uruchomić plik i klikać odpowiednie przyciski, gdy instalator nas pyta:

    - Do you want to continue? - Klikamy `y`

    - Do you want to install Java? - Klikamy `n`

    - Trzeba poczekać, aż paczka serwerowa się pobierze

    - Would you like to run the neoforge installer? - Klikamy `n`

5. Teraz można przejść do [Kroku 5](#modpack-processing) w **Instalacji paczki serwerowej**

### 3. Pozyskanie paczki serwerowej z innych źródeł - Discord

1. W niekótrych przypadkach paczka serwerowa nie jest dostępna nigdzie, za wyjątkiem dedykowanego serwera `Discord` dla danej paczki.

2. Należy w opisie paczki (np na `Curseforge`) znaleźć **informacje o discordzie** danej paczki.

3. Następnie sprawdzić dany `Discord` i poszukać informacji o paczce serwerowej - trudno to lepiej opisiać, ponieważ ten krok jest najbardziej nieprzewidywalny.

4. Teraz można przejść do [Kroku 5](#modpack-processing) w **Instalacji paczki serwerowej**

### 4. Samodzielna selekcja modów

1. Jeżeli paczka nie jest dostepna nigdzie, to trzeba przejść do najgorszego możliwego sposobu na pozyskanie jej - samodzielnej selekcji modów w celu sprawdzenia, które z nich są wyłącznie jako client-side - te należy usunąć.

2. Wybieramy naszą paczkę modów i wchodzimy w szczegóły kolejnych modów.

3. Jeżeli mod jest opisany jako `client-side` oraz `server-side` to taki mod należy wrzucić do osobnego folderu mods.

4. Jeżeli mod jest opisany tylko jako `client-side` wtedy pomijamy go.

5. Po selekcji należy przekopiować również foldery konfiguracyjne modów (typu `config`, `kubejs` i inne)

6. Ta metoda nie gwarantuje, że serwer zadziała od razu - trzeba się liczyć z tym, że serwer będzie trzeba **uruchamiać po kilka razy**, aby doprowadzić do jego stabilnego działania.

7. Teraz można przejść do [Kroku 5](#modpack-processing) w **Instalacji paczki serwerowej**

### 5. Postanowienia końcowe

1. Większość paczek serwerowych jest łatwo dostępna - nie powinno być dodatkowych problemów ze zdobyciem jej.

2. Wiele problemów mogło być już wcześniej rozwiązanych przez inne osoby na `Discord` - warto przeszukać historię wiadomości (stosując wyszukiwanie).

3. Jeżeli wszystko już zawiedzie, poproście o pomoc ludzi na `Discord`, na odpowiednich kanałach lub utwórzcie nowy wątek.  
Ewentualnie możecie też oznaczyć mnie, a postaram się w wolej chwili pomóc na ilę mogę - DJciurman.