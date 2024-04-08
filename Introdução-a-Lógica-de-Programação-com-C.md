Welcome to the estudos-logica-com-C wiki!

# Lógica de Programação em C

## Introdução

A linguagem de programação C é uma linguagem de programação de propósito geral amplamente utilizada em sistemas operacionais, aplicativos de sistema e hardware. É conhecida por sua eficiência e desempenho, sendo uma das linguagens mais populares e influentes.

## Conceitos Fundamentais

### Variáveis e Tipos de Dados

Em C, as variáveis são espaços de memória reservados para armazenar valores. Cada variável tem um tipo de dados associado, como inteiros (`int`), ponto flutuante (`float`), caracteres (`char`), entre outros.

```c
int idade = 25;
float altura = 1.75;
char letra = 'A';

# Estruturas de Controle

As estruturas de controle permitem controlar o fluxo de execução de um programa. As principais são:

- Condicional (if-else): Executa um bloco de código se uma condição for verdadeira.

if (idade >= 18) {
    printf("Você é maior de idade.\n");
} else {
    printf("Você é menor de idade.\n");
}

- Loop (for, while, do-while): Executa um bloco de código repetidamente enquanto uma condição for verdadeira.

for (int i = 0; i < 5; i++) {
    printf("Número: %d\n", i);
}

-Switch-case: Executa um bloco de código dependendo do valor de uma expressão.

switch (opcao) {
    case 1:
        printf("Opção 1 selecionada.\n");
        break;
    case 2:
        printf("Opção 2 selecionada.\n");
        break;
    default:
        printf("Opção inválida.\n");
}

#Funções

-As funções permitem organizar o código em blocos reutilizáveis. Uma função possui um nome, tipo de retorno (opcional) e parâmetros (opcional).

// Declaração da função
int soma(int a, int b) {
    return a + b;
}

// Chamada da função
int resultado = soma(3, 4);
printf("Resultado: %d\n", resultado);


#Arrays

-Arrays são coleções de elementos do mesmo tipo. Os elementos são acessados por meio de índices.

int numeros[5] = {1, 2, 3, 4, 5};
printf("Terceiro número: %d\n", numeros[2]);


#Conclusão

-A lógica de programação em C envolve o entendimento e aplicação desses conceitos fundamentais. Com prática e domínio desses conceitos, é possível desenvolver uma ampla variedade de programas eficientes e robustos em C.



