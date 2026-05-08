#include <stdio.h>
#include <sys/socket.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <unistd.h>
int main(int argc,char  *agrv[]){


        if(argc<2){
                printf("Modo De Uso!.. /.portscan 8.8.8.8");
                return 0;
        }

        int meusocket;
        int conecta;
        int porta;
        int inicio = 0;
        int final = 65535;
        char *destino = agrv[1];
        struct sockaddr_in alvo;

        for(porta=inicio;porta<final;porta++){



        meusocket = socket(AF_INET,SOCK_STREAM,0);
        alvo.sin_family = AF_INET;
        alvo.sin_port = htons(porta);
        alvo.sin_addr.s_addr = inet_addr(destino);

        conecta = connect(meusocket, (struct sockaddr *)&alvo, sizeof alvo);

        if (conecta == 0){
                printf("Portas %d - status [ABERTA] \n",porta);
                close(meusocket);
                close(conecta);
        } else {
                close(meusocket);
                close(conecta);
        }
        }
}

