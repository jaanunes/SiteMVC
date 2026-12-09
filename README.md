# # Ateliê Cores & Pontos — MVC com PHP

Site do ateliê de bordados **Cores & Pontos**, reorganizado no padrão
**MVC (Model-View-Controller)** em PHP puro, seguindo o projeto modelo
"agenda2026".

O site tem **dois CRUDs**:

- **Serviço**: os cards da seção "Personalizamos cada detalhe" vêm do banco.
  O admin cadastra, lista, exibe, altera e exclui serviços pelo painel.
- **Usuário**: login na área administrativa.

---

## Como rodar

1. Copie a pasta `atelie` para `C:\xampp\htdocs\`.
2. No XAMPP, ligue o **Apache** e o **MySQL**.
3. No phpMyAdmin, aba **SQL**, execute o arquivo `banco.sql`.
4. Acesse **http://localhost/atelie/**.
5. Área administrativa: login **admin**, senha **123**.

Se o MySQL tiver senha, altere `$senha` em `modelo/ConnectionFactory.php`.

---

## Estrutura de pastas

```
atelie/
├── index.php                ← Home (destaque + cards vindos do banco)
├── servico.php              ← Roteador do painel: servico.php?fun=...
├── usuario.php              ← Roteador do login: usuario.php?fun=...
├── banco.sql                ← Cria o banco "atelie" com os dados iniciais
├── README.md
│
├── modelo/                  ← M — dados e acesso ao banco
│   ├── ConnectionFactory.php       (conexão única com o banco)
│   ├── servico/
│   │   ├── Servico.php             (entidade: a "ficha" do serviço)
│   │   └── ServicoDAO.php          (CRUD no banco)
│   └── usuario/
│       ├── Usuario.php             (entidade)
│       └── UsuarioDAO.php          (login)
│
├── visao/                   ← V — o que aparece na tela (HTML)
│   ├── layout/
│   │   ├── topo.php                (head + menu, em todas as páginas)
│   │   └── base.php                (rodapé + WhatsApp, em todas as páginas)
│   ├── home/
│   │   └── destaque.php            (frase de destaque + galeria)
│   ├── servico/
│   │   ├── cards.php               (cards da home, para o visitante)
│   │   ├── lista.php               (tabela do painel, para o admin)
│   │   ├── exibe.php               (detalhes + prévia do card)
│   │   ├── formCadastro.php
│   │   ├── formAltera.php
│   │   └── confirmaExclusao.php
│   └── usuario/
│       ├── formLogin.php
│       └── bemVindo.php
│
├── controle/                ← C — liga o Modelo à Visão
│   ├── servico/
│   │   ├── ListarServico.php       (home ou painel)
│   │   ├── CadastrarServico.php
│   │   ├── ExibirServico.php
│   │   ├── AlterarServico.php
│   │   └── ExcluirServico.php
│   └── usuario/
│       └── LoginUsuario.php
│
└── assets/
    ├── css/  (estilo.css, responsivo.css)
    ├── img/  (imagens do site e ícones)
    └── uploads/  (ícones enviados pelo painel)
```

---

## Rotas

| URL | Controle | O que faz |
|---|---|---|
| `index.php` | `ListarServico()` | Home com os cards dos serviços |
| `usuario.php?fun=logar` | `LoginUsuario` | Formulário e validação do login |
| `usuario.php?fun=bemvindo` | — | Tela de boas-vindas (só logado) |
| `usuario.php?fun=sair` | — | Logout |
| `servico.php?fun=listar` | `ListarServico("painel")` | Tabela do painel |
| `servico.php?fun=cadastrar` | `CadastrarServico` | Cadastra serviço (com upload do ícone) |
| `servico.php?fun=exibir&id=X` | `ExibirServico` | Detalhes do serviço |
| `servico.php?fun=alterar&id=X` | `AlterarServico` | Altera serviço |
| `servico.php?fun=excluir&id=X` | `ExcluirServico` | Pede confirmação e exclui |

Todas as rotas de `servico.php` exigem login.

---

## Fluxo de uma requisição (exemplo: abrir a home)

```
1. index.php       → inclui topo.php e destaque.php, e chama new ListarServico()
2. ListarServico   → $dao->listar()
3. ServicoDAO      → SELECT * FROM servico → devolve um array de objetos Servico
4. ListarServico   → require cards.php
5. cards.php       → foreach: desenha um card por serviço
6. index.php       → inclui base.php (rodapé)
```

---

## Segurança

| Cuidado | Onde |
|---|---|
| Prepared statements (contra SQL Injection) | todos os métodos do `ServicoDAO` e `UsuarioDAO` |
| `htmlspecialchars()` (contra XSS) | todas as visões que mostram dados |
| Senha em md5 | tabela `usuario` (`UsuarioDAO`) |
| Trava de login no painel | início do `servico.php` |
| Upload só de imagens, com nome único | `CadastrarServico` e `AlterarServico` |

---

## Diferenças em relação ao projeto modelo (agenda)

1. **Trava de login no `servico.php`**: na agenda, as rotas de alterar e
   excluir podiam ser abertas sem login.
2. **Redirecionamento depois do login** (`usuario.php?fun=bemvindo`): assim
   o menu já aparece como "Painel | Sair" logo após entrar.
3. **`ListarServico` com parâmetro**: o mesmo controle desenha os cards
   da home ou a tabela do painel.
4. **`montarServico()` no DAO**: transforma uma linha do banco em objeto
   Servico sem repetir os setters no `listar()` e no `exibir()`.
5. Ao excluir um serviço, o ícone enviado por upload também é apagado.
