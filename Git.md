# Tópicos de Interesse
=================
  * [Instalação](#instalação)
  * [Registo](#registo)
  * [Fork](#fork)
  * [Primeiro Clone](#primeiro-clone)
  * [Enviar Alterações](#enviar-alterações)
  * [Pull Request](#pull-request)


# Instalação
============

### Unix (Mac e Linux)

Normalmente o Git vem instalado por defeito nestes sistemas, basta correr: 
```$ git --version```

Caso tenham output ele está instalado, caso não esteja:
```$ sudo apt-get install git```

### Windows
[https://git-scm.com/download/win](https://git-scm.com/download/win), correr o instalador e dizer que sim na opção Git Bash para terem os comandos semelhantes ao Linux.

# Registo
============

É necessário fazerem o registo aqui no GitHub:
![image](https://cloud.githubusercontent.com/assets/16468676/23147998/1299181c-f7db-11e6-8487-f9709866f695.png)

Preencher normalmente e de seguida meter o e-mail da universidade para ter direito a umas regalias:
![image](https://cloud.githubusercontent.com/assets/16468676/23148018/3b3dbe80-f7db-11e6-8497-e3b495515646.png)

Depois de ter o e-mail da universidade como primário podem reclamar [este pack](https://education.github.com/)

# Fork
============

Um Fork é uma cópia vossa do projecto, é a vossa área de trabalho onde podem errar à vontade que só entra no principal o que deve. Para fazer um fork de um projecto clicam neste botão quando entrarem no repositório:
![image](https://cloud.githubusercontent.com/assets/16468676/23148169/f6439056-f7db-11e6-828c-de84e534f87b.png)
Isto irá criar um repositório na vossa conta com o formato `<user>/<repositorio>`, por exemplo `jreys/site-aaue`.

# Primeiro Clone
============

Depois do Fork têm de clonar o repositório para o vosso computador para poder trabalhar localmente:
```
$ cd /home/user/Documents
$ git clone https://github.com/jreys/training.git
```

Isto foi só um exemplo para o meu utilizador, para saberem o link real é clicarem no botão clone ![image](https://cloud.githubusercontent.com/assets/16468676/23148287/97ca90fa-f7dc-11e6-8ab2-12bf2257f38d.png)
e irá aparecer o link que deverão colocar à frente do comando.

# Enviar Alterações
============

Ao chegar aqui já estamos a trabalhar mesmo com o git, fizeram as vossas alterações e agora querem enviar para o repositório, para entender tudo o que aqui se passa devem ler [isto](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control), [isto](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) e [isto](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell), sem ler isto não irão entender nada do que se vai passar a seguir. (Se não querem mesmo ler tantos docs leiam [isto](http://thewebstop.blogspot.com/2017/03/git-basic-commands.html) mas recomendo mesmo que leiam a documentação oficial só para entenderem o porquê das coisas)

Para enviarem o vosso código têm de trabalhar sobre o clone que fizeram, quer seja de raíz (nada no repositório) ou já exista lá código. Vou comentar com um `#` o que está a acontecer:

```
$ git checkout master # caso não estejam nesta branch façam este comando
$ git remote add upstream <link do repo original> # o link é igual ao link do clone mas do repositório principal, exemplo https://github.com/AAUE-GPI/training.git
$ git pull upstream master # actualizar o repositório local
$ git checkout -b <nome_da_branch> # criar uma branch e começar a trabalhar nela
$ git add <ficheiros> # façam add do caminho para os ficheiros em que tocaram ou que querem submeter já (os rascunhos por exemplo não precisam de adicionar)
$ git commit -m "Mensagem representativa do que fizeram"
$ git push origin <nome_da_branch>
```

# Pull Request
============

Depois de terem submetido as alterações na vossa branch, terão de submeter o código para revisão, um Pull Request é um pedido de merge na branch principal do repositório, vão ao repositório original (exemplo: `https://github.com/AAUE-GPI/training`), vão ao botão:
![image](https://cloud.githubusercontent.com/assets/16468676/23148513/2e2c04a6-f7de-11e6-807c-8c2b728dd84d.png)
E aqui são listados todos os Pull Requests, normalmente aparecem só os abertos, o resto só com filtros. Criam um novo com o vosso código:
![image](https://cloud.githubusercontent.com/assets/16468676/23148542/60adbcb2-f7de-11e6-9d9e-f70fb16f2bdf.png)

E agora aqui querem comparar com o vosso fork:
![image](https://cloud.githubusercontent.com/assets/16468676/23148573/87a5ad16-f7de-11e6-8a9c-8217a61bd4e2.png)

Depois escolhem o vosso utilizador e a branch em que estão a trabalhar, deixando o lado esquerdo intacto:
![image](https://cloud.githubusercontent.com/assets/16468676/23148691/2837a680-f7df-11e6-971d-65627fb7ed7c.png)

Neste exemplo escolhi a branch master do meu fork mas deverá ser outra.
Depois disto irão ter reviews e ter que alterar o vosso código caso seja necessário, é repetir o ponto anterior de enviar as alterações.