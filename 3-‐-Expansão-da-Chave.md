# Funções de Expansão
- O processo de expansão da chave de 16 bytes é realizado por quatro funções em 44 passos iterativos. 
- Ao fim de cada passo, a chave expandida terá 4 bytes adicionados à sua estrutura.  
- Ao fim do processo, a chave expandida terá o tamanho de 176 bytes.

- As funções são:
  1. **RotWord**
  2. **SubWord**
  3. **Rcon**
  4. **KeyOffset**
  5. **ExpKeyOffset**

- Esse processo é necessário para garantir o funcionamento da função "AddRoundKey" do processo de criptografia do AES-128, onde partes da chave expandida são utilizadas a cada rodada.

## **RotWord**

- Essa função recebe 4 bytes de dados e faz uma operação de "shift right" circular. Ou seja, os bytes serão movidos para a direita na "palavra" de 4 bytes. Porém, ao passar o limite da parte direita da "palavra", os bytes voltam para o limite da parte esquerda da "palavra". Por fim, essa operação é realizada três vezes. 

## **SubWord**

- Essa função realiza a mesma operação que a função "SubBytes" do processo de criptografia do AES 128. Entretanto, a função "SubWord" aplica ela em apenas 4 bytes de dados.

![sub bytes](https://github.com/HgrassM/AES_128_Implementation/assets/102628611/0fc52d60-d729-4984-b759-af5198dd3f41)

## **Rcon**
- Essa função recebe um número inteiro e o utiliza para calcular uma expressão aritmética. O resultado dessa expressão gera um número, que é utilizado para determinar o valor de retorno da função. 
   - A expressão aritmética possui a seguinte composição: `(integer/4))-1`
   - O resultado da expressão determina o valor de retorno em base hexadecimal da função usando o seguinte modelo:
       `0 => 01,
        1 => 02,
        2 => 04,
        3 => 08,
        4 => 10,
        5 => 20,
        6 => 40,
        7 => 80,
        8 => 1B,
        9 => 36,
        10 => 6C,
        11 => D8,
        12 => AB,
        13 => 4D,
        14 => 9A `

## **KeyOffset**
- Essa função recebe a chave primária de 16 bytes que será expandida e um número de "offset". Com isso, ela retorna 4 bytes da chave com base na posição dos dados a partir desse offset.

## **ExpKeyOffset**
- Essa função recebe a chave expandida e um número de "offset". Com isso, ela retorna 4 bytes da chave com base na posição dos dados a partir desse offset.