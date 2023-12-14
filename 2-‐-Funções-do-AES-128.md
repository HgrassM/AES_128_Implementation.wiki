## **Funções responsáveis pelo processo de criptografia**

O AES-128 é um algoritmo simétrico de criptografia de bloco que opera em blocos de 128 bits, e consiste em quatro operações principais que são aplicadas iterativamente em 10 rodadas. As operações são:
  
- SubBytes:
	Substituição não linear dos bytes do estado (um bloco de 4x4 bytes) usando uma tabela de substituição conhecida como S-Box.

- ShiftRows:
	Desloca as linhas do estado, garantindo a difusão na vertical.

- MixColumns:
	Operação de mistura nas colunas do estado, introduzindo difusão na horizontal.

- AddRoundKey:
	Cada byte do estado é combinado com um byte correspondente da chave de round usando a operação XOR.

![all 4 steps](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/31534957-578a-4606-b106-2213e5ef340d)