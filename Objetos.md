# OBJETOS
> Em Python tudo é objeto.

## Princípios
* **Coesão**: responsabilidade única
* **Acoplamento**: característica de poder ser reutilizado

**Objetivo**: Alta coesão e baixo acoplamento.

Isso significa que o código tem apenas uma única responsabildiade de pode facilmente ser reutilizado. 

## Metodologias
### Desenvolvimento Estruturado
O desenvolvimento **Estruturado** consiste em pensar na solução de forma "estruturada".
Isso quer dizer pensar no desenvolvimento como um conjunto de funções executadas em cascada de forma sequencial.

**Exemplo:**
````python

````

* Prós
  * O desenvolviento de pequenas soluções ou provas de conceito (POC) é rápido e de simples _leitura_ ;
  * Envolve pouco conhecimento técnico ou planejamento;
* Contras
  * As funções tendem a se tornar complexas e de difícil _leitura_, o que torna a manutenção difícil;
  * O reaproveitamento de código se torna inviável.  
  
* Ao final esta metodologia tende a gerar código **_pouco coeso e altamente acoplado_**.

### Desenvolvimento Orientado a Objetos
O desenvolvimento **_Orientado a Objetos_** consiste, como o nome sugere, em fazer uso do conceito de objetos para o desenvolvimento.

**Exemplo:**
````python

````

* Prós
  * O desenvolvimento se torna mais contextualizado, onde cada objeto representa uma entidade.
  A partir disso é possível _entender_ seu funcionamento sem conhecer o desenvolviemnto como um todo;
  * Orientação a objetos exige que desde o início o desenvolvimento seja planejado organizado, o que facilita a sua manutenção;
* Contras 
  * A orientação a objetos mal aplicada torna o código de difícil leitura e bastante complexo;
  * O desenvolvedor precisa conhecer a aplicação da metodologia para _ler_ o código, o que pode demandar um pouco mais de esforço.
  
* Ao final o uso de orientação a objetos leva a um código **_altamente coeso e com baixo acoplamento_**. 