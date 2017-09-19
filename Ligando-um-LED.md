# Introdução 

# Montagem 


![Montagem led Arduíno](https://sites.google.com/site/myscratchbooks/_/rsrc/1388867409104/home/projects/p00/p00-2.jpg)


# Código 

```arduino c++ 
void setup () {
// Inicializa o pino digital como uma saída.
// Pin 13 tem um LED conectado na maioria das placas Arduino:
   pinMode (13, OUTPUT);
}
void loop () {
   digitalWrite (13, HIGH); // set o LED
   delay (1000); // esperar  por um segundo
   digitalWrite (13, LOW); // definir o off LED
   delay (1000); // esperar por um segundo
}
```
# Referências 

* Apostila de Arduíno, 