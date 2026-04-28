PFSM (Probabilistic Finite State Machine) to model sterowania dyskretnego, w którym przejścia między stanami odbywają się z określonymi prawdopodobieństwami, zależnymi od aktualnego stanu i danych wejściowych (np. sensorycznych).  

Decyzje o zmianie stanu są podejmowane na podstawie lokalnych informacji i losowania zgodnego z przyjętym rozkładem przejść. Każda decyzja jest wybierana przez pojedyncze roboty co umożliwia uzyskanie złożonego, emergentnego zachowania całego roju bez potrzeby centralnego sterowania. 

W projekcie każdy pojedynczy robot podejmuje decyzje o eksploracji, omijaniu przeszkód czy komunikacji. 

 

<img width="850" height="597" alt="Simplified-illustration-of-Mandarinas-software-modules-assembled-into-a-probabilistic" src="https://github.com/user-attachments/assets/1cbe1f55-052a-4287-bcff-7b3bdb75552f" />



Zalety 

* * Skalowalność 

* * Brak centralnego sterowania  

* * Odporność na szum 

* * Adaptacyjne zachowanie roju 

* * Brak występowania identycznych ruchów roju robotów 

 

Wady 

* * Wymóg określenia prawdopodobieństwa przejścia 

* * Brak współpracy między robotami 

* * Duże prawdopodobieństwo nadmiernego badania tych samych części obszaru 