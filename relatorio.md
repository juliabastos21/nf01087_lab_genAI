# Relatorio
## Parte 1
Ferramenta usada: Google Gemini
Data: 01/12/26
Versão gratuita
Link: https://share.gemini.google/OLBMKClllNPa

## Parte 2
1. "explique estrutura de dados"
2. "explique estrutura de dados para alguém que nunca viu nada sobre, de forma resumida"
3. No primeiro prompt o Gemini usou palavras mais técnicas como Arrays, Stacks, etc. Já no segundo prompt ele deu um exemplo mais simples, do dia a dia. Usando de exemplo uma caixa bagunçada

## Parte 3
Prompt: "escreva um programa que leia um vetor de 10 inteiros e imprima quantos deles são pares"

Codigo gerado:
```
# Cria uma lista vazia para armazenar os 10 números
numeros = []
pares_contador = 0

print("Digite 10 números inteiros:")
for i in range(10):
    num = int(input(f"Número {i + 1}: "))
    numeros.append(num)
    
    # Verifica se o número é par
    if num % 2 == 0:
        pares_contador += 1

# Exibe o resultado final
print(f"\nVocê digitou {pares_contador} números pares.")
```

Explicação: com o range ele cria um loop pra ler os 10 numeros. Com numeros.append(num) ele adiciona esses numeros a lista, e depois no if verifica se é par ou não, se for adiciona no pares_contador. Por ultimo mostra os pares com o print.

Prompt modificado:
```
#include <stdio.h>

int main() {
    // Declara um vetor (array) que comporta 10 números inteiros
    int vetor[10];
    
    // Cria uma variável para contar quantos números pares existem (começa em 0)
    int contadorPares = 0;
    
    // Pede para o usuário digitar os 10 números
    printf("Digite 10 numeros inteiros:\n");
    
    // O laço 'for' repete 10 vezes (de i = 0 até i = 9)
    for (int i = 0; i < 10; i++) {
        printf("Numero %d: ", i + 1);
        
        // Lê o número digitado e guarda na posição 'i' do vetor
        scanf("%d", &vetor[i]);
        
        // Verifica se o número atual é par (resto da divisão por 2 é igual a 0)
        if (vetor[i] % 2 == 0) {
            contadorPares++; // Se for par, soma 1 no nosso contador
        }
    }
    
    // Mostra o resultado final na tela
    printf("\nTotal de numeros pares encontrados: %d\n", contadorPares);
    
    return 0; // Encerra o programa com sucesso
}
```

No primeiro prompt ele gerou um código em python, logo um código mais curto. Quando ele fez em C ele ficou maior, tanto pela linguagem quanto pelos comentários que eu pedi. O gemini foi fiel ao comando e eu entendi ambos os codigo. Verifiquei usando o VS code.

