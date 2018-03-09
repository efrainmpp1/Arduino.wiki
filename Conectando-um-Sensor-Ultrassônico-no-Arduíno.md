# Introdução
   O sensor ultrassônico é um aparelho que emite ondas ultrassonoras e nos permite saber a distancia de um objeto 
qualquer até nosso sensor.É constantemente utilizado no cotidiano,como por exemplo em um sistema de segurança se utilizam alarmes que são disparados quando o sensor indica que algo não deveria estar influenciando no sensor então provavelmente tem um intruso.Alguns carros já apresentam a tecnologia usando-a para avisar se está perto de mais de um outro carro ou qualquer objeto,o que facilita muito na hora de estacionar de ré.   
![](https://www.filipeflop.com/wp-content/uploads/2017/07/58594_16826.jpg)![](http://img.olx.com.br/images/83/835821010859242.jpg)
![](http://images.tcdn.com.br/img/img_prod/450253/8_sensor_ultrassonico_parking_system_2_polegadas_de_lcd_alerta_de_audio_0_3_a_2_5m_deteccao_da_dista_268_2_20160310191958.jpg)

# Montagem
   Primeiramente se analisa que o sensor apresenta quatro pinos,sendo que dois deles (um de cada ponta) são de entrada e saída de energia,já os outros dois(os dois do meio) são o pino de echo que deve ser ligado ao pino 5 e o trig deve ser ligado ao pino 4(mas fica à sua escolha,mas no código utilizamos os pinos de numero 5 e 4 respectivamente).O trigger se responsabiliza por enviar as ondas e o echo no recebimento dessas ondas. 
![](https://www.filipeflop.com/wp-content/uploads/2011/07/Arduino_HC_SR04_bb.png)

# Código
   Vale lembrar que para utilizar esse sensor você precisa ter o pacote ultrassom em sua biblioteca Arduíno,caso não tenha você necessitará fazer o download clicando [aqui](https://github.com/filipeflop/Ultrasonic).Para instalar é simples,basta entrar em sua IDL do Arduino em Sketch e clicar em adicionar arquivo e selecionar sua pasta.Agora sim podemos já ir para o código.






