# Projekt: Oscyloskop – Arduino i sygnał PWM

## 1. Opis projektu

Projekt przedstawia wykorzystanie Arduino UNO do generowania sygnału PWM (Pulse Width Modulation) z możliwością regulacji jego wypełnienia za pomocą potencjometru.

Wygenerowany sygnał jest obserwowany na oscyloskopie w środowisku Tinkercad Circuits.

## 2. Wykorzystane elementy

- Arduino UNO R3
- Potencjometr obrotowy 10 kΩ
- Oscyloskop
- Przewody połączeniowe

## 3. Schemat połączeń

### Potencjometr:

- Lewa nóżka → 5V Arduino
- Środkowa nóżka → A0 Arduino
- Prawa nóżka → GND Arduino

### Oscyloskop:

- Kanał A (+) → pin 10 Arduino
- GND → GND Arduino

Projekt nie wymaga użycia płytki prototypowej.

## 4. Kod programu

```
void setup()
{
  pinMode(10, OUTPUT);
}

void loop()
{
  int pot = analogRead(0) / 4;

  analogWrite(10, pot);
}
```

## 5. Zasada działania

1. Arduino odczytuje wartość z potencjometru za pomocą wejścia analogowego A0.
2. Odczytana wartość mieści się w zakresie od 0 do 1023.
3. Wartość jest dzielona przez 4, aby uzyskać zakres od 0 do 255.
4. Funkcja `analogWrite()` generuje sygnał PWM na pinie 10.
5. Oscyloskop przedstawia wygenerowany sygnał w postaci przebiegu prostokątnego.

## 6. Czym jest PWM?

PWM (Pulse Width Modulation) to metoda sterowania urządzeniami elektronicznymi poprzez zmianę wypełnienia sygnału prostokątnego.

Przykładowe wartości:

- 0% – sygnał wyłączony.
- 25% – krótkie impulsy.
- 50% – impuls i przerwa mają podobną długość.
- 75% – dłuższy czas stanu wysokiego.
- 100% – sygnał stale w stanie wysokim.
