## Resumo

A arquitetura do sistema se baseia em um conjunto de dois serviços que atuam como EtLT:
- Consumidor: o serviço que extrai dados da [API Jikan](https://jikan.moe/), os trata e perpetua em um banco de dados [Mongo DB](https://www.mongodb.com/);
- Anitrends: o site da aplicação, que gera gráficos e informações tratadas à partir dos dados presentes no banco de dados MongoDB;

## Representação

![Arquitetura](https://github.com/gustapinto/fatec_dsm_pi_terceiro_semestre/blob/main/entregas/imagens/arquitetura_de_m%C3%B3dulos_e_servi%C3%A7os.png)
