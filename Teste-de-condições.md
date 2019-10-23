# Estruturas de teste
A partir do momento em que as operações básicas foram assimiladas chega o momento de fazer uso detas em operações um pouco mais complexas. Para isso temos as estruturas abaixo:

# Estrutura de teste **IF**
Nesta estrutura é feito o teste por um resutlado verdadeiro (TRUE) para que uma ação ou uma lista de ações sejam executadas. Caso o resultado do teste seja falso (FALSE) o fluxo segue para o próximo teste. Assim sucessivamente até que não havendo mais testes e nenhum resultado TRUE seja alcançado o bloco de ações _else_ é executado.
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
````python
lista = [1,2,3,4,5]
cont = 0
for cont in lista : 
  ação_1
  ação_2
  cont =+ 1

````