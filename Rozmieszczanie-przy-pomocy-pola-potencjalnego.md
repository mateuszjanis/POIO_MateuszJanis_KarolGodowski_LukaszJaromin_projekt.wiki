## Projekt rozmieszczania mobilnej sieci czujników z wykorzystaniem pól potencjalnych

Niniejsza praca rozpatruje problem rozmieszczania mobilnej sieci czujników w nieznanym środowisku. Mobilna sieć czujników składa się z rozproszonego zbioru węzłów, z których każdy posiada zdolności detekcji, obliczeń, komunikacji oraz przemieszczania się.

Takie sieci są zdolne do samorozmieszczania się. Rozpoczynając od zwartej konfiguracji początkowej, węzły sieci mogą rozproszyć się w taki sposób, aby zmaksymalizować obszar „pokryty” przez sieć.

W projekcie przedstawiono podejście do rozmieszczania oparte na polach potencjalnych. Pola te są konstruowane w taki sposób, aby każdy węzeł był odpychany zarówno przez przeszkody, jak i przez inne węzły, co wymusza rozprzestrzenienie się sieci w całym środowisku. Zaproponowane podejście jest zarówno rozproszone, jak i skalowalne.

Wzór na obliczenie pola potencjalnego pochodzącego od przeszkody bądź innego robota:
<img width="315" height="122" alt="image" src="https://github.com/user-attachments/assets/662d3003-b2c0-4968-9477-39e8ca162ae1" />

<img width="600" height="248" alt="image" src="https://github.com/user-attachments/assets/511c2717-4ffe-47bd-acbc-c4c18520d089" />
<img width="600" height="248" alt="image" src="https://github.com/user-attachments/assets/00b489f1-38b0-46a9-911f-8f07fdca0dfb" />
<img width="600" height="248" alt="image" src="https://github.com/user-attachments/assets/9027b9f7-eac6-4a37-83a9-16dd8cdc0570" />

**Zalety**
* prosty algorytm wyliczania kierunku i prędkości poruszania się robotów.
* łatwa skalowalność.
* brak potrzeby systemu nadrzędnego.

**Wady**
* brak pewności pokrycia całej powierzchni.
* efekt mocno zależny od ilości robotów.
