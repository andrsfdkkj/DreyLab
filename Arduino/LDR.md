Projeto básico utilizando: Arduino UNO, Protoboard, Jumpers, 3 Leds (Azul, Amarelo, Vermelho), LDR, 1 Resistor 10k ohms, 3 Resistores 1k ohms.
```
// Leds Vermelho, Amarelo e azul respectivamente.
#define RED A4
#define YLW A2
#define BLU A0

// Fotoresistor (LDR)
#define LDR A5

void setup() {
  // Iniciando o Monitor serial para acompanhar o valor de entrada do LDR
  Serial.begin(9600);

  // Declarando o funcionamento do pino do LDR
  pinMode(LDR,INPUT);

  //Declarando o funcionamentos dos pinos dos LEDs
  pinMode(RED,OUTPUT);
  pinMode(YLW,OUTPUT);
  pinMode(BLU,OUTPUT);

}

void loop() {
  
  int valorDoLDR = analogRead(LDR);

  Serial.print("Valor LDR: ");
  Serial.println(valorDoLDR);
  delay(500);

  if(valorDoLDR <= 1023 && valorDoLDR >= 582){

    digitalWrite(RED, 1);
    digitalWrite(YLW, 0);
    digitalWrite(BLU, 0);

  }

  if(valorDoLDR <= 582 && valorDoLDR >= 341){

    digitalWrite(RED, 0);
    digitalWrite(YLW, 1);
    digitalWrite(BLU, 0);
    
  }
  if(valorDoLDR <= 341 && valorDoLDR >= 0){

    digitalWrite(RED, 0);
    digitalWrite(YLW, 0);
    digitalWrite(BLU, 1);

  }
}
```
