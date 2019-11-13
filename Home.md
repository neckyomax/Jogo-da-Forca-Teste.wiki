
# include <stdio.h>
# include <stdlib.h>
# include <string.h>
# include <ctype.h>
# include <time.h>
# include <windows.h>

//EXTRUTURA PARA ARMAZENAR AS PALAVRAS
typedef struct FORCA
{
   char PALAVRA[36]; // PALAVRAS DO JOGO
	char TRACO[36];   // VETOR DE "#" PARA A FORCA
   char DICA[56];    // DICAS DAS PALAVRAS
   int  QTD_LETRAS;  // QUANTIDADE DE LETRAS DA PALAVRA
	int  NUMERO;      // NUMERO DA PALAVRA
};

const int MAX = 10000;
int ORDENADO = 0;
FORCA PALAVRA[MAX];

//EXTRUTURA PARA ARMAZENAR O RECORDE DE PONTUAÇÃO
typedef struct RECORD
{
	int  PONTOS;      // RECORDE DE PONTOS DO JOGADOR
	char NOME[30];    // NOME DO RECORDISTA
	int  N_EXECUCOES; // NUMERO DE EXECUÇÕES DO JOGO
};

RECORD T[1];

//*=============================================================================
//| PROTOTIPOS DAS FUNÇÕES UTILIZADAS NO PROGRAMA
//*=============================================================================
void PALAVRAS_CADASTRO (FORCA JOGO[], RECORD T[], int *TAMANHO);
void PALAVRAS_RELATORIO(FORCA JOGO[], int TAMANHO);
void PALAVRAS_MOSTRA   (FORCA JOGO[], int TAMANHO, int OPCAO);
int  PALAVRAS_PESQUISA (FORCA JOGO[], int CHAVE, int TAMANHO);
void PALAVRAS_LEITURA  (FORCA JOGO[], int *TAMANHO);
void PALAVRAS_GRAVACAO (FORCA JOGO[], int TAMANHO);
void PALAVRAS_ORGANIZA (FORCA JOGO[], int TAMANHO);
void PALAVRAS_RELATORIO(FORCA JOGO[], int TAMANHO);
int  PALAVRAS_VERIFICA (FORCA JOGO[], int CHAVE, int TAMANHO);
void PALAVRAS_ALTERA   (FORCA JOGO[], int CHAVE, int *TAMANHO);
void PALAVRAS_EXCLUI   (FORCA JOGO[], int *TAMANHO);
int  PALAVRAS_BUSCA    (FORCA JOGO[], int TAMANHO);
void PALAVRAS_TRACOS   (FORCA JOGO[], int POSICAO);
void SOBRE();
void BD_VAZIO();

void JOGA(FORCA JOGO[], RECORD T[], int TAMANHO);

void PONTOS_LEITURA     (RECORD T[]);
void PONTOS_GRAVA       (RECORD T[]);
void PONTOS_RECORD      (RECORD T[]);
void N_EXECUCOES_DO_JOGO(RECORD T[]);

void TELA_DE_TITULO();

void DESENNHA_FORCA(FORCA JOGO[], int POSICAO, int QTD_LETRAS_MARCADAS, int TENTATIVAS,char LETRAS_MARCADAS[],char BONECO[]);


//*=============================================================================
//| FUNÇÃO PRINCIPAL DO PROGRAMA
//*=============================================================================
main()
{
   //COMANDOS PARA EXECUTAR O PROGRAMA EM TELA CHEIA
   keybd_event(VK_MENU  , 0x36, 0, 0);
   keybd_event(VK_RETURN, 0x1C, 0, 0);
   keybd_event(VK_RETURN, 0x1C, KEYEVENTF_KEYUP, 0);
   keybd_event(VK_MENU  , 0x38, KEYEVENTF_KEYUP, 0);
   
	system("Title JOGO DA FORCA 2.0 - DESENVOLVIDO POR THIAGO SERRILHO");
	system("Color 0A");
   srand(time(NULL));
   TELA_DE_TITULO();
	int OPC, TAMANHO = 1, CHAVE;
	char RESP[1], MENU_OPC[2];

	//FAZ A LEITURA DO BANCO DE DADOS DE PALAVRAS
	PALAVRAS_LEITURA(PALAVRA, &TAMANHO);

	//ORTANIZA O BANCO DE DADOS DE ACORDO COM O NUMERO DAS PALAVRAS
	PALAVRAS_ORGANIZA(PALAVRA, TAMANHO);
	
	//LEITURA DO BANCO DE DADOS PONTOS
	PONTOS_LEITURA(T);

	//ARMAZENA O NUMERO DE VEZES QUE O JOGO FOI EXECUTADO
	N_EXECUCOES_DO_JOGO(T);

	for(;;)// MENU PRINCIPAL
	{
		fflush(stdin);
		//MOSTRA A TELA DE TÍTULO DO JOGO
		TELA_DE_TITULO();
		printf(" *---------------------------------------*\n");
		printf(" |             MENU PRINCIPAL            |\n");
		printf(" *---------------------------------------*\n");
		printf(" | 1 - JOGAR O JOGO DA FORCA             |\n");
		printf(" | 2 - RECORD DE PONTUACAO               |\n");
		printf(" | 3 - OPCOES DO JOGO                    |\n");
		printf(" | 4 - SOBRE O JOGO                      |\n");
		printf(" | 5 - FECHAR                            |\n");
		printf(" *---------------------------------------*\n");
		printf(" INFORME A SUA OPCAO: ");
		fflush(stdin);
		MENU_OPC[0] = getchar();
		
		if(MENU_OPC[0] == '1') // JOGAR O JOGO DA FORCA
		{ fflush(stdin); JOGA(PALAVRA, T, TAMANHO); }
		if(MENU_OPC[0] == '2') // RECORD DE PONTUACAO
		{ fflush(stdin); PONTOS_RECORD(T); }
		if(MENU_OPC[0] == '3') // OPÇÕES DO JOGO
		{
			do
			{
            //MOSTRA A TELA DE TÍTULO DO JOGO
            TELA_DE_TITULO();
				printf(" *---------------------------------------*\n");
				printf(" |        MENU DE OPCOES DO JOGO         |\n");
				printf(" *---------------------------------------*\n");
				printf(" | 1 - CADASTRAR NOVAS PALAVRAS          |\n");
				printf(" | 2 - ALTERAR PALAVRAS CADASTRADAS      |\n");
				printf(" | 3 - EXCLUIR PALAVRAS CADASTRADAS      |\n");
				printf(" | 4 - BUSCAR POR PALAVRAS CADASTRADAS   |\n");
				printf(" | 5 - RELATORIO DE PALAVRAS CADASTRADAS |\n");
				printf(" | 6 - VOLTAR AO MENU PRINCIPAL          |\n");
				printf(" *---------------------------------------*\n");
				printf(" INFORME O NUMERO DE SUA OPCAO: ");
				fflush(stdin);
				MENU_OPC[1] = getchar();

				if(MENU_OPC[1] == '1') // CADASTRO DE NOVAS PALAVRAS E DICAS
				{ fflush(stdin); PALAVRAS_CADASTRO(PALAVRA, T, &TAMANHO); }
				if(MENU_OPC[1] == '2') // ALTERAÇÕES NO BANCO DE DADOS
				{ fflush(stdin); PALAVRAS_ALTERA(PALAVRA, CHAVE, &TAMANHO); }
				if(MENU_OPC[1] == '3') // EXCLUSÃO DE REGISTROS DO BANCO DE DADOS
				{ fflush(stdin); PALAVRAS_EXCLUI(PALAVRA, &TAMANHO); }
				if(MENU_OPC[1] == '4') // BUSCA POR PALAVRAS CADASTRADAS
				{ fflush(stdin); PALAVRAS_BUSCA(PALAVRA, TAMANHO); }
				if(MENU_OPC[1] == '5') // RELATÓRIO DAS PALAVRAS CADASTRADAS
				{ fflush(stdin); PALAVRAS_RELATORIO(PALAVRA, TAMANHO); }
				if(MENU_OPC[1] == '6') // VOLTAR AO MENU PRINCIPAL
				{ fflush(stdin); }
				//EXECUTADO QUANDO O JOGADOR DIGITA UMA OPÇÃO INVÁLIDA
				if(MENU_OPC[1] < '1' || MENU_OPC[1] > '6')
				{
               fflush(stdin);
               printf("\n");
               printf(" *----------------------*\n");
               printf(" | ERRO: OPCAO INVALIDA |\n");
               printf(" *----------------------*\n");
               printf("\n");
					printf(" PRESSIONE ENTER PARA CONTINUAR...");getchar();
				}
			}while(MENU_OPC[1] != '6');
		}
		if(MENU_OPC[0] == '4') // SOBRE O JOGO
		{ fflush(stdin); SOBRE(); }
		if(MENU_OPC[0] == '5') // FECHAR O JOGO
		{
         fflush(stdin);
			printf(" DESEJA REALMENTE FECHAR O PROGRAMA (S/N): ");
			RESP[0] = getchar();
			if(RESP[0] == 's' || RESP[0] == 'S')
			{
            //GRAVA AS INFORMAÇÕES NO BANCO DE DADOS DE PALAVRAS
            PALAVRAS_GRAVACAO(PALAVRA, TAMANHO);

				//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS DE PONTOS
            PONTOS_GRAVA (T);

				//ENCERRA O PROGRAMA
            exit(0);
			}
		}

		//EXECUTADO QUANDO O JOGADOR DIGITA UMA OPÇÃO INVÁLIDA
		if(MENU_OPC[0] < '1' || MENU_OPC[0] > '5')
		{
         fflush(stdin);
			printf("\n");
         printf(" *----------------------*\n");
         printf(" | ERRO: OPCAO INVALIDA |\n");
         printf(" *----------------------*\n");
         printf("\n");
			printf(" PRESSIONE ENTER PARA CONTINUAR...");getchar();
		}

		//ORGANIZA O BANCO DE DADOS DE ACORDO COM O NÚMERO DAS PALAVRAS
		PALAVRAS_ORGANIZA(PALAVRA, TAMANHO);
		
		//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS PALAVRAS
		PALAVRAS_GRAVACAO(PALAVRA, TAMANHO);
		
		//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS PONTOS
		PONTOS_GRAVA (T);
	}
}

