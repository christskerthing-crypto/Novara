# NOVARA Global Group

Protótipo web do ecossistema **Novara**: um site de apresentação do grupo, um diretório de empresas por unidade
(Business, Life, Mobili, Talent, Property e Logistics) e uma área onde cada empresa cria conta, preenche o perfil e publica fotos.
Os perfis e as fotos só ficam públicos depois de aprovados por um administrador.

> Estado: protótipo para validação. Origem angolana, ambição global.

## Funcionalidades
- Páginas do grupo e de cada unidade, em azul-marinho e dourado, em português (com botão EN/PT na página inicial).
- Diretório de empresas com pesquisa e categorias por unidade.
- Contas de empresa (email e palavra-passe): **uma empresa pertence a uma só unidade**, escolhida no registo.
- Perfil da empresa com campos próprios de cada unidade e galeria de fotos (JPG, PNG ou WebP, até 5 MB, máx. 12).
- Painel de administração para aprovar, recusar ou suspender perfis e fotos, e ler pedidos e mensagens.
- Formulários de interesse, talento, parceiros e mensagens a empresas, guardados na base de dados.

## Tecnologias
HTML, CSS e JavaScript no front-end · PHP 7.4+ (PDO) no servidor · MySQL/MariaDB · XAMPP para desenvolvimento local.

## Estrutura
```
index.php                 página inicial do grupo
business.html, life.html, mobili.html, talent.html, property.html, logistics.html
conta.html                entrar / registar empresa
painel.html               painel da empresa (perfil e fotos)
empresa.html              perfil público de uma empresa
admin.html                moderação
api/                      endpoints PHP (auth, company, photos, search, admin, contactos)
js/ css/                  front-end
uploads/companies/        fotos (não versionadas)
schema.sql                estrutura da base de dados
check.php, create-admin.php   ferramentas de instalação (apagar depois de usar)
```

## Instalação local (XAMPP)
1. Copie a pasta do projeto para `C:\xampp\htdocs\novara`.
2. Inicie o **Apache** e o **MySQL** no XAMPP.
3. No phpMyAdmin, separador **Importar** (sem nenhuma base selecionada), importe `schema.sql`.
4. No `php.ini` do XAMPP, confirme `extension=gd` ativa (sem `;`) e reinicie o Apache. É a extensão que processa as fotos.
5. Abra `http://localhost/novara/check.php` e confirme que tudo aparece com ✔.
6. Abra `http://localhost/novara/create-admin.php` e crie o administrador.
7. **Apague `check.php` e `create-admin.php`.** Abra `http://localhost/novara/`.

## Configuração da base de dados
Por defeito usa `root` sem palavra-passe, apenas para testes locais. Para outro ambiente, copie
`api/config.local.php.example` para `api/config.local.php` e preencha os seus dados.
Esse ficheiro está no `.gitignore` e não deve ser publicado.

## Segurança
- Consultas com PDO e parâmetros, palavras-passe com `password_hash`, sessões com cookie `HttpOnly`, proteção CSRF e limite de tentativas de login.
- As fotos são reconvertidas para JPG no servidor e a pasta `uploads/` só serve imagens `.jpg`, nunca executa código.
- Antes de pôr online: use HTTPS, crie um utilizador MySQL só para o site, apague `check.php` e `create-admin.php`, faça cópias de segurança
  regulares e cumpra a lei de proteção de dados do seu país (emails e contactos são dados pessoais).

## Ainda não existe
Confirmação de email, recuperação automática de palavra-passe, pagamentos e contas por unidade com regras próprias de verificação.

## Licença
A definir pelo autor.
