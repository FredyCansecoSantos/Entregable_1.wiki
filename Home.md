## # ## Animación elaborada por: Fredy Yahir Canseco Santos

En la presente publicación se describe la funcionalidad de una simulación creada en el entorno de Processing, dicha animación consta de mover un objeto mediante el entorno de Processing 
utilizando las teclas "a" "s" "d" "w" de nuestro teclado, y posteriomente cada que se detecte
 el borde final de la pantalla el fondo de nuestra animación tiene que cambiar de 4 distintos
 colores. Primeramente se programó un objeto, en el cual se definieron las variables que permiten
 el movimiento en el eje x, en el eje y, el color del objeto y las variables que contendrá el 
color en código RGB. Posteriormente se definió cada una de las funciones que permiten el movimiento y la ilusión de aparición del objeto programado, además se programó las condiciones lógicas que permiten que el fondo cambie de color en cada choque con el borde. 
 continuación se muestra el código realizado para dicha simulación y en 
el final del reporte se encuentra una liga a un video demostrativo sobre cómo es que nuestra 
animación hace lo descrito.


```c 

//Primeramente se comenzó por definir al objeto en cuestión a construir llamado objeto 1.
objeto miobjeto1;

void setup() {
  size(680,680);
  // Se definen los parámetros de nuestro objeto respectivamente.
  miobjeto1 = new objeto(color(255,0,0),100,100,10,10,255,150,150); 
}


// Se crea la función de dibujo que permitirá generar nuestra animación al mandar a llamar dos funciones extras
//dichas funciones extras son mover() y mostrar().
void draw() {
  background(0);
  miobjeto1.mover();
  miobjeto1.mostrar();
}

// Se definen las variables dentro de nuestro constructor, lo cual nos sirve para definir el color de nuestra animación,
//la posición en x en el cual nuestra imágen se moverá, también la posición en y, nuestra velocidad en el eje x que permitirá 
//crear la ilusión de //velocidad, también las 3 variables que permitirán que nuestro fondo cambie de color al chocar con 
//alguno de los bordes de la pantalla, dichas variables guardarán un color del código RGB para generar el color de fondo correspondiente. 

class objeto { 
  color c;
  float xpos;
  float ypos;
  int xvelocidad;
  int yvelocidad;
  int Red;
  int Green;
  int Blue;
  

  // Se definen los parámetros de la función dentro del constructor, para que este pueda generar nuestra animación.
  objeto(color tempC, float tempxpos, float tempypos, int tempXvelocidad, int tempYvelocidad, int R, int G, int B) { 
    c = tempC;
    xpos = tempxpos;
    ypos = tempypos;
    xvelocidad = tempXvelocidad;
    yvelocidad = tempYvelocidad;
    Red = R;
    Green = G;
    Blue = B;
  }

//Comenzando con la función de mostrar, dicha función permite mostrar fotograma por fotograma a nuestro objeto, generando así
//la ilusión de movimiento, dentro de esta función se define que el fondo pueda ir siendo modificado con cada movimiento 
//creando así distintos desplazamientos. Luego se procede a declarar a cada una de las figuras geométricas que crean nuestra figura
//
  void mostrar() {
    stroke(0);
    fill(c);
    rectMode(CENTER);
    rect(xpos,ypos,100,100);
    fill(255, 255, 255);
    circle(xpos-15,ypos-10, 20);
    fill(255, 255, 255);
    circle(xpos+15,ypos-10, 20);
    fill(0, 0, 0);
    circle(xpos-15,ypos-10, 5);
    fill(0, 0, 0);
    circle(xpos+15,ypos-10, 5);
    fill (0);
    ellipse(xpos, ypos+30, 30, 30);
  }
//Si se llega a presionar una de las siguientes teclas nuestro objeto tiene que moverse
int cont = 0;
  void mover() {
   if ((keyPressed == true) && (key == 'd')){
     xpos = xpos + xvelocidad;
    if (xpos > width) {
    }
   }
 
   else if ((keyPressed == true) && (key == 's')){
     ypos = ypos + yvelocidad;
    if (ypos > height) {
    }
   }
   

    else if ((keyPressed == true) && (key == 'a')){
    xpos = xpos - xvelocidad;
    if (xpos < -width + width) {
      }
    }
    
    else if ((keyPressed == true) && (key == 'w')){
     ypos = ypos - yvelocidad;
    if (ypos < -height + height) {

      }
    }
    
//Estas condiciones detectarán el borde de la pantalla en el cual hubo la colisión, cambiando en el interior de la condicionla
//el color de fondo preestablecido.
      if (xpos > 647) { //Derecha Rosa
      xpos = 650;
      Red = 255;
      Green = 192;
      Blue = 203;
      background( Red, Green, Blue);      
    }
    
      if (ypos > 650) { // abajo cafe
     ypos = 645;
     Red = 141; 
     Green = 73;
     Blue = 37;
     background( Red, Green, Blue);
    }
    
    if (xpos < 30) { //Izquierda Morado 
      xpos = 26;
      Red = 126;
      Green = 0;
      Blue = 255;
     background( Red, Green, Blue);      
    }
    
    if (ypos < 30) { //Arriba amarillo
      ypos = 35;
      Red = 255; 
      Green = 255;
      Blue = 0;
     background( Red, Green, Blue);
    }

    background(Red, Green, Blue);
      
        }
      }
      ```
Liga a video demostrativo de la simulación:
https://youtu.be/AwKaPRaWqLk


