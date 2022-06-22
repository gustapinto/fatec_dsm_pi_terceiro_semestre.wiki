## Motivos da escolha do banco de dados MongoDB

O MongoDB foi escolhido como o banco de dados para perpetuação dos dados ingeridos
da API Jikan por conta do mesmo utilizar um modelo de dados baseado em documentos
BSON, o que simplifica a inserção dos dados, já que a API os retorna em formato JSON,
também permitindo uma fácil replicação de instancias, escalonamento e gestão de
múltiplos modelos de dados, pois o projeto consome vários endpoints, com cada
retornando uma estrutura diferente de documento.

Esses fatores combinados com um escalonamento simples permitem que o projeto
Anitrends possa no futuro se expandir para consumir mais informações e APIs sem que a
performance de leitura do banco seja afetada, o que é crucial, já que utilizaremos esses
dados para gerar gráficos e inteligência, outro fator de suma importância para a escolha
do MongoDB foi seu client para Python, que torna a interação com o banco simples e
eficiente