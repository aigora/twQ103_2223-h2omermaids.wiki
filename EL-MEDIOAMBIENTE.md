
**¡BIENVENIDO A LA WIKI DE H20 MERMAIDS!**    
     
![Note 8 May 2023 (2)](https://user-images.githubusercontent.com/130643686/236879614-e5113978-191f-4fbf-be13-4d5a87392c94.jpg)
     
Nuestro proyecto consiste en un programa que sirve para analizar, consultar y añadir fuentes de diferentes barrios de Madrid.   
En él, se pueden consultar propiedades importantes del agua, la cual es un elemento imprescindible para toda forma de vida y que en la actualidad está siendo contaminada. Estas propiedades, como el  pH, la conductividad o los coliformes, ayudan a saber si el agua que se bebe de las fuentes es o no potable.

# FUNCIONES DEL PROGRAMA   
Como usuario de este programa puede realizar diferentes acciones:
* Registrarse como usuario, creándose un fichero de registro y almacenando la información para posteriormente poder entrar al programa solo iniciando sesión con su DNI y contraseña.
  
* Iniciar sesión: si el DNI y contraseña coinciden con los introducidos en el registro el programa comenzará, sino ahí acabará este.
Tras iniciar la sesión, tiene diferentes opciones:  
         1. Añadir datos: los cuales pueden ser añadidos a un fichero ya existente o crear un nuevo fichero con otro barrio.   
         2. Consultar datos: puede consultar datos de un fichero entero o datos específicos (ej: solo el porcentaje en sal de un barrio).   
         3. Analizar datos: puede analizar la media, moda, mediana, varianza, máximo y mínimo de cada dato y de cada barrio.
    
* Salir del programa.

# DIAGRAMA DE FLUJO
        
![Note 3 May 2023](https://user-images.githubusercontent.com/130643686/236880031-f5961831-4305-44dc-9d12-cf76dddf3c07.jpg)
      
# MODO DE USO  
     
**1.** Al iniciar el programa le aparecerá una ventana con una gota de agua y los nombres de las integrantes del grupo. A continuación, se observa 3 opciones: Registrarse, Iniciar sesión o Salir.
      
![Captura de pantalla 2023-05-19 a las 18 22 03](https://github.com/aigora/twQ103_2223-h2omermaids/assets/130643294/0e982c87-dc5a-40fe-8f59-a699b07cc9b6)
      
**2.** Tras registrarse, el programa le pide iniciar la sesión e introducir bien sus datos de inicio. Después de esto, se imprime un panel con las diferentes opciones que puede hacer el programa. En este caso son: Agregar datos, Consultar datos, Analizar datos o Salir del programa.      
![WhatsApp Image 2023-05-19 at 18 13 03](https://github.com/aigora/twQ103_2223-h2omermaids/assets/130643294/a5ecb9db-4df1-42f0-97ad-b869429806ab)
        
![menu1](https://user-images.githubusercontent.com/130643668/236881699-dad74ae4-17d6-4365-a708-5bdc773307ea.png)
    
**3.** Al elegir "Agregar datos" puede añadir estos a un fichero nuevo que se creará automáticamente al elegir esta opción y así podrá crear el barrio que desees, o puede añadir estos a un fichero ya existente como el de   Lavapiés.Además, hemos creado otros 4 ficheros con los barrios de: Getafe, Alcalá, Boadilla y Mirasierra. 
Estos ficheros ha sido creados en .txt el cual es un archivo de texto sin formato que no requiere de ningún programa especial para su creación y apertura. 
      
![WhatsApp Image 2023-05-19 at 18 12 03](https://github.com/aigora/twQ103_2223-h2omermaids/assets/130643294/f1b22155-71f2-478e-ad49-59de026cf76a)
        
De los ficheros ya creados, se han añadido los parámetros de temperatura, porcentaje de sal en masa y precipitaciones.    
      
**4.** Al elegir "Consultar datos" al usuario se le pregunta sobre que barrio quiere información. En el caso de no estar registrado el barrio recibe un mensaje "Este barrio no esta registrado", y te vuelve a pedir un barrio. Una vez elegido el barrio tienes un menú de opciones para saber que quieres consultar:         
       
![image (1)](https://user-images.githubusercontent.com/130643668/236882246-dcc4493b-d536-4d2f-beef-6a34e7d3226d.png) 
   
   
//do{
    			printf("Introduzca el barrio a consultar (acabado en .txt). \n");
    			scanf("%s", nombre_fichero);
				fentrada = fopen(nombre_fichero, "r");
				if(fentrada==NULL){
					printf("Este barrio no esta registrado.\n");
				}
			}while(fentrada==NULL);
     	
     		datos x[25]; 
     		char na[100];
    		int r;
    		int dimen=0;
			i=0;
		
     		for(r=0; r<8; r++){
		    fscanf(fentrada, "%s, \t", na);	
		}
		while(fscanf(fentrada, " %s %f %f %f %f %f %f %f", x[i].fuentes, &x[i].pH, &x[i].conductividad, &x[i].turbidez, 
		&x[i].coliformes, &x[i].temperatura, &x[i].precipitaciones, &x[i].tanto_en_sal) != EOF ) {
		     i++;
		}
		dimen = i;
    	fclose(fentrada);
       	(fsalida);
       	int i; //
 Y por ejemplo, para imprimir solo la potabilidad:      
      
    		    	
    		    printf("Fuentes\t\t pH\n");
    		   for(i=0;i<dimen;i++){
    		   	printf(" %s\t %.2f\n",x[i].fuentes,x[i].pH);
			   }     

Además, puede consultarse la potabilidad de estas fuentes haciendo la media del pH, y si este no esta entre 6.5 y 9.5, esa fuente sería no potable.     
     
	
			    printf("Para que el agua sea potable, debemos analizar la media del pH y que este se encuentre entre el 6,5 y 9,5\n");
			   if(media(x,dimen,1)<6.5|| media(x,dimen, 1)>9.5){
			    printf("Tras analizar este barrio podemos observar que el agua de este barrio no es potable, ya que la media es %f", media(x, dimen, 1));
				}
				else{
				 printf("Tras analizar este barrio podemos observar que el agua de este barrio es potable, ya que la media es %f", media(x,dimen, 1));
				}
			    break;
      
    
**5.** Al elegir "Analizar datos" al usuario se le pregunta sobre que barrio quiere información. En el caso de no estar registrado el barrio recibe un mensaje "Este barrio no esta registrado", y te vuelve a pedir un barrio. Una vez elegido el barrio tienes un menú de opciones estadísticas:       
   
La media: La suma de todos los valores dividida entre el número de de valores.    
La moda: El valor que más se repite.  
La mediana: El valor que se encuentra en el medio exacto de los valores.  
La varianza: La dispersión de los valores.   
Valor máximo: El valor más alto entre todos los valores.  
Valor mínimo: El valor más bajo entre todos los valores.    
        
![image (2)](https://user-images.githubusercontent.com/130643668/236883001-5e079742-d023-4ebe-ab62-10124498f0cf.png)

 Para analizar los datos el programa debe convertir el fichero en un vector de estructura, para ello se ha usado el siguiente código, el cual es el mismo que se utiliza para imprimir únicamente un parámetro anteriormente:     
   
         //datos d[25]; 
     	char nada[100];
    	int z;
    	int dim=0;
		i=0;
		
     	//Quitar los titulos del fichero
     	for(z=0; z<8; z++){
		    fscanf(fentrada, "%s, ", nada);	
		}
		
        //Convertir datos a struct
		while(fscanf(fentrada, "%s %f %f %f %f %f %f %f", d[i].fuentes, &d[i].pH, &d[i].conductividad, &d[i].turbidez, 
		&d[i].coliformes, &d[i].temperatura, &d[i].precipitaciones, &d[i].tanto_en_sal) != EOF ) {
		    
		     i++;
		     dim ++;
		}    //

Esto lo que hace es ignorar la primera linea, en la cual solo hay sentencias de caracteres de los nombres de los parámetros, para que al analizar los datos empiece directamente desde la primera fuente, y así ir analizando cada columna.   

Y aquí acaba el programa, después de haber consultado las opciones del menú. Esperamos que después de ello haya podido aprender sobre las propiedades del agua y cómo afectan a cada fuente de Madrid. Además, se ha podido comprobar las diferencias de estas propiedades según la zona de Madrid:   
-Norte: Mirasierra.   
-Oeste: Boadilla.  
-Sur: Getafe.   
-Este: Alcala.   
-Centro: Lavapies.   




