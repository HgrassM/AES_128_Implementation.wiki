# **Implementação do Algoritmo AES-128 em Rust**

- Este projeto tem como objetivo implementar o algoritmo de criptografia avançado (AES) com uma chave de tamanho 128 bits. Esta implementação visa garantir a segurança de dados sensíveis dos usuários para armazenamento.

- Criptografia é uma prática que visa proteger dados sensíveis por meio da aplicação de algoritmos matemáticos. O método AES é um desses algoritmos, e é muito conhecido por sua eficiência e robustez na proteção de informações, sendo utilizada em grandes empresas de tecnologia como a Google, Microsoft, Amazon e etc. Provando assim a sua eficiência no cenário mundial de segurança.

- O algoritmo AES-128 produz uma cifra de bloco, ou seja, ele utiliza uma chave de 16 bytes (128 bits) para criptografar um bloco de 16 bytes (128 bits) de memória. Assim, para um arquivo ser criptografado, seus dados devem ser extraídos e divididos em vários blocos de 16 bytes (128 bits) para serem criptografados e posteriormente unidos em um arquivo que compõe os dados criptografados.

# **Por que Rust?**

- Rust foi a linguagem de programação escolhida para a realização desse projeto, pois apresenta segurança de memória devido aos os conceitos conhecidos como "Ownership" e "Borrowing", usados na implementação dessa linguagem. Dessa forma, o programa desenvolvido nesse projeto se torna menos vulnerável à ataques que tentem explorar pontos fracos em seu código para contornar a criptografia. 

- O algoritmo em questão realiza o processo criptográfico utilizando um pequeno conjunto de funções em vários passos iterativos. Com isso, a linguagem Rust facilita o desenvolvimento do programa ao permitir a criação de módulos, que são subprogramas que podem ser importados para outros programas de uma maneira simples e conveniente. Assim, a implementação das funções e dos passos iterativos em questão podem ser implementadas em módulos e incorporadas ao programa principal, onde é realizado o processo de criptografia.

- O sistema de tipos da linguagem Rust permite especificar o tamanho do bloco de memória de uma variável de tipo numérica ao ser definida. Dessa forma, o programador possui uma enorme facilidade em trabalhar com dados brutos durante a elaboração de um programa em Rust, pois pode organizá-los em variáveis ou estruturas de dados da maneira que achar mais conveniente.

