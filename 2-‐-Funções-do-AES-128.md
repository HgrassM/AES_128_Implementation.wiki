# **Funções de Criptografia**

O AES-128 é um algoritmo simétrico de criptografia de bloco que opera em blocos de 128 bits, e consiste em quatro operações principais que são aplicadas iterativamente em 10 rodadas. As operações são:
  
- **SubBytes**:
	Substituição não linear dos bytes do estado (um bloco de 4x4 bytes) usando uma tabela de substituição conhecida como S-Box.

- **ShiftRows**:
	Desloca as linhas do estado, garantindo a difusão na vertical.

- **MixColumns**:
	Operação de mistura nas colunas do estado, introduzindo difusão na horizontal.

- **AddRoundKey**:
	Cada byte do estado é combinado com um byte correspondente da chave de round usando a operação XOR.

 Essas quatro operações (SubBytes, ShiftRows, MixColumns e AddRoundKey) são aplicadas de forma iterativa em cada rodada, exceto na última rodada. O último round do AES é projetado de maneira diferente para otimizar a eficiência da descriptografia, simplificando o processo e economizando recursos computacionais. A operação MixColumns não é necessária no último round porque a difusão horizontal já foi alcançada nas rodadas anteriores, e sua omissão simplifica a implementação e acelera a descriptografia. Essas operações proporcionam confusão e difusão necessárias para garantir a segurança e a resistência do AES a ataques criptoanalíticos.

![all 4 steps](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/31534957-578a-4606-b106-2213e5ef340d)

## **SubBytes**

- A operação SubBytes é uma substituição não linear que ocorre em cada byte do estado usando uma tabela de substituição conhecida como S-Box. A S-Box é uma matriz 16x16 que mapeia cada byte de entrada para um byte de saída, proporcionando confusão não linear nos dados. A operação SubBytes é aplicada da seguinte maneira:

	- Cada byte no estado é substituído pelo valor correspondente na S-Box.
	- A S-Box é projetada para espalhar os bits de forma não linear, aumentando a resistência contra análises criptográficas.

- Essa etapa ajuda a garantir que pequenas mudanças nos dados de entrada causem grandes mudanças na saída, aumentando a segurança do algoritmo.

![sub bytes](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/0fc52d60-d729-4984-b759-af5198dd3f41)

## **ShiftRows**

- A operação ShiftRows é uma operação de permutação que desloca as linhas do estado. A ideia é garantir que cada byte do estado seja influenciado por bytes diferentes nas operações subsequentes. O deslocamento é realizado da seguinte maneira:

	- A primeira linha não é alterada.
	- A segunda linha é deslocada circularmente para a esquerda em uma posição.
	- A terceira linha é deslocada circularmente para a esquerda em duas posições.
	- A quarta linha é deslocada circularmente para a esquerda em três posições.

- Essa operação proporciona difusão vertical nos dados, garantindo que as mudanças em um byte afetem outros bytes em operações futuras.



![shift rows](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/19f241c6-5eea-4fff-b25f-9d74ef1ce2bc)

## **MixColumns**

- A operação MixColumns é uma transformação linear que ocorre nas colunas do estado. Ela é projetada para proporcionar difusão horizontal nos dados. Cada coluna é tratada como um polinômio de grau três sobre o corpo finito de dois elementos (GF(2^8)), e é multiplicada por uma matriz fixa.

	- Cada byte em uma coluna é multiplicado por um número fixo e, em seguida, somado aos resultados dos outros bytes da mesma coluna.
	- A multiplicação é realizada no corpo finito GF(2^8) usando uma técnica chamada "multiplicação na Galois Field".
	- A operação MixColumns fornece uma propriedade importante de difusão, garantindo que mudanças em um byte afetem vários bytes nas colunas subsequentes.



![mix columns](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/75e82f48-d98f-4699-830c-5fe86ae37f61)

## **AddRoundKye**

- A operação AddRoundKey é uma operação de chave que ocorre em cada rodada do AES. Ela consiste na operação de ou exclusivo (XOR) entre cada byte do estado e o byte correspondente da chave de round.

	- Cada byte do estado é combinado com o byte correspondente da subchave gerada a partir da chave principal.
	- Essa operação introduz a influência da chave na transformação, tornando a operação dependente da chave utilizada.

- O processo de adição da chave é bidirecional, ou seja, para descriptografar, você simplesmente executa novamente a operação AddRoundKey usando a chave de round apropriada.


![addroundkey](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/8eac0ddf-74e1-4612-ab6d-1aa1e6e36c2c)