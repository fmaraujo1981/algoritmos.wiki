Listas de Exercícios - ADS 20171

0. Faça um algoritmo que leia a data de nascimento(dia, mês e ano), e informe a idade correta

1. Faça um algoritmo que leia a data de nascimento de uma pessoa  e mostre-a expressa em anos, meses e dias.

1.1 FAÇA UM PROGRAMA QUE O USUÁRIO INFORME QUANTOS DIAS DE VIDA ELE TEM e o sistema mostre-a expressa em anos, meses e dias de vida.

2. O custo ao consumidor de um carro novo é a soma do custo de fábrica com a percentagem do distribuidor e dos impostos (aplicados ao custo de fábrica). Supondo que a percentagem do distribuidor seja de 28% e os impostos de 45%, escrever um algoritmo que leia o custo de fábrica de um carro e escreva o custo ao consumidor.

3.  Elabore um algoritmo que dada a idade de um nadador classifica-o em uma das seguintes categorias: 
infantil A = 5 - 7 anos
infantil B = 8 -10 anos
juvenil A = 11 -13 anos
juvenil B = 14 -17 anos
adulto = maiores de 18 anos

4) Faça um algoritmo para efetuar o cálculo do IMC. Sabendo que é feito dividindo o peso (em quilogramas) pela altura (em metros) ao quadrado.

5)apos calcular o IMC informe, o de acordo com o sexo informe a situação de acordo com a tabela a seguir:

Condição					IMC em Mulheres	IMC em Homens
abaixo do peso					< 19,1	< 20,7
no peso normal				19,1 - 25,8	20,7 - 26,4
marginalmente acima do peso	25,8 - 27,3	26,4 - 27,8
acima do peso ideal			27,3 - 32,3	27,8 - 31,

___________________________________________________________________________________________________________________
22-03-2017

1) Escreva um algoritmo para ler um valor  e escrever o seu antecessor. 

2) Escreva um algoritmo para ler as dimensões de um retângulo (base e altura), calcular e escrever a área do retângulo, e caso seja um quadrado, exibir a frase: área de um quadrado



--------------

faça um algoritmo uma pessoa informa um número aleatório entre 0 e 10 e outra pessoa irá tentar acertar o numero.
o sistema deve informar se o numero da tentativa é maior ou menor que o numero indicado pelo usuário inicialmente.
o programa so termina quando adivinhar

-mudança 1:
o sistema deve gerar o numero aleatório

-mudança 2:
 exibir no final quantas tentativas foram necessárias até acertar

pesquisa para dia 19/04
Algoritmo de ordenação

Bubble sortz	
Selection Sort
Insertion sort
Quick sort
Count sort
Shell sort
Merge sort


====== exercícios 05/04/2017
1) Faça um programa que peça uma nota, entre zero e dez. Mostre uma mensagem caso o valor seja inválido e continue pedindo até que o usuário informe um valor válido.

2) Faça um programa que leia um nome de usuário e a sua senha e não aceite a senha igual ao nome do usuário, mostrando uma mensagem de erro e voltando a pedir as informações.

3) Faça um programa que leia 5 números e informe a soma e a média dos números.

5) Faça um programa que receba dois números inteiros e gere os números inteiros que estão no intervalo compreendido por eles.
6) Desenvolva um gerador de tabuada, capaz de gerar a tabuada de qualquer número inteiro entre 1 a 10. O usuário deve informar de qual numero ele deseja ver a tabuada. A saída deve ser conforme o exemplo abaixo:

	Tabuada de 5:	
	5 X 1 = 5
	5 X 2 = 10
	...
	5 X 10 = 50
7) Faça um programa que o usuário informe a quantidade de alunos de uma turma, o sistema deve ler o peso e altura de cada aluno, ao final informar a média dos pesos, alturas e imc.
8) o programa anterior, deve informar ao final o aluno com maior e menor imc.


===== exercícios 12/04/2017 =======

1)Faça um algoritmo para converter valores de celsius para fahrenheit
2)Faça um algoritmo para converter valores de fahrenheit celsius 
3)Um programa que o usuário informe a Km percorrida e a quantidade de litros abastecidas, o sistema informe o consumo do veículo.
4)sistema deve perguntar quantos cigarros a pessoa fuma por dia  e por quantos anos ela já fuma. Sabendo que cada cigarro se perde 10min de vida sistema deve calcular quantos dias de vida o fumente perderá
5) o sistema deve perguntar a medida dos 3 lados de um triangulo, o sistema deve informar o tipo de triangulo: equilatero, isosceles ou escaleno.
6)Faça um Programa que leia um vetor de 5 números inteiros e mostre-os.
7)Faça um Programa que leia um vetor de 10 números reais e mostre-os na ordem inversa.
8) Faça um Programa que leia 20 números inteiros e armazene-os num vetor. Armazene os números pares no vetor PAR e os números IMPARES no vetor impar. Imprima os três vetores.






'''Faça um algoritmo para converter valores de celsius para fahrenheit'''
fahrenheit=0
celsius=int(input("Digite a temperatura em C°:"))
fahrenheit=((celsius*9)+160)/5
print("Temperatura fahrenheit =",fahrenheit)

________________________________________________________________________________

'''2)Faça um algoritmo para converter valores de fahrenheit celsius'''
celsius=0
fahrenheit=int(input("Digite a temperatura em F°:"))
celsius=((fahrenheit-32)*5)/9
print("Temperatura celcius =",celsius)

______________________________________________________________

'''Um programa que o usuário informe a Km percorrida e a quantidade de litros abastecidas, o sistema informe o consumo do veículo.'''
consumo=0
km=int(input("Informe quantos quilometros foram percorrido"))
litro=int(input("Informe quantos litros foram consumidos"))
consumo=km/litro
print("O consumo médio é ",consumo,"km/l")



'''4) Sabendo que cada cigarro se perde 10min de vida sistema deve calcular quantos dias de vida o fumente perderá'''
tempoperdido=0
tempo=0
quantidade=int(input("Informe quantos cigarros você fuma por dia: "))
temp=int(input("informe a quanto tempo você fuma: "))
tempo=((temp*365)*quantidade)*10
tempoperdido=temp/\
             60
print ("numero  fumando:", tempo)





