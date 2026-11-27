# projeto-formulario-django  

## Como executar o projeto no GitHub Codespaces

1. Crie um novo Codespace a partir do repositório.
2. Abra o terminal.
3. Acesse a pasta do projeto:

```bash
cd meu_projeto
```

4. Instale as dependências:

```bash
pip install django
```

5. Execute as migrações:

```bash
python manage.py migrate
```

6. Inicie o servidor:

```bash
python manage.py runserver
```

7. Na aba **Ports**, encaminhe a porta **8000** e clique em **Open in Browser**.

8. Acesse o formulário e realize os testes.
Uma nova aba será aberta. Por padrão, ela tentará acessar a página inicial.
Adicione /inserir/ ao final da URL na barra de endereços para abrir o formulário (ex.: https://github.dev/inserir/).

> Observação: como o Codespace é recriado a cada sessão, pode ser necessário reinstalar as dependências antes de executar o projeto.
