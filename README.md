# Lab-Ransowmware-e-Keylogger
Laboratório prático simulando um ransomware e um keylogger simples.

> ⚠️ **OBS:**
> 
> Este repositório foi desenvolvido **exclusivamente para fins educacionais**, em ambiente controlado (máquina virtual isolada). Nenhum código aqui deve ser utilizado em máquinas pessoais ou redes sem autorização. O objetivo é compreender o comportamento dessas ameaças para **melhorar os sistemas de defesa**.

**Objetivos:**


Compreender o funcionamento prático de Ransomware e Keylogger;


Identificar como esses malwares exploram vulnerabilidades e brechas humanas;


Programar scripts simples em Python simulando ataques reais em ambiente controlado;


Refletir sobre estratégias de defesa e prevenção contra malwares;


**Estrutura:**
- `scripts/` — Scripts Python utilizados nas simulações.
- `images/` — Capturas de tela da execução e dos logs gerados.
  
## Módulos Simulados

### 1. Ransomware Simulado
- **O que faz:** Gera arquivos de teste, simula a criptografia e cria uma mensagem de "resgate".
- **Contramedida demonstrada:** Script de descriptografia para restaurar os arquivos, reforçando a importância de backups.

>**Passo a passo**
>
>
1- Escrevemos o código de criptografia


![Criptografia](images/criptografia.jpeg)


2- Criamos 2 arquivos de texto que desejamos criptografar. Nesse exemplo, utilizamos um para dados confidenciais e outro para senhas.


![Dados Confidenciais](images/dados_confidenciais.jpeg)

3- Executamos o código com **python (ou py) run .\nomedoarquivo.py**


![Execução do codigo](images/execucao_codigo.jpeg)

Ao executarmos o código, ele automaticamente cria o arquivo LEIAISSO.TXT, com instruções de resgate para a vítima.


4- Criamos o código de descriptografia

![Descriptografia](images/descriptografia.jpeg)

5- Rodamos o código com **python (ou py) run .\nomedoarquivo.py** e vemos os dados confidenciais e as senhas descriptografados.

![Rodar Descriptografia](images/rodar_descriptografia.jpeg)


### 2. Keylogger Simulado
- **O que faz:** Registra eventos de teclado em um arquivo de log local (simulação controlada), e envia para o e-mail desejado a cada 60 segundos.
- **Contramedida demonstrada:** O próprio antivírus da máquina precisou ser desligado para essa experiência, o que demonstra a importância de manter sempre os antivírus e firewalls atualizados para se prevenir contra este tipo de ataque.
