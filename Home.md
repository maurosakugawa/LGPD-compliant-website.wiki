Welcome to the LGPD-compliant-website wiki!
## 🗒️ Sobre o projeto<a name="top"></a>

1. [Objetivos](#objetivos)
2. [Abordagem](#abordagem)
3. [Processo de Desenvolvimento](#desenvolvimento)
4. [Fontes](#fontes)
5. [Licença](#license)
 
## :dart: Objetivos<a name="objetivos"></a>

Projeto designado à matéria de Segurança da Informação, lecionada pelo professor Eduardo Sakaue, trouxe consigo o desafio de implementar uma solução para tópicos abordados na Lei Geral de Proteção de Dados (LGPD).

A Lei Geral de proteção de Dados, de caráter Multidisciplinar e extraterritorial, é a legislação que regula a coleta, armazenamento, tratamento e compartilhamento de dados pessoais, impondo um padrão mais elevado de proteção e penalidades significativas para o não cumprimento da norma. Ela é um marco legal de grande impacto, englobando instituições públicas e privadas.

Essa lei surge com a finalidade de proteger direitos fundamentais como:

- Privacidade;
- Autodeterminação informativa;
- Liberdade de expressão, de informação, de comunicação e de opinião;
- Inviolabilidade da intimidade da honra e da imagem;
- Desenvolvimento econômico, tecnológico e a inovação;
- A livre iniciativa, a livre concorrência e a defesa do consumidor;
- Direitos humanos: o livre desenvolvimento da personalidade, dignidade e o exercício da cidadania pelas pessoas naturais.

## :mag: Abordagem<a name="abordagem"></a>

> Estudo de caso sobre Anonimização de Dados sensíveis dos clientes da Dell Store usando [PostgreSQL](https://www.postgresql.org/) 

- Seguindo um conceito para maior segurança dos dados, nesse projeto foi feito uma pseudonimização na base de dados, que consiste em separar dados sensíveis do cliente dos dados de estatísticas para a empresa, armazenando-os em bancos diferentes resultando em mais segurança na base de dados dos clientes, pois o mesmo conta com criptografia AES.

- Com isso e possível acessar e alterar dados estatísticos sem a necessidade de violar a privacidade dos clientes. 

- Pensando também na exclusão dos dados de um cliente, realizamos uma anonimização, facilitando essa requisição. Quando o mesmo a solicita, desvinculamos ou eliminamos dados que possam identificar um titular desses dados.



## :gear: Processo de Desenvolvimento<a name="desenvolvimento"></a>

Como framework de desenvolvimento dessa aplicação foi aplicada o Scrum - Metodologia Ágil de Desenvolvimento de softwares, e as entregas desse projeto foram divididas em sprints, e para controle dessas, foram utilizados ferramentas como o Nosso [Board no Trello](https://trello.com/b/PyOFWkYC/si) e também nossa Planilha de [BurnDown](https://docs.google.com/spreadsheets/d/1tDluxMUywgS5cD-ZQRGEMXdzJRsSD_wp/edit#gid=699714556). Para as nossas Sprints foi acordado entre os membros do grupo que cada um ponto significaria 1 hora de trabalho do grupo e cada sprint teria dias trabalhados, três para cada semana, cada dia com duração de duas horas. Essas métricas podem variar conforme a disponibilidade de tempo de cada membro.

## :anchor: Fontes<a name="fontes"></a>

- [Banco de dados Dell Store](https://linux.dell.com/dvdstore/) utilizado para anonimização.

## :lock: Licença<a name="license"></a>

Consulte o arquivo [LICENSE](LICENSE) para obter os direitos e limitações da licença (FATEC).


#### :top: [Voltar ao topo](#top)
