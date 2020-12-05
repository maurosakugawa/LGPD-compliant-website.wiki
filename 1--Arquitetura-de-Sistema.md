Este projeto é um POC (Proof of Concept), consiste em um website simples compatível com a LGPD (Lei Geral de Proteção de Dados).
É composto por dois contêineres Docker baseados na imagem oficial Postgres para criar dois bancos de dados e um contêiner para back-end baseado na imagem Python. 
Um banco de dados para armazenar os dados pseudonimizados dos clientes e outro separado para os dados pessoais com acesso restrito. 
As chaves aleatórias que foram utilizadas para criptografar os dados são guardadas no Secret Vault da Azure (Um segmento do Azure Key Vault) junto ao id do usuário na qual a chave criptográfica e os dados pertencem.  
<br>
<p align="center">
<img width="720px" alt="VsCode-Python-Flask" src="https://user-images.githubusercontent.com/35631672/100824160-67d6b480-3434-11eb-8d0e-0f37fd072bec.jpg">
</p>  
<br>

***

## Sobre a LGPD

Segundo a LGPD, para acessá-la clique [aqui](http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709.htm).
> **"** Art. 6º As atividades de tratamento de dados pessoais deverão observar a boa-fé e os seguintes princípios:

> IV - livre acesso: garantia, aos titulares, de consulta facilitada e gratuita sobre a forma e a duração do tratamento, bem como sobre a integralidade de seus dados pessoais;

> VII - segurança: utilização de medidas técnicas e administrativas aptas a proteger os dados pessoais de acessos não autorizados e de situações acidentais ou ilícitas de destruição, perda, alteração, comunicação ou difusão; **"**

> **"** Art. 12. Os dados anonimizados não serão considerados dados pessoais para os fins desta Lei, salvo quando o processo de anonimização ao qual foram submetidos for revertido, utilizando exclusivamente meios próprios, ou quando, com esforços razoáveis, puder ser revertido. **"**

Além do postulado acima, o capítulo III, sobre os direitos do titular dispõe sobre o direito de livre acesso, de correção e da portabilidade a qualquer tempo.

## Pseudonimização X Anonimização

**Pseudonimização**

Técnica de tratamento que disfarça um dado pessoal e o torna impossível de identificar o titular, essa técnica é reversível e permite visualizar os dados reais, tornando-se novamente um dados pessoal sensível. A utilização desse tratamento não torna esse dado a salvo da LGPD e em caso de vazamento dos dados pessoais submetidos a esse tratamento a empresa está sujeita a eventuais punições dessa lei.
<br>
<p align="center">
<img width="720px" alt="VsCode-Python-Flask" src="https://github.com/maurosakugawa/imagens/blob/main/Pseudonimização.png">
</p>  
<br>

**Anonimização**

Técnica de tratamento que disfarça um dado pessoal e o torna impossível de identificar o titular, essa técnica é aplicada de modo a ser irreversível.
Segundo a LGPD o dado anonimizado é aquele que identificava uma pessoa, mas que após aplicação de técnicas de tratamento perderam a capacidade de identificar o seu titular, a LGPD não se aplica a um dado anonimizado. Porém só se considera como anonimizado se não houver como reverter a anonimização. Se houver como reverter e descobrir o titular dos dados ficará caracterizado como pseudonimização e estará sujeito à LGPD, há ressalvas dentro da lei quanto ao esforço necessário para essa reversão.

**Por que Pseudonimizar**

Com base no acima disposto vale lembrar que os dados comportamentais dos usuários do sistema e clientes, por exemplo, suas decisões de compra, suas preferências, suas formas preferidas de pagamento e outros dados captados são muito importantes para decisões de marketing, de formação de estoques, de planejamentos futuros. A importância de não perder essas informações é grande, a anonimização seria mais segura para a empresa, mas com a anonimização não seria possível identificar o cliente que efetuou a compra, se ele está ou não em débito com a empresa, se ele possui ou não o direito de arrependimento da compra, se o produto possui ou não garantia.  

Motivos da escolha da anonimização:
* Com a pseudonimização é possível reverter o processo e identificar o cliente e suas condições junto à empresa, informações vitais que a empresa precisa manter. 
* A LGPD obriga a empresa de demonstrar a pedidos do titular todos os dados mantidos a seu respeito pela empresa e proíbe a exclusão desses dados sem a prévia autorização do titular, seria impossível à empresa cumprir com essas obrigações anonimizando os dados pessoais desse titular.