//*=============================================================================
//| FUNCÃO UTILIZADA PARA DACASTRO DE NOVAS PALAVRAS NO BANCO DE DADOS
//*=============================================================================
void PALAVRAS_CADASTRO(FORCA JOGO[], RECORD T[], int *TAMANHO)
{
	FORCA AUX;
	long int NUMERO;
	char RESP, RESPP;
	int i;

	do
	{
		AUX.NUMERO = *TAMANHO;
		
		//SE EXISTIR SOMENTE UMA PALAVRA E ELA FOR EXLUIDA O TAMANHO PASSA A FICAR
		//IGUAL A ZERO, PORTANTO SE OCORRER DE FICAR IGUAL A ZERO ELE PASSARÁ
		//NOVAMENTE A TER O VALOR 1
		if(AUX.NUMERO == 0) AUX.NUMERO = 1;

		system("CLS");
      printf(" *-----------------------------------------------------------------------*\n");
      printf(" |                 CADASTRO DE PALAVRAS NO BANCO DE DADOS                |\n");
      printf(" *-----------------------------------------------------------------------*\n\n");
		printf(" PALAVRA NUMERO..........: %.3d\n", AUX.NUMERO);
		if(PALAVRAS_VERIFICA(JOGO, AUX.NUMERO, *TAMANHO) < 1)
		{
			printf(" DIGITE A PALAVRA........: ");fflush(stdin);gets(AUX.PALAVRA);fflush(stdin);
			printf(" DIGITE A DICA DA PALAVRA: ");fflush(stdin);gets(AUX.DICA);fflush(stdin);
			AUX.QTD_LETRAS = strlen(AUX.PALAVRA); //QTDADE DE LETRAS DA PALAVRA

			//DEIXA TODA A PALAVRA COM LETRAS MAIÚSCULAS
			for(i = 0; i <= AUX.QTD_LETRAS; i++)
			{
				AUX.PALAVRA[i] = toupper(AUX.PALAVRA[i]);
				//SE A PALAVRA POSSUIR UM ESPAÇO ENTÃO PREENCHE O ESPAÇO COM UM "-"
				if(AUX.PALAVRA[i] == ' ') AUX.PALAVRA[i] = '-';
			}

			//DEIXA TODA A DICA DA PALAVRA COM LETRAS MAIÚSCULAS
			for(i = 0; i <= strlen(AUX.DICA); i++) AUX.DICA[i] = toupper(AUX.DICA[i]);

			printf("----------------------------------------------------\n");
			printf(" CONFIRMA OS DADOS DO CADASTRO (S/N)? "); scanf("%s",&RESP);
			if(RESP == 's' || RESP == 'S')
			{
				PALAVRA[*TAMANHO] = AUX; //INSERE AS INFORMAÇÕES DO CADASTRO
				
				//PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
				//SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
    			PALAVRAS_TRACOS(PALAVRA, *TAMANHO);

				(*TAMANHO)++; //INCREMENTA O CONTADOR DE REGISTROS
				ORDENADO = 0;
				
				//ORGANIZA O BANCO DE DADOS DE ACORDO COM O NÚMERO DAS PALAVRAS
				PALAVRAS_ORGANIZA(PALAVRA, *TAMANHO);

				//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS PALAVRAS
				PALAVRAS_GRAVACAO(PALAVRA, *TAMANHO);
				
				printf("\n");
				printf(" *---------------------*\n");
            printf(" | CADASTRO CONFIRMADO |\n");
            printf(" *---------------------*\n");
            printf("\n");
				printf(" DESEJA FAZER OUTRO CADASTRO (S/N)? ");
				scanf("%s",&RESPP);
			}
			else
			{
            printf("\n");
            printf(" *-------------------------*\n");
            printf(" | CADASTRO NAO CONFIRMADO |\n");
            printf(" *-------------------------*\n");
            printf("\n");
				printf(" PRESSIONE ENTER CONTINUAR..."); getchar(); getchar();
			}
			fflush(stdin);
		}
		else
		{
         printf(" *-----------------------------------------------------*\n");
         printf(" | JA EXISTE OUTRA PALAVRA CADASTRADA COM ESSE NUMERO |\n");
         printf(" *-----------------------------------------------------*\n");
			printf(" DESEJA TENTAR NOVAMENTE (S/N)? ");
			scanf("%s",&RESPP);
		}
	}while(RESPP == 's' || RESPP == 'S');

	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA MOSTRAR INFORMAÇÕES GRAVADAS NO BANCO DE DADOS
//*=============================================================================
void PALAVRAS_MOSTRA(FORCA JOGO[], int CHAVE, int OPCAO)
{
	int i;

	if(OPCAO == 1) //OPÇÃO PARA EXIBIR UMA ÚNICA PALAVRA
	{
      printf(" *-----------------------------------------------------------------------*\n");
      printf(" | PALAVRA %0.3d..: %-35s                    |\n", JOGO[CHAVE].NUMERO, JOGO[CHAVE].PALAVRA);
      printf(" | DICA.........: %-55s|\n", JOGO[CHAVE].DICA);
      printf(" | QTD DE LETRAS: %-0.2d                                                     |\n",JOGO[CHAVE].QTD_LETRAS);
      printf(" *-----------------------------------------------------------------------*\n");
      printf("\n");
   }

	if(OPCAO == 2) //OPÇÃO PARA LELATÓRIOS DE VÁRIAS PALAVRAS
	{
      printf(" *-----------------------------------------------------------------------*\n");
      printf(" | PALAVRA %.3d..: %s\n",   JOGO[CHAVE].NUMERO, JOGO[CHAVE].PALAVRA);
      printf(" | DICA.........: %s\n",    JOGO[CHAVE].DICA);
      printf(" | QTD DE LETRAS: %0.2d\n", JOGO[CHAVE].QTD_LETRAS);
      printf(" *-----------------------------------------------------------------------*\n");
      //printf("\n");
   }

	if(OPCAO == 3) // MOSTRA A FORCA
	{
      printf(" *------------------------------------------------------------------------\n");
      printf(" | DICA: %-35s\n", JOGO[CHAVE].DICA);
      printf(" *------------------------------------------------------------------------\n");
      printf(" | COM %-0.2d LETRA(S).\n", JOGO[CHAVE].QTD_LETRAS);
      printf(" *------------------------------------------------------------------------\n");
      printf(" | PALAVRA:");
      for(i = 0; i <= JOGO[CHAVE].QTD_LETRAS - 1; i++)
      {
			  printf(" %c", JOGO[CHAVE].TRACO[i]);
      }
      printf(" \n");
      printf(" *------------------------------------------------------------------------\n");
	}
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA LER AS INFORMAÇÕES CONTIDAS NO BANCO DE DADOS PALAVRAS
//*=============================================================================
void PALAVRAS_LEITURA(FORCA JOGO[], int *TAMANHO)
{
	FILE *BD_PALAVRAS;
  	BD_PALAVRAS = fopen("BD_PALAVRAS.DAT", "a+b");
  	if (!BD_PALAVRAS)
  	{
      printf(" *-----------------------------------------*\n");
      printf(" | ERRO AO ABRIR O BANCO DE DADOS PALAVRAS |\n");
      printf(" *-----------------------------------------*\n");
  		return;
  	}

   while(!feof(BD_PALAVRAS))
   {
		fread(&JOGO[*TAMANHO], sizeof(FORCA), 1, BD_PALAVRAS);
		(*TAMANHO)++;
	}
	(*TAMANHO)--;
	fclose(BD_PALAVRAS);
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA GRAVAR AS INFORMAÇÕES NO BANCO DE DADOS PALAVRAS
//*=============================================================================
void PALAVRAS_GRAVACAO(FORCA JOGO[], int TAMANHO)
{
   FILE *BD_PALAVRAS;
   int i;
   BD_PALAVRAS = fopen("BD_PALAVRAS.DAT", "w+b");
   
  	if (!BD_PALAVRAS)
  	{
      printf(" *-------------------------------------------*\n");
      printf(" | ERRO AO GRAVAR NO BANCO DE DADOS PALAVRAS |\n");
      printf(" *-------------------------------------------*\n");
  		return;
  	}
  	for(i = 1; i < TAMANHO; i++)
  	{
      fwrite(&JOGO[i], sizeof(FORCA), 1, BD_PALAVRAS);
	}
	fclose(BD_PALAVRAS);
	return;
}

//*=============================================================================
//| FUNÇAO UTILIZADA PARA ORGANIZAR O BANCO DE DADOS DE ACORDO COM O NUMERO DAS
//| PALAVRAS, DEIXANDO AS PALAVRAS EM ORDEM CRESCENTE
//*=============================================================================
void PALAVRAS_ORGANIZA(FORCA JOGO[], int TAMANHO)
{
	int i, j;
	FORCA AUX;
	for(i = 1; i < TAMANHO - 1; i++)
	{
      for(j = i + 1; j < TAMANHO; j++)
      {
         if(PALAVRA[i].NUMERO > PALAVRA[j].NUMERO)
         {
            AUX        = PALAVRA[i];
            PALAVRA[i] = PALAVRA[j];
            PALAVRA[j] = AUX;
         }
		}
	}
}

//*=============================================================================
//| FUNÇÃO QUE DISPONIBILIZA OPÇÕES DE BUSCAS NO BANCO DE DADOS
//*=============================================================================
int PALAVRAS_BUSCA(FORCA JOGO[], int TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(TAMANHO - 1 == 0) { BD_VAZIO(); return 0; }

	int i, j = 0, TAM, OPC, LISTA = 0;
	char PESQUISA[100];

	int NUMERO, POSICAO, RESULTADOS = 0, ULTIMO;
	char RESP = 'n';

	do
	{
      RESULTADOS = 0;
		LISTA      = 0;
		ULTIMO     = 0;
		
		system("CLS");
		printf(" *-----------------------------------------*\n");
		printf(" |            OPCOES PARA PESQUISA         |\n");
		printf(" *-----------------------------------------*\n");
		printf(" | 1 - BUSCA POR PALAVRAS                  |\n");
		printf(" | 2 - BUSCA POR DICAS                     |\n");
		printf(" | 3 - VOLTAR                              |\n");
		printf(" *-----------------------------------------*\n");
		printf(" INFORME O TIPO DE PESQUISA: ");
		scanf("%d",&OPC);

		if(OPC == 1) //BUSCA POR PALAVRAS
		{
         system("CLS");
			printf(" *-----------------------------------------------------------------------*\n");
         printf(" |                          PESQUISA POR PALAVRAS                        |\n");
         printf(" *-----------------------------------------------------------------------*\n");
         printf("\n");
			printf(" DIGITE AS PRIMEIRAS LETRAS DA PALAVRA: ");fflush(stdin); gets(PESQUISA);
			printf("\n");
			TAM = strlen(PESQUISA); //ARMAZENA A QUANTIDADE DE LETRAS INFORMADAS

			//DEIXA TODAS AS LETRAS DA PESQUISA MAIÚSCULAS
			for(i = 0; i <= TAM; i++) PESQUISA[i] = toupper(PESQUISA[i]);

			system("CLS");
			if(TAM)//SE FOR DIGITADA ALGUMA LETRA
			{
			   for (i = 1; i < TAMANHO; i++)
			   {
					//COMPARA AS LETRAS PESQUISADAS COM AS PALAVRAS DO BANCO DE DADOS
					if (strncmp(PESQUISA, PALAVRA[i].PALAVRA, TAM) == 0)
					{
						RESULTADOS++;
						ULTIMO = i;
					}
				}
			}

			if(RESULTADOS >= 1)
			{
            printf(" *-----------------------------------------------------------------------*\n");
            printf(" |                          PESQUISA POR PALAVRAS                        |\n");;
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" |       A BUSCA PELA(S) LETRA(S) \"%-0.5s\" RESULTOU EM %-0.3d RESULTADO(S).  \n",PESQUISA,RESULTADOS);
				printf(" *-----------------------------------------------------------------------*\n");
				printf("\n");
				if(TAM)//SE FOR DIGITADA ALGUMA LETRA
				{
				   for (i = 1; i < TAMANHO; i++)
				   {
						//COMPARA AS LETRAS PESQUISADAS COM AS PALAVRAS DO BANCO DE DADOS
						if (strncmp(PESQUISA, PALAVRA[i].PALAVRA, TAM) == 0)
						{
							//EXIBE OS RESULTADOS ENCONTRADOS
							PALAVRAS_MOSTRA(PALAVRA, i, 1);

							LISTA++;

							j++; //INCREMENTA O CONTADOR DE RESULTADOS
							if(LISTA == 6)
							{
	                     if(i == ULTIMO)
	                     {
	                        //printf(" FIM DOS RESULTADOS.\n");// PRESSIONE \"ENTER\" PARA VOLTAR...");
	                        printf(" FIM DOS RESULTADOS.\n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
	                        scanf("%s",&RESP);
									RESULTADOS = 6;
	                        system("CLS");
	                     }
								else
								{
									printf("\n");
									printf(" PRESSIONE ENTER PARA EXIBIR MAIS RESULTADOS...");
									getchar();
									system("CLS");
									printf(" *-----------------------------------------------------------------------*\n");
									printf(" |                          PESQUISA POR PALAVRAS                        |\n");;
									printf(" *-----------------------------------------------------------------------*\n");
									printf(" |       A BUSCA PELA(S) LETRA(S) \"%-0.5s\" RESULTOU EM %-0.3d RESULTADO(S).  \n",PESQUISA,RESULTADOS);
									printf(" *-----------------------------------------------------------------------*\n");
									printf("\n");
									LISTA = 0;
								}
							}
						}
					}
				}
			}
			else
			{
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" |    A BUSCA PELA(S) LETRA(S) \"%-0.5s\" NAO OBTEVE NENHUM RESULTADO.  \n",PESQUISA);
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" \n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
	         scanf("%s",&RESP);
	         system("CLS");
			}

			if(LISTA < 6)
			{
            printf(" FIM DOS RESULTADOS.\n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
            scanf("%s",&RESP);
            system("CLS");
			}
		}
		if(OPC == 2) //BUSCA POR DESCRIÇÃO
		{
			RESULTADOS = 0;
			system("CLS");
			printf(" *-----------------------------------------------------------------------*\n");
         printf(" |                        PESQUISA POR DICAS                             |\n");
         printf(" *-----------------------------------------------------------------------*\n");
         printf("\n");
			printf(" DIGITE UMA LETRA OU TODA A DICA: ");fflush(stdin); gets(PESQUISA);
			printf("\n");
			system("CLS");
			TAM = strlen(PESQUISA);//ARMAZENA A QTD DE LETRAS INFORMADAS DA DICA

			//DEIXA TODAS AS LETRAS DA PESQUISA MAIÚSCULAS
			for(i = 0; i <= TAM; i++) PESQUISA[i] = toupper(PESQUISA[i]);

			if(TAM)//SE FOR DIGITADA ALGUMA LETRA
			{
			   for (i = 1; i < TAMANHO; i++)
			   {
					//COMPARA AS LETRAS PESQUISADAS COM AS PALAVRAS DO BANCO DE DADOS
					if (strncmp(PESQUISA, PALAVRA[i].DICA, TAM) == 0)
					{
						RESULTADOS++;
						ULTIMO = i;
					}
				}
			}
			
			if(RESULTADOS >= 1)
			{
            printf(" *-----------------------------------------------------------------------*\n");
				printf(" |                        PESQUISA POR DICAS                             |\n");
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" |       A BUSCA PELA(S) LETRA(S) \"%-0.5s\" RESULTOU EM %-0.3d RESULTADO(S).  \n",PESQUISA,RESULTADOS);
				printf(" *-----------------------------------------------------------------------*\n");
				printf("\n");
				if(TAM)//SE FOR DIGITADA ALGUMA LETRA
				{
				   for (i = 1; i < TAMANHO; i++)
				   {
						//COMPARA AS LETRAS PESQUISADAS COM AS PALAVRAS DO BANCO DE DADOS
						if (strncmp(PESQUISA, PALAVRA[i].DICA, TAM) == 0)
						{
							//EXIBE OS RESULTADOS ENCONTRADOS
							PALAVRAS_MOSTRA(PALAVRA, i, 1);

							LISTA++;

							if(LISTA == 6)
							{
	                     if(i == ULTIMO)
	                     {
									getchar();
	                        printf(" FIM DOS RESULTADOS.\n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
	                        scanf("%s",&RESP);
	                        system("CLS");
	                        RESULTADOS = 6;
	                     }
								else
								{
									printf("\n");
									printf(" PRESSIONE ENTER PARA EXIBIR MAIS RESULTADOS...");
									getchar();
									system("CLS");
									printf(" *-----------------------------------------------------------------------*\n");
									printf(" |                        PESQUISA POR DICAS                             |\n");
									printf(" *-----------------------------------------------------------------------*\n");
									printf(" |       A BUSCA PELA(S) LETRA(S) \"%-0.5s\" RESULTOU EM %-0.3d RESULTADO(S).  \n",PESQUISA,RESULTADOS);
									printf(" *-----------------------------------------------------------------------*\n");
									printf("\n");
									LISTA = 0;
								}
							}
						}
					}
				}
			}
			else
			{
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" |    A BUSCA PELA(S) LETRA(S) \"%-0.5s\" NAO OBTEVE NENHUM RESULTADO.  \n",PESQUISA);
				printf(" *-----------------------------------------------------------------------*\n");
				printf(" \n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
	         scanf("%s",&RESP);
	         system("CLS");
			}

			if(LISTA < 6)
			{
            printf(" FIM DOS RESULTADOS.\n DESEJA REALIZAR UMA NOVA PESQUISA (S/N)?: ");
            scanf("%s",&RESP);
            system("CLS");
			}
		}
		if(OPC == 3) //OPCAO PARA VOLTAR
		{
			return 1;
		}
	}while((RESP == 's') || (RESP == 'S'));
	return 1;
}

//*=============================================================================
//| FUNÇÃO QUE REALIZA A BUSCA DAS INFORMAÇÕES SOLICITADAS NA PESQUISA
//*=============================================================================
int PALAVRAS_PESQUISA(FORCA JOGO[], int CHAVE, int TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(TAMANHO - 1 == 0) { BD_VAZIO(); return 0; }

	int INICIO = 1, FINAL = TAMANHO, MEIO;

   if (! ORDENADO)
   {
		PALAVRAS_ORGANIZA(PALAVRA,TAMANHO);
		ORDENADO = 1;
	}
	
	while (INICIO <= FINAL)
	{
		MEIO = (int)(INICIO + FINAL) / 2;
		if (PALAVRA[MEIO].NUMERO == CHAVE) return MEIO;
		if (PALAVRA[MEIO].NUMERO < CHAVE)  INICIO = MEIO + 1;
		else FINAL = MEIO - 1;
	}
	return -1; // não encontrou
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA GERAR UM RELATÓRIO DE TODAS AS PALAVRAS CADASTRADAS
//*=============================================================================
void PALAVRAS_RELATORIO(FORCA JOGO[], int TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(TAMANHO - 1 == 0) { BD_VAZIO(); return; }

	int i, j, LISTA = 0, PAGINAS = 1;
	int TOTAL;
	TOTAL = (TAMANHO - 1) / 10;
	if(((TAMANHO - 1) % 10) > 0)
	{
		TOTAL = TOTAL + 1;
	}
	fflush(stdin);

	system("CLS");
	printf(" *-----------------------------------------------------------------------*\n");
   printf(" |                             JOGO DA FORCA                             |\n");
   printf(" |          RELACAO DE PALAVRAS CADASTRADAS - PAGINA %-0.3d de %-0.3d          |\n", PAGINAS, TOTAL);
   printf(" *-----------------------------------------------------------------------*\n");
	for(i = 1; i < TAMANHO; i++)
   {
		printf(" | PALAVRA %.3d..: %-35s                    |\n",JOGO[i].NUMERO,JOGO[i].PALAVRA);
		printf(" | DICA.........: %-55s|\n",JOGO[i].DICA);
		printf(" | QTD DE LETRAS: %-0.2d                                                     |\n",JOGO[i].QTD_LETRAS);
		//printf(" | TRACOS.......: %-35s                    |\n",JOGO[i].TRACO);
		printf(" *-----------------------------------------------------------------------*\n");
		LISTA++;

		//LIMITA A QUANTIDADE DE RESULTADOS POR PÁGINA
		if(LISTA == 10 || i == TAMANHO - 1)
		{
			if(i == TAMANHO - 1) //FIM DO RELATÓRIO
			{
            LISTA = 0;
            printf("\n");
            printf(" FIM DO RELATORIO. PRESSIONE \"ENTER\" PARA VOLTAR...");
            getchar();;
				return;
			}
			else
			{
				PAGINAS++;
				printf("\n");
				printf(" PRESSIONE \"ENTER\" PARA CONTINUAR O RELATÓRIO...");
    			getchar();

            system("CLS");
            printf(" *-----------------------------------------------------------------------*\n");
            printf(" |                             JOGO DA FORCA                             |\n");
            printf(" |          RELACAO DE PALAVRAS CADASTRADAS - PAGINA %-0.3d de %-0.3d          |\n", PAGINAS, TOTAL);
            printf(" *-----------------------------------------------------------------------*\n");
         }
			LISTA = 0;
			
			fflush(stdin);
		} // FECHAMENTO DO IF QUE DELIMITA A QUANTIDADE DE RESULTADOS POR PÁGINA
	} // FECHAMENTO DO FOR UTILIZADO PARA EXIBIR TODOS OS RESULTADOS
} //FECHAMENTO DA FUNÇÃO PALAVRAS_RELATÓRIO


//####################################################################################

int PALAVRAS_VERIFICA(FORCA JOGO[], int CHAVE, int TAMANHO)
{
	int i;

	if (TAMANHO - 1 == 0)
	{
		return -2; // SIGNIFICA QUE O BANCO DE DADOS ESTÁ VAZIO
	}

	for(i = 1; i < TAMANHO; i++)
	{
		//SIGNIFICA QUE ENCONTROU E SERÁ RETORNADO O LOCAL
		if (PALAVRA[i].NUMERO == CHAVE) return i;
	}

	return -1; // SGNIFICA QUE NÃO ENCONTROU
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA EXCLUSÃO DE REGISTROS DO BANCO DE DADOS
//*=============================================================================
void PALAVRAS_EXCLUI(FORCA JOGO[], int *TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(*TAMANHO-1 == 0) { BD_VAZIO(); return; }

	int POSICAO, i, NUMERO, senha;
	char CONFIRMA = 'n', RESP;

	do
	{
      system("CLS");
      printf(" *-----------------------------------------------------------------------*\n");
      printf(" |                     EXCLUSAO DE PALAVRAS CADASTRADAS                  |\n");
      printf(" *-----------------------------------------------------------------------*\n");
		fflush(stdin);
		printf("\n");
		printf(" INFORME O NUMERO DA PALAVRA A SER EXCLUIDA: ");
		scanf("%d",&NUMERO);fflush(stdin);
		printf("\n");

		//BUSCA A POSICAO DA PALAVRA NO BANCO DE DADOS
		POSICAO = PALAVRAS_PESQUISA(PALAVRA, NUMERO, *TAMANHO);
		
		if (POSICAO >= 0) //SE ENCONTRAR O REGISTRO
		{
			//MOSTRA O REGISTRO ENCONTRADO
			PALAVRAS_MOSTRA(PALAVRA, POSICAO, 2);

			printf("\n");
			printf(" CONFIRMA A EXCLUSAO DA PALAVRA (S/N)? "); fflush(stdin);
			CONFIRMA = getchar(); fflush(stdin);
			if (CONFIRMA == 's' || CONFIRMA == 'S')
			{
				for(i = POSICAO; i < (*TAMANHO) - 1; i++)
				{
					//COPIA OS DADOS DO PRÓXIMO REGISTRO PARA O ANTERIOR
					PALAVRA[i] = PALAVRA[i + 1];

					//DECREMENTA OS NUMEROS DAS PALAVRAS SEGUINTES A QUE ESTÁ SENDO EXCLUIDA
					JOGO[i].NUMERO = JOGO[i + 1].NUMERO - 1;
				}

				(*TAMANHO)--; //DECREMENTA O CONTADOR DE PALAVRAS CADASTRADAS

				//ORGANIZA O BANCO DE DADOS
				PALAVRAS_ORGANIZA(PALAVRA, *TAMANHO);

				//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS
				PALAVRAS_GRAVACAO(PALAVRA, *TAMANHO);

				printf("\n");
				printf(" *-------------------------------*\n");
				printf(" | PALAVRA REMOVIDA COM SUCESSO! |\n");
				printf(" *-------------------------------*\n");
				printf("\n");
				printf(" DESEJA REMOVER OUTRA PALAVRA CADASTRADA (S/N)? ");
				scanf("%s",&RESP);
			}
			else
			{
				printf("\n");
            printf(" *-----------------------------*\n");
				printf(" | A PALAVRA NAO FOI REMOVIDA! |\n");
				printf(" *-----------------------------*\n");
				printf("\n");
				printf(" DESEJA REALIZAR UMA NOVA TENTATIVA (S/N)? ");
				scanf("%s",&RESP);
			}
		}
	   else
	   {
         printf(" *-------------------------------*\n");
			printf(" | A PALAVRA NAO FOI LOCALIZADA! |\n");
			printf(" *-------------------------------*\n");
			printf("\n");
			printf(" DESEJA REALIZAR UMA NOVA TENTATIVA (S/N)? ");
			scanf("%s",&RESP);
		}
		
		//MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
		if(*TAMANHO-1 == 0) { BD_VAZIO(); return; }
		
	}while(RESP == 's' || RESP == 'S');

	//ORGANIZA O BANCO DE DADOS
	PALAVRAS_ORGANIZA(PALAVRA, *TAMANHO);

	//GRAVA AS INFORMAÇÕES NO BANCO DE DADOS
	PALAVRAS_GRAVACAO(PALAVRA, *TAMANHO);
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA REALIZAR ALTERAÇÕES DE CADASTROS NO BANCO DE DADOS
//*=============================================================================
void PALAVRAS_ALTERA(FORCA JOGO[], int CHAVE, int *TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(*TAMANHO - 1 == 0) { BD_VAZIO(); return; }

	FORCA AUX;
	char RESPP;
	int CORRETO = 'n', OPCAO, POSICAO, NUMERO, i, senha;

	do
	{
      system("CLS");
      printf(" *------------------------------------------------------------------------*\n");
      printf(" |                   ALTERACAO DE PALAVRAS CADASTRADAS                    |\n");
      printf(" *------------------------------------------------------------------------*\n");
      printf("\n");
		printf(" DIGITE O NUMERO DA PALAVRA A SER ALTERADA: "); scanf("%d",&NUMERO);fflush(stdin);
		printf("\n");
		POSICAO = PALAVRAS_PESQUISA(PALAVRA, NUMERO, *TAMANHO);
		if (POSICAO >= 0) //encontrou registro
		{
			AUX = PALAVRA[POSICAO];
			system("cls");

			PALAVRAS_MOSTRA(JOGO, POSICAO, 1);

			printf(" *-------------------------------------------*\n");
			printf(" |       O QUE VOCE DESEJA ALTERAR?          |\n");
			printf(" *-------------------------------------------*\n");
			printf(" |  1 - ALTERAR A PALAVRA                    |\n");
			printf(" |  2 - ALTERAR A DICA                       |\n");
			printf(" |  3 - VOLTAR                               |\n");
			printf(" *-------------------------------------------*\n");
			do
			{
				printf(" DIGITE A OPCAO DESEJADA: ");
				scanf("%d",&OPCAO);fflush(stdin);
				switch (OPCAO)
				{
					case 1: printf(" INFORME A PALAVRA CORRETA: ");
					{
                  gets(AUX.PALAVRA); fflush(stdin);

                  //EXTRAI O TAMANHO DA PALAVRA DIGITADA
                  AUX.QTD_LETRAS = strlen(AUX.PALAVRA);

                  //DEIXA TODA A PALAVRA COM LETRAS MAIÚSCULAS
                  for(i = 0; i <= AUX.QTD_LETRAS; i++) AUX.PALAVRA[i] = toupper(AUX.PALAVRA[i]);

                  //ATUALIZA A QUANDIDADE DE LETRAS DA PALAVRA
						AUX.QTD_LETRAS = strlen(AUX.PALAVRA);
						
						break;
					}
					case 2: printf (" INFORME A DICA CORRETA: ");
					{
                  gets(AUX.DICA);fflush(stdin);
                  //DEIXA TODA A DICA DA PALAVRA COM LETRAS MAIÚSCULAS
                  for(i = 0; i <= strlen(AUX.DICA); i++) AUX.DICA[i] = toupper(AUX.DICA[i]);
                  break;
					}
					case 3: return;
					default :
					{
                  printf("\n");
						printf(" *-----------------------*\n");
						printf(" | ERRO: OPCAO INVALIDA! |\n");
						printf(" *-----------------------*\n");
						printf("\n");
					}
				}
			}while(OPCAO > 6 || OPCAO < 1);
			printf (" OS DADOS ESTAO CORRETOS (S/N)? ");
			CORRETO = getchar();
			fflush(stdin);
			if (CORRETO == 's' || CORRETO == 'S')
			{
				//ATUALIZA A PALAVRA NO BANDO DE DADOS
				PALAVRA[POSICAO] = AUX;
				
				//ATUALIZA A QUANTIDADE DE LETRA DA PALAVRA NO BANCO DE DADOS
				PALAVRA[POSICAO].QTD_LETRAS = strlen(AUX.PALAVRA);

				//PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
				//SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
				PALAVRAS_TRACOS(PALAVRA, POSICAO);
				
				printf("\n");
				printf(" *---------------------------------*\n");
				printf(" | OPERACAO REALIZADA COM SUCESSO! |\n");
				printf(" *---------------------------------*\n");
				printf("\n");
				printf(" DESEJA ALTERAR OUTRA PALAVRA CADASTRADA (S/N)? ");scanf("%s",&RESPP);
			}
			else
			{
            printf("\n");
            printf(" *-------------------------------------------*\n");
				printf(" | OPERACAO NAO REALIZADA!                   |\n");
				printf(" *-------------------------------------------*\n");
				printf("\n");
				printf(" DESEJA REALIZAR UMA NOVA TENTATIVA (S/N)? ");scanf("%s",&RESPP);
			}
		}
		else
		{
			fflush(stdin);
			printf("\n");
			printf(" *-------------------------------------------*\n");
			printf(" | ERRO: PALAVRA NAO CADASTRADA!             |\n");
			printf(" *-------------------------------------------*\n");
			printf("\n");
			printf(" DESEJA REALIZAR UMA NOVA TENTATIVA (S/N)? ");
			scanf("%s",&RESPP); fflush(stdin);
		}
	}while((RESPP == 's') || (RESPP == 'S'));
	system("CLS");
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA FALAR SOBRE O PROGRAMA E O DESENVOLVEDOR
//*=============================================================================
void SOBRE()
{
	system("CLS");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛ \n");
	printf(" Û                                                                  Û \n");
	printf(" Û COPYRIGHT (C) 2010 -  WEBSERRILHO SISTEMAS.                      Û \n");
	printf(" Û NOME DO PROGRAMA: JOGO DA FORCA                                  Û \n");
	printf(" Û VERSAO..........: 2.0 BETA 15/07/2010                            Û \n");
	printf(" Û DEDENVOLVEDOR...: THIAGO CESAR SERRILHO                          Û \n");
	printf(" Û E-MAIL..........: webserrilho@gmail.com                          Û \n");
	printf(" Û AGRADECIMENTOS..: A MINHA NAMORADA SHEYLA E A TODOS  QUE  VIEREM Û \n");
	printf(" Û                   A UTILIZAR OU SE SE INTERESSAR PELO PROGRAMA.  Û \n");
	printf(" Û                                                                  Û \n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛÛ \n");
	getchar();
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA JOGAR O JOGO DA FORCA
//*=============================================================================
void JOGA(FORCA JOGO[], RECORD T[], int TAMANHO)
{
   //MOSTRA UM AVISO SE O BANCO DE DADOS ESTIVER VAZIO
   if(TAMANHO - 1 == 0) { BD_VAZIO(); return; }

	int N_PAL, POSICAO, RESPOSTA, AUX_RESPi;
	int QTD_PAL = 0;             //QUANTIDADE DE PALAVRAS CADASTRADAS
	int QTD_PAL_DES = 0;         //QUANTIDADE DE PALAVRAS QUE JÁ FORAM DESCOBERTAS
	char RESP, CONFIRMA, OPC;
	int V_PAL_SORT[MAX];
	char LETRA[1];               //VETOR PARA ARMAZENAR UMA LETRA
	char RP_TENTATIVA;
	int TENTATIVAS = 0;          //TENTATIVAS RESTANTES ANTES DE SER INFORCADO
	int ACERTO = 0, ERRO = 0;    //CONTADORES DE LETRAS CERTAS E ERRADAS
	int L_RESTANTE = 0;          //QUANTIDADE DE LETRAS QUE NÃO FORAM DESCOBERTAS
	int PROXIMA = 0;             //1 VAI PRA PROXIMA PALAVRA E 0 NÃO VAI
	int j = 0,  i = 0, EXISTE = 0;
	char LETRA_MARCADA[23];      //VETOR PARA ARMAZENAR AS LETRAS JÁ MARCADAS
	int CONT_JOGADAS = 0;
	int PONTUACAO = 0;           //PONTUACAO DO JOGO
	char BONECO[9];              //BONEQUINHO QUE SERÁ MOSTRADO NA FORCA
	FORCA AUX;
	QTD_PAL = TAMANHO-1;

	//ZERA O VETOR DOS NUMEROS DE PALAVRAS SORTEADAS
   for(i = 1; i <= QTD_PAL; i++) { V_PAL_SORT[i] = 0; }

   do
	{
      system("CLS");
      do //SORTEIO DAS PALAVRAS
		{
			//ESVAZIA O VETOR QUE MOSTRA AS LETRAS MARCADAS
         for(i = 0; i<= 23; i++) { LETRA_MARCADA[i] = ' '; }
         
         //DEIXA INICIALMENTE O BONEQUINHO EM BRANCO
         for(i = 1; i<=9;i++) { BONECO[i] = ' '; }

			//SORTEIA UMA PALAVRA CADASTRADA
			N_PAL = rand() % QTD_PAL + 1;

			//ARMAZENA O NUMERO DAS PALAVRAS QUE JÁ FORAM SORTEADAS
			V_PAL_SORT[N_PAL]++;

			if(QTD_PAL_DES == QTD_PAL) //SE AS PALAVRAS TERMINAREM
			{
				printf("\n");
            printf(" *--------------------------------------------*\n");
				printf(" | AS PALAVRAS DO JOGO TERMINARAM             |\n");
				printf(" *--------------------------------------------*\n");
				ENCERRA:
				printf("\n");
				printf(" *--------------------------------------------*\n");
				printf(" |            RESULTADOS DO JOGO              |\n");
            printf(" *--------------------------------------------*\n");
            //SE OS PONTOS FOREM MAIORES DO QUE O RECORD VOCÊ PODE
            //COLOCAR O SEU NOME COMO NOVO RECORDISTA DO JOGO
				if(PONTUACAO > T[1].PONTOS)
				{
               printf(" |                                            |\n");
					printf(" |   VOCE BATEU O NOVO RECORDE DE PONTUACAO   |\n");
					printf(" |                                            |\n");
					printf(" | RECORD ANTERIOR...: %-0.4d                   |\n",T[1].PONTOS);
					printf(" | NOME DO RECORDISTA: %-22s |\n",T[1].NOME);
					printf(" | SEU NOVO RECORD...: %-0.4d                   |\n",PONTUACAO);
					printf(" |                                            |\n");
					printf(" *--------------------------------------------*\n");
					printf("\n");
					printf(" DIGITE O SEU NOME E PRESSIONE ENTER: ");
					fflush(stdin); gets(T[1].NOME); fflush(stdin);
					
					//CONVERTE AS LETRAS DO NOME PARA MAIUSCULAS
					for(i = 0; i<= strlen(T[1].NOME); i++)
					{
						T[1].NOME[i] = toupper(T[1].NOME[i]);
					}
					
					//ARMAZENA OS PONTOS DO JOGADOR NO RECORDE
					T[1].PONTOS = PONTUACAO;

					//PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
					//SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
					PALAVRAS_TRACOS(PALAVRA, POSICAO);
            }
				else //SENÃO É EXIBIDA UMA MENSAGEM INFORMANDO QUE VC NÃO CONSEGUIU
				{
               printf(" |                                            |\n");
               printf(" |    VOCE NAO BATEU O RECORDE DE PONTUACAO   |\n");
               printf(" |                                            |\n");
					printf(" | RECORD ATUAL......: %-0.4d                   |\n",T[1].PONTOS);
					printf(" | NOME DO RECORDISTA: %-22s |\n",T[1].NOME);
					printf(" | SUA PONTUACAO.....: %-0.4d                   |\n",PONTUACAO);
					printf(" |                                            |\n");
					printf(" *--------------------------------------------*\n");
					
					//PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
					//SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
					PALAVRAS_TRACOS(PALAVRA, POSICAO);
            }
				printf("\n");
				printf(" PRESSIONE \"ENTER\" PARA VOLTAR AO MENU...");
				getchar();
				return; //RETORNA AO MENU PRINCIPAL
			}
			//SE A PALAVRA JÁ FOI SORTEADA SORTEIA OUTRA
		}while(V_PAL_SORT[N_PAL] > 1);

		//LOCALIZA A PALAVRA SORTEADA
  		POSICAO = PALAVRAS_PESQUISA(PALAVRA, N_PAL, TAMANHO);

		//SE ENCONTROU O REGISTRO
		if (POSICAO >= 0)
		{
         do//LOOPIN ATÉ QUE A PALAVRA SEJA DESCOBERA OU AS CHANCES TERMINEM
         {
				//CONTA A QUANTIDADE DE LETRAS QUE AINDA FALTAM
				for(i = 0; i<= JOGO[POSICAO].QTD_LETRAS - 1; i++)
				{
					//SE A POSICAO FOR IGUAL A UM "#"
               if(JOGO[POSICAO].TRACO[i] == '#')
               {
                  L_RESTANTE++; //INCREMENTA O CONTADOR DE LETRAS FALTANTES
               }
            }

				//DESENHA A FORCA NA TELA
				DESENNHA_FORCA(PALAVRA, POSICAO, CONT_JOGADAS, TENTATIVAS, LETRA_MARCADA, BONECO);
				
				printf("\n");
				printf(" *--------------------------------*\n");
				printf(" | LETRA(S) DESCOBERTA(S)..: %0.2d   |\n",JOGO[POSICAO].QTD_LETRAS - L_RESTANTE);
				printf(" | LETRA(S) FALTANDO.......: %0.2d   |\n",L_RESTANTE);
				printf(" | TENTAVIVA(S) RESTANTE(S): %0.2d   |\n",-(TENTATIVAS) + 8);
				printf(" | PONTUACAO...............: %0.4d |\n",PONTUACAO);
				printf(" *--------------------------------*\n");

				if(L_RESTANTE == 0)//SE NÃO RESTAREM MAIS LETRAS
				{
               printf("\n");
               printf(" *----------------------------------*\n");
               printf(" | PARABENS, VOCE ACERTOU A PALAVRA |\n");
               printf(" *----------------------------------*\n");
               printf("\n");
               printf(" PRESSIONE \"ENTER\" PARA CONTINUAR...");
					getchar();
					getchar();
					PROXIMA = 1; //INDICA QUE A PALAVRA FOI DESCOBERTA
					QTD_PAL_DES++; //INCREMENTA O CONTADOR DE PALAVRAS DESCOBERTAS
            }

            if(TENTATIVAS >= 8) //SE AS TENTATIVAS TERMINAREM
            {
               printf("\n");
               printf(" *----------------------------------*\n");
               printf(" | INFELISMENTE VOCE FOI ENFORCADO  |\n");
               printf(" *----------------------------------*\n");
               printf("\n");
               printf(" PRESSIONE \"ENTER\" PARA CONTINUAR...");
					getchar();
					getchar();
					fflush(stdin); system("CLS");
					goto ENCERRA;
				}

            L_RESTANTE = 0;   //ZERA CONTADOR DE LETRAS RESTANTES
            ACERTO     = 0;   //ZERA O CONTADOR DE ACERTOS
            ERRO       = 0;   //ZERA O CONTADOR DE ERROS
				LETRA[0]   = ' '; //ZERA A LETRA ESCOLHIDA

				if(TENTATIVAS < 8  && PROXIMA != 1)
				{
					VOLTA:;
					printf("\n");
					do //VOLTA CASO RESOLVA NÃO DESISTIR DO JOGO
					{
	               printf(" DIGITE UMA LETRA E PRESSIONE ENTER (0=ENCERRA): ");
	               scanf("%s",&LETRA);
	               if(LETRA[0] == '0')
	               {
							printf(" DESEJA DESISTIR DO JOGO (S/N)? ");
							scanf("%s",&RESP);
							if(RESP == 'S' || RESP == 's')
							{
	                     fflush(stdin); system("CLS"); goto ENCERRA;
							}
						}
					}while(LETRA[0] == '0');
					
               //CONVERTE A LETRA PARA MAÚSCULA
               LETRA[0] = toupper(LETRA[0]);

               //VERIFICA SE A LETRA ESCOLHIDA JÁ FOI MARCADA
					for(i = 0; i <= CONT_JOGADAS; i++)
					{
						if(LETRA_MARCADA[i] == LETRA[0]) //SE JA FOI MARCADA
						{
							EXISTE++; //INCREMENTA O CONTADOR EXISTE
						}
					}

					if(EXISTE >= 1)//SE EXISTIR VOLTA A PEDIR UMA NOVA LETRA
   				{
						printf("\n");
                  printf(" *-----------------------------*\n");
                  printf(" | ERRO: LETRA JA MARCADA      |\n");
                  printf(" *-----------------------------*\n");
                  EXISTE = 0;
                  goto VOLTA;
               }
					else //SENÃO ARMAZENA A LETRA ESCOLHIDA
					{
                  LETRA_MARCADA[CONT_JOGADAS] = LETRA[0];
					}
					system("CLS");

	            //COMPARA A LETRA COM AS LETRAS DA PALARA SORTEADA
		   		for(i = 0; i<= JOGO[POSICAO].QTD_LETRAS; i++)
					{
	               if(LETRA[0] == JOGO[POSICAO].PALAVRA[i]) //SE EXISTIR A LETRA
						{
							JOGO[POSICAO].TRACO[i] = LETRA[0]; //SUBSTITUI O "#" PELA LETRA
							ACERTO++; //INCREMENTA O CONTADOR DE ACERTOS
							PONTUACAO+= 10; //INCREMENTA A PONTUACAO DO JOGO
						}
						else
						{
							ERRO++; //INCREMENTA O CONTADOR DE ERROS
						}
					}

					if(ACERTO == 0) //SE NÃO OUVER NENHUM ACERTO
					{
						TENTATIVAS++; //INCREMENTA O CONTADOR DE TENTATIVAS

						//PREENCHE O BONEQUINHO DE ACORDO COM AS TENTATIVAS
						if(TENTATIVAS == 1) BONECO[TENTATIVAS] = '|';
						if(TENTATIVAS == 2) BONECO[TENTATIVAS] = 'O';
						if(TENTATIVAS == 3) BONECO[TENTATIVAS] = '|';
						if(TENTATIVAS == 4) BONECO[TENTATIVAS] = '/';
						if(TENTATIVAS == 5) BONECO[TENTATIVAS] = '\\';
						if(TENTATIVAS == 6) BONECO[TENTATIVAS] = '|';
						if(TENTATIVAS == 7) BONECO[TENTATIVAS] = '/';
						if(TENTATIVAS == 8) BONECO[TENTATIVAS] = '\\';
					}
               CONT_JOGADAS++;//INCREMENTA O CONTADOR DE JOGADAS
				}
				//SE EM 8 TENTATIVAS NAO ACERTAR O JOGO TERMINA
         }while(TENTATIVAS <= 8 && PROXIMA != 1);

         //PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
         //SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
         PALAVRAS_TRACOS(PALAVRA, POSICAO);

			//ORTANIZA O BANCO DE DADOS DE ACORDO COM O NUMERO DAS PALAVRAS
			PALAVRAS_ORGANIZA(PALAVRA, TAMANHO);

			CONT_JOGADAS = 0; //ZERA O CONTADOR DE JOGADAS
         TENTATIVAS   = 0; //ZERA O CONTADOR DE TENTATIVAS RESTANTES
         L_RESTANTE   = 0; //ZERA O CONTADOR DE LETRAS RESTANTES
         ACERTO       = 0; //ZERA O CONTADOR DE ACERTOS
         ERRO         = 0; //ZERA O CONTADOR DE ERROS
         PROXIMA      = 0; //ZERA O CONTADOR QUE INDICA PALAVRA DESCOBERTA
         EXISTE       = 0; //ZERA O CONTADOR DE LETRAS REPETIDAS
		}
	}while(QTD_PAL_DES <= QTD_PAL);
	return; //RETORNA PARA O MENU PRINCIPAL
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA EMITIR UM AVISO CASO O BANCO DE DADOS ESTEJA VAZIO
//*=============================================================================
void BD_VAZIO()
{
	system("cls");
	printf("\n");
	printf(" *------------------------------------------------*\n");
	printf(" |                     ATENCAO                    |\n");
	printf(" *------------------------------------------------*\n");
	printf(" |                                                |\n");
 	printf(" | O BANCO DE DADOS ESTA VAZIO. UTILIZE  A  OPCAO |\n");
	printf(" | CADASTRAR PARA INSERIR NOVAS PALAVRAS NO BANCO |\n");
	printf(" | DE DADOS.                                      |\n");
	printf(" |                                                |\n");
	printf(" *------------------------------------------------*\n");
	printf("\n");
	printf(" PRESSIONE \"ENTER\" PARA CONTINUAR...");
	getchar();
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA MOSTRAR A PONTUAÇÃO RECORD DO JOGO
//*=============================================================================
void PONTOS_RECORD(RECORD T[])
{
	system("CLS");
   printf("\n");
	printf(" *--------------------------------------------*\n");
	printf(" |                RECORD DO JOGO              |\n");
   printf(" *--------------------------------------------*\n");
	printf(" |                                            |\n");
	printf(" | RECORD ATUAL......: %-0.4d PONTOS            |\n",T[1].PONTOS);
	printf(" | NOME DO RECORDISTA: %-22s |\n",T[1].NOME);
	printf(" |                                            |\n");
	printf(" *--------------------------------------------*\n");
	printf("\n");
	printf(" PRESSIONE \"ENTER\" PARA VOLTAR AO MENU...");
	getchar();
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA GRAVAR O RECORD DE PONTOS NO BANCO DE DADOS PONTOS
//*=============================================================================
void PONTOS_GRAVA(RECORD T[])
{
	int i;
   FILE *BD_PONTOS;
	//ABRE O BANCO DE DADOS PONTOS
   BD_PONTOS = fopen("BD_PONTOS.DAT", "w+b");
  	if (!BD_PONTOS)
  	{
      printf(" *-----------------------------------------*\n");
      printf(" | ERRO AO SALVAR NO BANCO DE DADOS PONTOS |\n");
      printf(" *-----------------------------------------*\n");
  		return;
  	}
	//GRAVA O RECORDE NO BANCO DE DADOS PONTOS
  	for(i = 1; i <=1; i++)
  	{
      fwrite(&T[i], sizeof(RECORD), 1, BD_PONTOS);
	}
	//FECHA O BANCO DE DADOS PONTOS
	fclose(BD_PONTOS);
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA LEITURA DO BANDO DE DADOS PONTOS
//*=============================================================================
void PONTOS_LEITURA(RECORD T[])
{
	FILE *BD_PONTOS;
	//ABRE O BANCO DE DADOS
  	BD_PONTOS = fopen("BD_PONTOS.DAT", "a+b");

	  if (!BD_PONTOS) //SE OCORRER ALGUM PROBLEMA
  	{
      printf(" *---------------------------------------*\n");
      printf(" | ERRO AO ABRIR O BANCO DE DADOS PONTOS |\n");
      printf(" *---------------------------------------*\n");
  		return;
  	}
   while(!feof(BD_PONTOS))//LE O ARQUIVO ATÉ O FIM
   {
		fread(&T[1], sizeof(RECORD), 1, BD_PONTOS);
	}
	//FECHA O BANCO DE DADOS
	fclose(BD_PONTOS);
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA CONTAR O NUMERO DE VEZES QUE O JOGO FOI EXECUTADO
//*=============================================================================
void N_EXECUCOES_DO_JOGO(RECORD T[])
{
   //PARTE UTILIZADA PARA GRAVAÇÃO DO RECORD INICIAL DO JOGO
   //FAZ ISSO NA PRIMEIRA VEZ QUE O JOGO É EXECUTADO
   
  	T[1].N_EXECUCOES++; //INCREMENTA O CONTADOR DE EXECUÇÕES

	if(T[1].N_EXECUCOES == 1) //SE O CONTADOR DE EXECUÇÕES FOR == 1
	{
		//INSERE O RECORDE DE PONTUACAO INICIAL
		T[1].PONTOS = 100;

		//INSERE O NOME INICIAL DO RECORDISTA
		strcpy(T[1].NOME, "THIAGO SERRILHO");
	}
	
	//RESTRINGE O JOGO A UM CERTO LIMITE DE EXECUÇÕES
	if(T[1].N_EXECUCOES >= 100)
	{
		printf("\n");
		printf(" *-----------------------------------------------*\n");
		printf(" | O LIMITE DE EXECUCOES DO JOGO FOI ATINGIDO... |\n");
		printf(" *-----------------------------------------------*");
		getchar();
		exit(0);
	}
	return;
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PRENCHER O VETOR TRAÇO COM "#"
//*=============================================================================
void PALAVRAS_TRACOS(FORCA JOGO[], int POSICAO)
{
	int i;

	//PREENCHE O VETOR TRACO COM "#" DE ACORDO COM O TAMANHO DA PALAVRA
	//SE FOR UMA PALAVRA COMPOSTA PREENCHE O ESPAÇO COM UM "-"
	for(i = 0; i <= JOGO[POSICAO].QTD_LETRAS; i++)
	{
      //SE EXISTIR EXPAÇO OU HÍFEM ENTRE PALAVRAS
      if(JOGO[POSICAO].PALAVRA[i] == ' ' || JOGO[POSICAO].PALAVRA[i] == '-')
      {
         JOGO[POSICAO].TRACO[i] = '-'; //PREENCHE COM UM "-"
      }
      else JOGO[POSICAO].TRACO[i] = '#';
   }
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA EXIBIR A TELA DE TITULO DO JOGO
//*=============================================================================
void TELA_DE_TITULO()
{
	system("CLS");
	printf("\n");
	printf("     ÛÛÛÛÛÛÛÛÛÛÛÛ    Û ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ   ÛÛÛ  ÛÛÛÛ  \n");
	printf("     ÛÛÛÛÛÛÛÛÛÛÛÛ    Û Û  Û Û    Û  Û   Û  Û Û  Û  \n");
	printf("     ÛÛÛÛ    ÛÛÛÛ Û  Û Û  Û Û ÛÛ Û  Û   Û  Û ÛÛÛÛ  \n");
	printf("     ÛÛÛ      ÛÛÛ ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ   ÛÛÛ  Û  Û    \n");
	printf("     ÛÛÛ       |                                         \n");
	printf("     ÛÛÛ       O     ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ ÛÛÛÛ      \n");
	printf("     ÛÛÛ      /|\\    Û    Û  Û Û  Û Û  Û Û  Û     \n");
	printf("     ÛÛÛ       |     ÛÛÛ  Û  Û ÛÛÛÛ Û    ÛÛÛÛ \n");
	printf("     ÛÛÛ      / \\    Û    Û  Û Û Û  Û  Û Û  Û \n");
	printf("     ÛÛÛ             Û    ÛÛÛÛ Û  Û ÛÛÛÛ Û  Û 2.0\n");
	printf("     ÛÛÛ                                                \n");
	printf("    ÛÛÛÛÛ\n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  DESENVOLVEDOR: THIAGO C. SERRILHO          \n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  DATA: 15/07/2010      \n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  CONTATO: webserrilho@gmail.com        \n");
	printf("\n");
}

//*=============================================================================
//| FUNÇÃO UTILIZADA PARA DESENHAR A FORCA E O BONEQUINHO SENDO ENFORCADO
//*=============================================================================
void DESENNHA_FORCA(FORCA JOGO[], int POSICAO, int QTD_LETRAS_MARCADAS, int TENTATIVAS, char LETRAS_MARCADAS[], char BONECO[])
{
	int i;
	system("CLS");
	printf("\n");
	printf("     ÛÛÛÛÛÛÛÛÛÛÛÛ                LETRAS QUE JA FORAM MARCADAS\n");
	printf("     ÛÛÛÛÛÛÛÛÛÛÛÛ  *------------------------------------------------------\n");
	printf("     ÛÛÛÛ    ÛÛÛÛ  |");
	//EXIBE AS LETRAS QUE JÁ FORAM MARCADAS
	for(i=0; i <= QTD_LETRAS_MARCADAS; i++)
	{
		printf(" %c",LETRAS_MARCADAS[i]); //LETRAS MARCADAS
	}
	printf("\n");
	printf("     ÛÛÛ      ÛÛÛ  *------------------------------------------------------\n");
	printf("     ÛÛÛ       %c    \n", BONECO[1]); //CORDA
	printf("     ÛÛÛ       %c    \n", BONECO[2]); //CABEÇA
	printf("     ÛÛÛ      %c%c%c \n", BONECO[4], BONECO[3], BONECO[5]);//BRAÇO E, TRONCO 1, BRAÇO D
	printf("     ÛÛÛ       %c    \n", BONECO[6]); //TRONCO 2
	printf("     ÛÛÛ      %c %c  \n", BONECO[7], BONECO[8]);//PERNA E, PERNA D
	printf("     ÛÛÛ             \n");
	printf("     ÛÛÛ             \n");
	printf("    ÛÛÛÛÛ            \n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  *-----------------------------------------------------------\n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  | PALAVRA: ");
	//EXIBE AS PALAVRA ESCONDIDA POR "#"
	for(i = 0; i<= JOGO[POSICAO].QTD_LETRAS-1; i++)
	{
		printf(" %c",JOGO[POSICAO].TRACO[i]); //EXIBE OS "#" OU "-"
	}
	printf("\n");
	printf(" ÛÛÛÛÛÛÛÛÛÛÛ  *-----------------------------------------------------------\n");
	printf("\n");
	
	//EXIBE A DICA PARA O JOGADOR TENTAR DESCOBRIR A PALAVRA E A QUANTIDADE DE LETRAS
	printf(" *------------------------------------------------------------------------\n");
   printf(" | DICA: %-35s\n", JOGO[POSICAO].DICA); //DICA DA PALAVRA
   printf(" *------------------------------------------------------------------------\n");
   printf(" | COM %-0.2d LETRA(S).\n", JOGO[POSICAO].QTD_LETRAS); //QTD DE LETRAS
   printf(" *------------------------------------------------------------------------\n");
}

