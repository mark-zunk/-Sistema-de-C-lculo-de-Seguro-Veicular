# -Sistema-de-C-lculo-de-Seguro-Veicular
#include <stdio.h>

int main() {

    int tipoveiculo, tipoSeguro, idade, eixos = 0;
    float valorBase, adicionalCategoria = 0, adicionalIdade = 0, cobertura = 0, total;
    printf("Tipo de veiculo:\n");
    printf("1 - Passeio\n2 - Carga\n3 - Caminhonete\n4 - Moto <1000\n5 - Moto >=1000\n");
    scanf("%d", &tipoveiculo);
    if(tipoveiculo < 1 || tipoveiculo > 5){
        printf("Opcao invalida!\n");
        return 0;
}
    printf("Idade do condutor: ");
    scanf("%d", &idade);
    if(tipoveiculo == 2 || tipoveiculo == 3){
        printf("Numero de eixos: ");
        scanf("%d", &eixos);
    }
    printf("Tipo de seguro:\n1 - Basico\n2 - Parcial\n3 - Completo\n");
    scanf("%d", &tipoSeguro);
    if(tipoveiculo == 4 || tipoveiculo == 5)
        valorBase = 1200;
    else
        valorBase = 1000;

    switch(tipoveiculo){
        case 1: adicionalCategoria = valorBase * 0.10; break;
        case 2: adicionalCategoria = valorBase * 0.20; break;
        case 3: adicionalCategoria = valorBase * 0.33; break;
        case 4: adicionalCategoria = valorBase * 0.80; break;
        case 5: adicionalCategoria = valorBase * 0.90; break;
    }
    if(idade < 25)
        adicionalIdade = valorBase * 0.15;
    else if(idade <= 29)
        adicionalIdade = valorBase * 0.10;
    else
        adicionalIdade = valorBase * 0.05;
    if(tipoSeguro == 1){
        if(tipoveiculo == 1) cobertura = 2;
        else if(tipoveiculo == 2 || tipoveiculo == 3) cobertura = valorBase * (0.03 * eixos);
        else if(tipoveiculo == 4) cobertura = -5;
        else if(tipoveiculo == 5) cobertura = 10;
    }
    if(tipoSeguro == 2){
        if(tipoveiculo == 1) cobertura = 2;
        else if(tipoveiculo == 2 || tipoveiculo == 3) cobertura = valorBase * (0.05 * eixos);
        else if(tipoveiculo == 4) cobertura = 15;
        else if(tipoveiculo == 5) cobertura = 20;
    }
    if(tipoSeguro == 3){
        if(tipoveiculo == 1) cobertura = 10;
        else if(tipoveiculo == 2 || tipoveiculo == 3) cobertura = valorBase * (0.10 * eixos);
        else if(tipoveiculo == 4) cobertura = 80;
        else if(tipoveiculo == 5) cobertura = 100;
    }
    total = valorBase + adicionalCategoria + adicionalIdade + cobertura;
    printf("\n===== RELATORIO =====\n");
    printf("Valor base: %.2f\n", valorBase);
    printf("Adicional categoria: %.2f\n", adicionalCategoria);
    printf("Adicional idade: %.2f\n", adicionalIdade);
    printf("Cobertura: %.2f\n", cobertura);
    printf("TOTAL DO SEGURO: %.2f\n", total);

    return 0;
}
