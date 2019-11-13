# Como rodar o projeto
## Clonar o projeto do github
~~~bash
git clone https://github.com/thiagoxra/ES4A4-COMPARE-X.git
cd ES4A4-COMPARE-X.git
~~~
## Caso você esteja no pc da faculdade 
Crie um arquivo na raiz chamado: **gradle.properties** com o conteúdo:
~~~java
systemProp.http.proxyHost=10.100.2.253
systemProp.http.proxyPort=3128
systemProp.http.nonProxyHosts=localhost|127.0.0.1|10.10.1.*
systemProp.https.proxyHost=10.100.2.253
systemProp.https.proxyPort=3128
systemProp.https.nonProxyHosts=localhost|127.0.0.1|10.10.1.*
systemProp.file.encoding=utf-8
~~~
## Como executá-lo? (baixar dependências e subir o servidor)
~~~bash
./gradlew bootRun
~~~
## Como executar testes unitários e de integração
**Deve estar na pasta do projeto**
~~~
./gradlew partTest
~~~
## Como rodar o cucumber (Teste de e2e)
### Dependencia do Nodejs
É necessário ter o nodejs instalado para instalar o driver para simular um navegador.

* No ubuntu:
~~~
sudo apt install nodejs
~~~

* No fedora: 
~~~
sudo yum install nodejs
~~~

* No windows:
[Click no link para download](https://nodejs.org/dist/v12.13.0/node-v12.13.0-x64.msi)

Depois disso é necessário instalar o phantomjs que é um driver de navegador
~~~
npm install -g phantomjs
~~~

Próximo passo é rodar o cucumber (Deve estar na pasta do projeto para isso)
~~~
./gradlew cucumber
~~~