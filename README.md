# AulaArduino4
## Projeto Arduino UNO: Semáforo

##  Descrição do Projeto
Este projeto visa criar um sistema de semáforo utilizando um Arduino UNO, LEDs e uma protoboard, agora com a adição de um botão que permite pausar o funcionamento do semáforo. O objetivo é montar fisicamente o semáforo e programá-lo para alternar entre as fases automaticamente, podendo ser pausado e retomado quando necessário.

## Parte 1: Montagem Física do Semáforo
A montagem consiste em:
- Conectar LEDs de cores vermelho, amarelo e verde a uma protoboard.
- Utilizar resistores para proteger os LEDs.
- Adicionar um botão para permitir a pausa do semáforo.
- Garantir que a disposição dos fios seja organizada para melhor visualização.

### Materiais Necessários
- 1 Arduino UNO
- 1 Protoboard
- 3 LEDs (Vermelho, Amarelo e Verde)
- 3 Resistores (220Ω)
- Jumpers para conexões


## Parte 2: Programação e Lógica do Semáforo
O comportamento do semáforo deve seguir o seguinte ciclo:
- **6 segundos** no vermelho (pare!)
- **2 segundos** no amarelo (atenção!)
- **2 segundos** no verde (avance!)
- **+2 segundos** no verde (tempo adicional)
- **2 segundos** no amarelo (atenção!)

Quando o botão é pressionado, o semáforo entra em pausa até que o botão seja liberado, permitindo controlar manualmente a pausa e retomada.

### 📜 Código Arduino UNO
```cpp
//definição dos pinos para cada LED e botão
int vermelho = 10;
int amarelo = 12;
int verde = 11;

void setup() {
  Serial.begin(9600);

  //configura os pinos dos LEDs como saída, utilizando ponteiros.
  int *pinoVerde = &verde;      
  int *pinoAmarelo = &amarelo;  
  int *pinoVermelho = &vermelho;

  //usando os ponteiros para configurar os pinos
  pinMode(*pinoVermelho, OUTPUT);
  pinMode(*pinoAmarelo, OUTPUT);
  pinMode(*pinoVerde, OUTPUT);
}

//função para acender um LED e apagar os outros LEDs usando ponteiros
void acenderLED(int *ledAcender, int *ledApagar1, int *ledApagar2, const char *mensagem) {
  digitalWrite(*ledAcender, 1);   
  digitalWrite(*ledApagar1, 0);   
  digitalWrite(*ledApagar2, 0);   
  Serial.println(mensagem);
  delay(2000);
}

void loop() {
   //ciclo do semáforo
  acenderLED(&vermelho, &amarelo, &verde, "pare!"); //acende o vermelho
  delay(6000);

  acenderLED(&amarelo, &vermelho, &verde, "atenção!"); //acende o amarelo

  acenderLED(&verde, &vermelho, &amarelo, "avance!"); //acende o verde

  Serial.println("Tempo adicional");
  delay(2000);
}
```
## Imagens do Projeto

![Circuito no Protoboard](assets/circuito.jpg)
![Circuito no Protoboard2](assets/circuito2.jpg)

## 🎥 Demonstração em Vídeo
[Link para o vídeo](https://drive.google.com/file/d/1jU5D4EFoheuEEEWWk9UlM4xI6LpbsrgQ/view?usp=sharing)

