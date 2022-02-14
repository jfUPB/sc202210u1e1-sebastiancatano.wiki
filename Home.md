# Hola, aquí encontrarás la sustentación de la actividad evaluativa de la Unidad 1 - Sistemas Computacionales


***
	
	string KBD;
    int[,] Screen = new int[128,64]; //Creación de la pantalla de 8192 pixeles (Arreglo de 128x64 casillas)

    public static void FillArrayBlack(int[,] array) //Método para llenar los pixeles de la pantalla de negro (Asignar un -1 a todas la posiciones del arreglo)
    
    {    
        for (int i = 0; i < array.GetLength(0); i++)
            {
                for (int j = 0; j < array.GetLength(1); j++) //@16384
                                                               D=A
                                                               @0
                                                               M=D
                                                               (SALTO)
                                                               @1     (En las instrucciones de bajo nivel, se hace una cuenta en un "arreglo de 1 dimension", pero 
                                                               D=M     en mi implementación de alto nivel, decidí crear un arreglo de 2 dimensiones para emular la 
                                                               @0      pantalla)
                                                               A=M
                                                               M=D
                                                               @0
                                                               D=M+1
                                                               @24576
                                                               D=A-D
                                                               @0
                                                               M=M+1
                                                               A=M
                {
                    array[i, j] = -1; //                       @1
                                                               M=-1
                }
            }
    }

    public static void FillArrayWhite(int[,] array)//Método para llenar los pixeles de la pantalla de blanco(Asignar un 0 a todas la posiciones del arreglo)
    {    
            for (int i = 0; i < array.GetLength(0); i++)
            {
                    for (int j = 0; j < array.GetLength(1); j++) //Es la misma instrucción de bajo nivel del método anterior
                    {
                        array[i, j] = 0; //                    @1
                                                               M=0
                    }
            }
    }

    while(true){                         //Ciclo Infinito      @0
                                                               0;JMP
        	KBD = (Console.ReadLine());  //Chequeo del teclado
                                                               @24576
                                                               D=M
        	if(KBD == "F"){              //Si se presiona la tecla F, se llama el metodo para pintar de negro
                                                               @70
                                                               D=A-D
                                                               @18(FILL BLACK)
                                                               D;JEQ

        		FillArrayBlack(Screen); //             @26(FILLSCREEN)
                                                               0;JMP
        		KBD = "";
        	}
        	if(KBD == "C"){               //Si se presiona la tecla C, se llama el metodo para pintar de blanco
                                                               @67
                                                               D=A-D
                                                               @22(FILL WHITE)
                                                               D;JEQ

        		FillArrayWhite(Screen); //             @26 (FILLSCREEN)
                                                               0;JMP
        		KBD = "";
        	}
    }
