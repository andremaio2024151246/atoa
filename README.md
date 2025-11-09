# Simulador de Elevadores em Prédio Virtual

## 3.11. Descrição das Estruturas de Dados e Interfaces Públicas

A implementação inicial do simulador contém o modelo lógico básico, composto pelas classes `Building`, `Elevator`, `Floor` e `Person`.  
Esta estrutura representa a base da simulação, sem ainda incluir interface gráfica nem lógica de simulação temporal.

### Classe `Building`
Representa o edifício que contém os pisos e os elevadores.
- **Atributos principais:**
  - `ArrayList<Elevator> elevators` — lista dos elevadores existentes no edifício;
  - `ArrayList<Floor> floors` — lista dos pisos.
- **Métodos públicos:**
  - `getElevators()` — devolve a lista de elevadores;
  - `getFloors()` — devolve a lista de pisos;
  - Construtor `Building()` — inicializa as listas.

---

### Classe `Elevator`
Modela o comportamento e o estado de um elevador.
- **Enum interno:** `state { up, down, waiting, doorsClosing, doorsOpen }`
- **Atributos principais:**
  - `ArrayList<Person> passengers` — lista de passageiros atualmente dentro do elevador;
  - `int currentFloor` — piso atual do elevador;
  - `state currentState` — estado atual do elevador;
  - `int capacity` — capacidade máxima do elevador.
- **Métodos públicos:**
  - `getCurrentFloor()`, `setCurrentFloor(int)` — obtém/define o piso atual;
  - `getCurrentState()`, `setCurrentState(state)` — obtém/define o estado atual;
  - `getPassengers()` — devolve a lista de passageiros;
  - `getCapacity()`, `setCapacity(int)` — obtém/define a capacidade máxima;
  - `addPassenger(Person)` — adiciona um passageiro;
  - `removePassenger(Person)` — remove um passageiro.

---

### Classe `Floor`
Representa um piso do edifício.
- **Atributos principais:**
  - `int floorNumber` — número do piso.
- **Métodos públicos:**
  - `getFloorNumber()`, `setFloorNumber(int)` — obtém/define o número do piso.
- **Observação:** nesta fase ainda não contém a fila de espera de passageiros.

---

### Classe `Person`
Representa um passageiro com um piso de origem e um piso de destino.
- **Enum interno:** `ageGroup { idoso, crianca, adulo }`  
  *(Nota: deverá ser corrigido futuramente para “adulto”)*
- **Atributos principais:**
  - `ageGroup currentAgeGroup` — grupo etário (determina a prioridade de embarque);
  - `int initialFloor` — piso de origem;
  - `int desiredFloor` — piso de destino.
- **Métodos públicos:**
  - `getDesiredFloor()`, `setDesiredFloor(int)` — obtém/define o piso de destino;
  - `getInitialFloor()`, `setInitialFloor(int)` — obtém/define o piso de origem.
- **Construtores:**
  - `Person(ageGroup)` — cria um passageiro de um determinado grupo etário;
  - `Person(int, int, ageGroup)` — cria um passageiro com piso de origem e destino definidos.

---

### Classe `MainConsole`
Classe principal para executar o programa em modo consola.
- **Método principal:** `public static void main(String[] args)` — ponto de entrada do simulador (atualmente imprime *“Hello world!”*).

---

### Classe `MainJavaFX`
Classe base da aplicação gráfica (JavaFX).  
Atualmente contém apenas um protótipo simples que exibe *“Hello world!”* numa janela.

---

## 3.2. Diagrama UML de Classes

```mermaid
classDiagram
    class Building {
        - ArrayList<Elevator> elevators
        - ArrayList<Floor> floors
        + getElevators()
        + getFloors()
        + Building()
    }

    class Elevator {
        - ArrayList<Person> passengers
        - int currentFloor
        - state currentState
        - int capacity
        + getCurrentFloor()
        + setCurrentFloor(int)
        + getCurrentState()
        + setCurrentState(state)
        + getPassengers()
        + getCapacity()
        + setCapacity(int)
        + addPassenger(Person)
        + removePassenger(Person)
    }

    class Floor {
        - int floorNumber
        + getFloorNumber()
        + setFloorNumber(int)
    }

    class Person {
        - int initialFloor
        - int desiredFloor
        - ageGroup currentAgeGroup
        + getDesiredFloor()
        + setDesiredFloor(int)
        + getInitialFloor()
        + setInitialFloor(int)
    }

    Building --> Elevator
    Building --> Floor
    Elevator --> Person
```


## 3.3. Instruções para Compilar e Executar em Modo Consola

### Compilação
```bash
mvn clean compile
```

### Execução (modo consola)
```bash
mvn exec:java -Dexec.mainClass="pt.ests.pa.MainConsole"
```

### Execução (modo gráfico - JavaFX)
```bash
mvn exec:java -Dexec.mainClass="pt.ests.pa.MainJavaFX"
```

### Testes (quando aplicável)
```bash
mvn test
```

---

## 3.4. Resumo do Trabalho Efetuado

Nesta primeira fase (**Milestone**), foi desenvolvida a estrutura base do simulador:

- Criação das classes principais do modelo (`Building`, `Elevator`, `Floor`, `Person`);
- Implementação de atributos e métodos fundamentais para representar o estado do sistema;
- Enumeração de estados do elevador e grupos etários dos passageiros;
- Estrutura inicial de execução em **modo consola** e **JavaFX** (ainda sem lógica de simulação);
- Configuração do projeto Maven e organização em pacotes segundo a convenção `pt.ests.pa`.

Os testes unitários nesta fase validam a correta criação e acesso a objetos (`Elevator`, `Person`, `Floor`) e a consistência das coleções de `Building`.



## 4. Mockup da Interface Gráfica


![Mockup da Interface Gráfica](mockup_da_interface_grafica.png)

### 🏗️ Estrutura Geral

A interface é composta por dois painéis principais:

1. **Painel dos Pisos (à esquerda)**  
   - Mostra todos os pisos do edifício (neste exemplo, 4 pisos — Piso 0 a Piso 3).  
   - Em cada piso são indicados:
     - O número de **idosos**, **crianças** e **adultos** que aguardam o elevador.  
     - Um pequeno espaço reservado para o botão de chamada.  
   - Esta secção é gerada dinamicamente de acordo com o número de pisos definido no arranque da simulação.

2. **Painel dos Elevadores (à direita)**  
   - Exibe os elevadores existentes no edifício (neste caso, 2).  
   - Cada elevador apresenta:
     - O **piso atual** (número grande no centro).  
     - O **sentido de movimento** (seta para cima/baixo).  
     - O número de **passageiros a bordo**, discriminado por tipo:
       - `Idosos: X`
       - `Crianças: Y`
       - `Adultos: Z`  
   

