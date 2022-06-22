## Instalação manual do projeto

### Consumidor

1. Clone esse repositório com o comando:<br/>
`git clone https://github.com/gustapinto/fatec_dsm_pi_terceiro_semestre.git`
2. Com o projeto clonado abra a pasta `consumidor/` no terminal
3. No terminal crie uma venv com o comando `python -m venv venv` e a ative a venv com os comandos:<br/>
3.1. Linux: `source venv/bin/activate`
4. Com a venv ativa instale os requesitos do projeto com o comando:<br/>`pip install -r requirements.txt`
5. Instale o MongoDB conforme as [instruções oficiais](https://www.mongodb.com/docs/manual/installation/)
6. Pronto! Agora basta executar o consumidor com o comando:<br/>`python main.py <connection string do mongo>`

### Site

1. Clone esse repositório com o comando:<br/>
`git clone https://github.com/gustapinto/fatec_dsm_pi_terceiro_semestre.git`
2. Com o projeto clonado abra a pasta `site/` no terminal
3. No terminal crie uma venv com o comando `python -m venv venv` e a ative a venv com os comandos:<br/>
3.1. Linux: `source venv/bin/activate`
4. Com a venv ativa instale os requesitos do projeto com o comando:<br/>`pip install -r requirements.txt`
5. Rode as *migrations* pendentes com o comando:<br/>
`python manage.py migrate`
6. Inicie o servidor de desenvolvimento Django com o comando:<br/>
`python manage.py runserver`
7. Pronto! Agora basta acessar a url `http://localhost:8000` em seu navegador

## Instalação com Docker

1. Clone esse repositório com o comando:<br/>
`git clone https://github.com/gustapinto/fatec_dsm_pi_terceiro_semestre.git`
2. Com o projeto clonado abra-o no terminal<br/>
3. Instale as dependências do projeto e inicie os dois serviços com o comando:<br/>
`docker-compose up --build`
