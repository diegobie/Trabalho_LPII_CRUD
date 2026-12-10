<div align="center">

# Sistema de Gestão de Pessoas

### CRUD desktop em Java com Swing, hierarquia de classes e persistência em CSV

![Java](https://img.shields.io/badge/Java-25_LTS-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Interface-Swing-4B8BBE?style=for-the-badge)
![CSV](https://img.shields.io/badge/Persistência-CSV-2E7D32?style=for-the-badge)
![POO](https://img.shields.io/badge/Paradigma-POO-8E24AA?style=for-the-badge)

**CEFET-MG · Campus Contagem**
Trabalho da disciplina de *Linguagens e Técnicas de Programação II (LP2)*

</div>

---

## Sobre o projeto

Aplicação **desktop** que gerencia o cadastro de pessoas de uma instituição de ensino, lendo e gravando os dados diretamente no arquivo `pessoal.csv`. Toda a interação acontece por **interface gráfica**, sem precisar usar o terminal.

O sistema permite **cadastrar, visualizar, modificar e remover** registros (as quatro operações do CRUD), aplicando conceitos de **programação orientada a objetos**: herança, polimorfismo, encapsulamento e separação em pacotes.

## Funcionalidades

| Operação | O que faz |
|---|---|
|  **Create** | Cadastra uma nova pessoa. Os campos *turma* e *setor* aparecem conforme o cargo escolhido |
|  **Read** | Exibe todos os registros em uma tabela |
|  **Update** | Busca por matrícula e edita os dados (a matrícula não pode ser alterada) |
|  **Delete** | Remove um registro pela matrícula |

**Validações e avisos ao usuário:**

-  Campos obrigatórios não preenchidos
-  E-mail sem `@`
-  Matrícula duplicada
-  Matrícula não encontrada (ao modificar ou deletar)
-  Mensagens de confirmação de sucesso

## Modelo de dados

Existem três tipos de pessoa, e **a matrícula é o identificador único** de cada uma.

```
                    ┌─────────────────────────┐
                    │         Pessoa          │
                    │ matrícula · nome        │
                    │ email · senha · cargo   │
                    └────────────┬────────────┘
             ┌───────────────────┼───────────────────┐
             ▼                   ▼                   ▼
      ┌─────────────┐     ┌─────────────┐     ┌──────────────┐
      │    Aluno    │     │   Docente   │     │ Funcionario  │
      │   + turma   │     │             │     │   + setor    │
      │ (Discente)  │     │ (Docente)   │     │   (Geral)    │
      └─────────────┘     └─────────────┘     └──────────────┘
```

Cada classe sobrescreve `toString()` para gerar **exatamente a linha correspondente do CSV**, o que simplifica a gravação no arquivo (polimorfismo).

### Formato do `pessoal.csv`

Separador `;` e cabeçalho na primeira linha:

```csv
matrícula;nome;email;senha;cargo;turma;setor
13432;Rica Ashwood;rashwood0@unc.edu;Dm7f8sKVFd;Geral;;Secretaria
```

O arquivo acompanha o projeto com **102 registros de exemplo**, divididos igualmente entre Discente, Docente e Geral (34 de cada).

## Estrutura do projeto

```
Trabalho_LPII_CRUD/
├── 📁 crud/
│   ├── Crud.java          # Lê e escreve no arquivo pessoal.csv
│   └── Dados.java         # Mantém os dados em memória e faz a ponte entre telas e arquivo
├── 📁 execucao/
│   └── Main.java          # Ponto de entrada: carrega o CSV e abre a tela inicial
├── 📁 model/
│   ├── Pessoa.java        # Classe base
│   ├── Aluno.java         # Pessoa + turma
│   ├── Docente.java       # Pessoa
│   └── Funcionario.java   # Pessoa + setor
├── 📁 view/
│   ├── telaInicial.java   # Menu principal
│   ├── TelaCadastro.java  # Formulário de cadastro
│   ├── TelaVisualizar.java# Tabela com todos os registros
│   ├── TelaModificar.java # Busca e edição
│   └── TelaDeletar.java   # Remoção por matrícula
├── 📁 lib/                # Bibliotecas .jar
├── pessoal.csv            # Base de dados
└── README.pdf             # Relatório completo do trabalho
```

## Como executar

### Pré-requisitos

- **JDK 25** (ou superior) instalado

### Compilando e rodando pelo terminal

Execute os comandos **a partir da raiz do projeto**, pois o programa procura o `pessoal.csv` na pasta atual.

**Linux / macOS**

```bash
javac -d out -cp "lib/*" crud/*.java model/*.java view/*.java execucao/*.java
java -cp "out:lib/*" execucao.Main
```

**Windows**

```bat
javac -d out -cp "lib/*" crud\*.java model\*.java view\*.java execucao\*.java
java -cp "out;lib/*" execucao.Main
```

### Pela IDE

Importe a pasta como projeto Java (VS Code, IntelliJ, NetBeans ou Eclipse), adicione os `.jar` de `lib/` ao classpath e execute a classe `execucao.Main`.

## Tecnologias

- **Java 25 (LTS)**
- **Swing / AWT** para a interface gráfica
- **Leitura e escrita de arquivos** com `java.io` e `Scanner`
- Pasta `lib/` com bibliotecas auxiliares (JUnit, WebLaF, XStream, SLF4J, entre outras)


## Autores

| Nome |
|---|
| **Diego Bié Bernardes** |
| **Luísa Dutra Silva** |
| **Sophia Paula Viana de Oliveira** |

## 📄 Documentação

O relatório completo, com diagramas de classes, avaliação dos requisitos funcionais e não funcionais e prints de todas as telas, está no arquivo [`README.pdf`](README.pdf).


---

<div align="center">

</div>
