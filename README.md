# Java-Classe-Abstrata-1

Projeto acadêmico em Java que demonstra **classe abstrata**, **herança** e **polimorfismo** usando animais como exemplo.

## Conceitos aplicados

- **Classe abstrata:** `Animal` define o que todo animal tem e não pode ser instanciada diretamente
- **Método abstrato:** `emitirSom()` é declarado em `Animal` e implementado em cada subclasse
- **Herança:** `Cachorro` e `Gato` estendem `Animal` e usam o construtor dela com `super`
- **Polimorfismo:** variáveis do tipo `Animal` executam o comportamento do objeto real

## Estrutura

```
src/uscs/
├── Animal.java        # Classe abstrata com nome e idade
├── Cachorro.java      # Subclasse que late
├── Gato.java          # Subclasse que mia
└── TesteAnimal.java   # Classe principal (main)
```

## Como executar

**Pelo NetBeans:** abra a pasta do projeto em *File > Open Project*, clique com o botão direito em `TesteAnimal.java` e escolha *Run File*.

**Pelo terminal** (com o JDK instalado), na pasta do projeto:

```bash
javac -encoding UTF-8 -d out src/uscs/*.java
java -cp out uscs.TesteAnimal
```

## Saída

```
O Cachorro Rexestá latindo!!!
O Gato Whiskersestá miando!!!
```

## Autor

[Kakaszz](https://github.com/Kakaszz)