# Projeto CPU 8 Bits

Projeto desenvolvido como requisito de avaliação para a disciplina do Prof. Rodrigo Nicola. O objetivo deste trabalho foi projetar e implementar, do zero, uma arquitetura de CPU de 8 bits num simulador lógico, com endereçamento por operandos sequenciais e um sistema multiciclo.

---

## O que é esta CPU?

Trata-se de uma Unidade Central de Processamento simplificada, capaz de ler códigos de uma memória ROM, gerenciar corretamente os ciclos de clock para separar a busca de instruções da execução de operações matemáticas, e salvar os resultados numa memória RAM. 

A arquitetura foi rigorosamente dividida em três partes principais para o seu funcionamento:

### 1. Sistema de Memória (O Armazenamento)
Responsável por guardar o código, os dados e os resultados temporários:
* **ROM (Memória de Programa):** Armazena as nossas instruções e os operandos. O código é lido de forma sequencial (estilo pilha), onde o operando fica na linha imediatamente seguinte à sua instrução.
* **RAM (Memória de Dados):** Funciona como a memória de longo prazo da máquina. Ela grava os resultados das operações matemáticas de forma controlada (apenas quando recebe ordem explícita da instrução).
* **Registradores (AC e MQ):** São as memórias de curtíssimo prazo embutidas no bloco matemático, responsáveis por segurar os números durante e logo após os cálculos.

### 2. Circuito de Controle (O "Cérebro" da Máquina)
Responsável por orquestrar o tempo e garantir que os dados fluem sem colisões:
* **Gerenciador de Fases (Flip-Flop T):** Atua como o maestro do relógio, dividindo o processamento em duas fases:
  * **Fase 0 (Busca):** Onde a CPU apenas lê a ordem (Instrução) da ROM.
  * **Fase 1 (Execução):** Onde o PC avança e a máquina lê o número (Operando) e faz a conta.
* **Program Counter (PC):** O contador que aponta qual é a linha atual da ROM que deve ser lida.
* **Decodificador (Splitter):** Separa os 8 bits da instrução. Ele envia os bits `0 a 2` como comando para a ALU, e usa o bit `3` como *Write Enable* (a *flag* que diz à RAM se ela deve ou não guardar o resultado final).

### 3. Unidade Lógica e Aritmética (ALU)
É o núcleo de execução matemática do processador. Ela executa 6 operações mapeadas pelos códigos de 3 bits:
* `0` = Shift Right (Deslocamento à Direita)
* `1` = Shift Left (Deslocamento à Esquerda)
* `2` = Divisão
* `3` = Multiplicação
* `4` = Soma
* `5` = Subtração

**Tratamento Especial de Registradores (AC e MQ):**
Para cumprir o padrão de qualidade da arquitetura, a ALU foi desenvolvida para tratar divisões e multiplicações usando múltiplos registradores:
* **Na Multiplicação:** A resposta gera até 16 bits. Os 8 bits menos significativos (LSB) ficam armazenados no **AC**, e os 8 bits mais significativos (MSB) vão para o **MQ**.
* **Na Divisão:** O Resto da divisão é direcionado para o **AC**, enquanto o Quociente exato vai para o **MQ**. Nas demais operações, o resultado é mantido integralmente no AC.

---

## Demonstração Prática e Explicação

Para ver a máquina a funcionar na prática, com o teste de mesa rodando instrução por instrução e a explicação detalhada de cada bloco e do ciclo Busca/Execução, assista ao vídeo de apresentação do projeto.

### Clique Aqui para assistir ao vídeo no YouTube[https://youtu.be/q9ARAx8xTaE?si=vtkOjq-PaGN5cCip]