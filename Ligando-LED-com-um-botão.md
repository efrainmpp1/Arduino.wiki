# Introdução

Muitas vezes utilizamos botões em nosso cotidiano para ligarmos luzes em nossa casa ou até equipamentos como carrinhos.O botão seria uma peça que nos permite pegar um circuito que está aberto,ou seja não esta em funcionamento,e fecha-lo fazendo assim a luz ser ligada.

# Montagem

![](http://2.bp.blogspot.com/-NknwQO9jW0k/TywuchMVu-I/AAAAAAAAACg/qg15lZoRLpU/s1600/Trab36%2B-%2BParte2%2B-%2BBot%25C3%25A3o%2Bcontrola%2BLED.jpg)

# Código

``` c++
 int led = 13;   
int botao = 12; 
 
//Variável que conterá os estados do botão (0 LOW, 1 HIGH).
int estadoBotao = 0;
 
//Método setup, executado uma vez ao ligar o Arduino.
void setup() {
  pinMode(led,OUTPUT);  //Definindo pino digital 13 como de saída.
  pinMode(botao,INPUT); //Definindo pino digital 12 como de entrada. 
}
 
void loop() {  
  //Lendo o estado do pino 12, constante botao, e atribuindo 
  //o resultado a variável estadoBotao.
  estadoBotao = digitalRead(botao);          
   
  //Verificando o estado do botão para definir se acenderá ou
  //apagará o led.  
  if (estadoBotao == HIGH) {
    digitalWrite(led,HIGH); //Botão pressionado, acende o led.
  } else {
    digitalWrite(led,LOW);  //Botão não pressionado, apaga o led.    
  }       
}
```

# Referencias 

Livro Um Robo para todos 