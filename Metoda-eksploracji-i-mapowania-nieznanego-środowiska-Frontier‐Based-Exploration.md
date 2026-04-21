Temat dotyczy roju robotów, których zadaniem jest autonomiczne pokrycie całego nieznanego obszaru oraz utworzenie jego mapy. Metoda Frontier-Based Exploration, w której roboty poruszają się do frontierów, czyli granic pomiędzy obszarem poznanym a nieznanym. Dzięki temu mapa jest stopniowo rozszerzana, a obszar nieznany systematycznie maleje. Roboty współpracują ze sobą, wymieniają informacje o otoczeniu oraz korzystają ze wspólnej mapy, dzieląc między sobą kolejne obszary pracy. Pozwala to uniknąć dublowania zadań i przyspiesza eksplorację przestrzeni. Jednostki utrzymują również określone odległości między sobą, co zapewnia równomierne rozmieszczenie na mapie. Każdy robot samodzielnie omija przeszkody i wybiera najlepszy kolejny frontier. Proces trwa do momentu pełnego pokrycia oraz zmapowania całego obszaru.


<img width="354" height="189" alt="Zrzut ekranu 2026-04-22 010606" src="https://github.com/user-attachments/assets/a33d7d91-4320-409f-8476-d1c8d9ac8353" />



Zalety:
- skuteczne pokrycie dużych obszarów i równomierne rozmieszczenie jednostek
- szybka eksploracja mapy dzięki równoległej pracy wielu robotów
- możliwość pracy w nowym i nieznanym środowisku, ponieważ roboty same tworzą mapę podczas eksploracji

Wady:
- ryzyko kolizji i zakłóceń ruchu, szczególnie przy dużej ilości robotów
- zależność od jakości czujników (błędne dane pogarszają działanie systemu)
- komunikacja może powodować opóźnienia lub błędy

