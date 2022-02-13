# Hola, aquí encontrarás la sustentación de la actividad evaluativa de la Unidad 1 - Sistemas Computacionales


***
	
	string KBD;
    int[,] Screen = new int[128,64]; //Creación de la pantalla de 8192 pixeles (Arreglo de 128x64 casillas)

    public static void FillArrayBlack(int[,] array) //Método para llenar los pixeles de la pantalla de negro (Asignar un -1 a todas la posiciones del arreglo)
    {    
        for (int i = 0; i < array.GetLength(0); i++)
            {
                for (int j = 0; j < array.GetLength(1); j++)
                {
                    array[i, j] = -1;
                }
            }
    }

    public static void FillArrayWhite(int[,] array)//Método para llenar los pixeles de la pantalla de blanco(Asignar un 0 a todas la posiciones del arreglo)
    {    
            for (int i = 0; i < array.GetLength(0); i++)
            {
                    for (int j = 0; j < array.GetLength(1); j++)
                    {
                        array[i, j] = 0;
                    }
            }
    }

    while(true){                         //Ciclo Infinito
        	KBD = (Console.ReadLine());  //Chequeo del teclado
        	if(KBD == "F"){              //Si se presiona la tecla F, se llama el metodo para pintar de negro
        		FillArrayBlack(Screen);
        		KBD = "";
        	}
        	if(KBD == "C"){               //Si se presiona la tecla C, se llama el metodo para pintar de blanco
        		FillArrayWhite(Screen);
        		KBD = "";
        	}
    }
