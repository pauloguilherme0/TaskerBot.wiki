A DisCloud é uma plataforma de hospedagem gratuita para bots do Discord. Aqui estão as etapas para hospedar seu bot na DisCloud:

1. Vá para o site da DisCloud.
2. Clique em "Login" e faça login com sua conta do Discord.
3. Clique em "Enviar um bot" no menu à esquerda.
4. Selecione o bot que você deseja hospedar.
5. Carregue os arquivos do seu bot. Certifique-se de incluir o arquivo `discloud.config` e `requirements.txt`.
6. Clique em "Enviar".

Seu bot agora deve estar ativo na DisCloud!

## Arquivo discloud.config

O arquivo `discloud.config` é usado para configurar seu bot na DisCloud. Aqui está um exemplo de como este arquivo pode ser configurado para este projeto:

```plaintext
NAME=SeuNomeDoBot
AVATAR=SeuURLDoAvatar
TYPE=bot
MAIN=SeuArquivoPrincipal.py
RAM=100
AUTORESTART=true
VERSION=latest
APT=python3-pip
```

## Arquivo requirements.txt

O arquivo requirements.txt lista todas as bibliotecas Python que o seu projeto precisa. Aqui está um exemplo de como este arquivo pode ser configurado para este projeto:

1. Abra o Prompt de Comando do Windows. Você pode fazer isso pressionando a tecla `Win` + `R`, digitando `cmd` e pressionando `Enter`.
2. Navegue até o diretório do seu projeto usando o comando `cd`. Por exemplo: `cd C:\caminho\para\o\seu\projeto`.
3. Certifique-se de que o ambiente virtual do seu projeto está ativado. Se não estiver, você pode ativá-lo com o comando: `.\env\Scripts\activate`
4. Agora, você pode gerar o arquivo `requirements.txt` executando o seguinte comando: `pip freeze > requirements.txt`.

Este comando cria um novo arquivo chamado `requirements.txt` no diretório atual e preenche-o com uma lista de todas as bibliotecas Python instaladas no ambiente virtual, juntamente com suas versões.
