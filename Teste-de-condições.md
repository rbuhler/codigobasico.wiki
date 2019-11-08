# Estruturas de teste
A partir do momento em que as operações básicas foram assimiladas chega o momento de fazer uso destas em operações um pouco mais complexas. Para isso temos as estruturas abaixo:

# Estrutura de teste **IF**
Nesta estrutura é feito um teste por um resultado verdadeiro (TRUE) para que uma ação ou uma lista de ações sejam executadas. 

**Se** o resultado do teste for falso (FALSE) o fluxo segue para o próximo teste. Assim sucessivamente até que, não havendo mais testes e nenhum resultado TRUE tenha sido alcançado **Então** o bloco de ações _else_ é executado.
````python
if 1 < 2 :
  ação_1
  ação_2
  ...
elif 1 > 2 :
  ação_3
  ação_4
else :
  ação_5

````

# Estrutura de teste **WHILE**
A estrutura _while_ faz um teste por um resultado TRUE para que um loop seja executado.

Caso o reultado do teste seja TRUE um bloco de ações é executado e o teste é feito novamente. Este procedimento é repetido indefinidamente **Enquanto** o teste retornar TRUE. No momento em que o teste retornar FALSE o loop é encerrado.
````python
max = 10
cont = 0
while cont < max :
  ação_1
  ação_2
  ...
  cont =+ 1

````
# Estrutura de teste **FOR**
De forma bastante semelhante com a estrutura _while_ a estrutura _for_ faz um teste por um resultado TRUE para executar um bloco de ações.

A diferença básica entre estas duas estruturas é que o _for_ é aplicado em situações onde já se sabe com antecedência o número de loops a serem executados. Para a estrutura _while_ a número de loops pode variar dinamicamente.

````python
lista = [0,1,2,3,4,5]
cont = 0
for cont in lista : 
  ação_1
  ação_2
  cont =+ 1

````