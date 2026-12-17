# Painel de Cadastro de Clientes

Protótipo navegável de um painel web que organiza o pedido de cadastro de clientes numa distribuidora: o vendedor envia o pedido, a equipe de cadastro atende numa fila e a gestão acompanha os números.

**Abrir o protótipo:** https://painel-cadastro-demo.vercel.app

![Capa](docs/capa.png)

> Esta é uma versão de demonstração. Não tem marca de empresa, não se conecta a nenhuma API e todos os nomes, e-mails, CNPJs e endereços são fictícios. Nada do que você preencher é salvo.

## O problema

O pedido de cadastro chegava por mensagem, quase sempre faltando algum dado. O vendedor não sabia se o cliente já estava cadastrado, se o pedido estava parado ou se tinha voltado com erro, e a equipe de cadastro perdia tempo pedindo informação de novo.

## Como o painel funciona

**Vendedor.** Entra com a conta Google da empresa e preenche um formulário. CNPJ, CPF e inscrição estadual são conferidos na hora, o CEP preenche o endereço e o sistema avisa se o cliente já existe. O cartão CNPJ vai anexado no próprio pedido, e em "Meus pedidos" ele acompanha o status de cada um.

**Equipe de cadastro.** Recebe os pedidos numa fila com status (pendente, em análise, cadastrado ou devolvido). Cada pedido mostra as regras do manual de cadastro ao lado dos dados, e um botão copia tudo no formato da tela do sistema interno. Quando falta algo, o pedido volta para o vendedor com o motivo, e os dois conversam dentro do próprio pedido, também pelo celular.

**Gestão.** Tem um painel com o volume de pedidos, o tempo médio de atendimento, o que está parado há mais de 24 horas e quem mais devolve. Toda alteração fica registrada numa auditoria que pode ser exportada para Excel, e o administrador define quem acessa e com qual perfil.

## Telas

| Login | Fila de cadastros |
|---|---|
| ![Login](docs/prints/01-login.png) | ![Fila](docs/prints/05-fila-de-cadastros.png) |

| Novo cadastro | Detalhe do pedido |
|---|---|
| ![Novo cadastro](docs/prints/02-novo-cadastro-preenchido.png) | ![Detalhe](docs/prints/06-detalhe-pedido.png) |

| Conversa no pedido | Painel de números |
|---|---|
| ![Conversa](docs/prints/09-conversa-no-pedido.png) | ![Números](docs/prints/12-painel-de-numeros.png) |

| Auditoria | Governança de acessos |
|---|---|
| ![Auditoria](docs/prints/13-auditoria.png) | ![Governança](docs/prints/14-governanca.png) |

No celular:

<img src="docs/prints/17-celular-fila.png" alt="Fila no celular" width="280">

Há também um [vídeo de 42 segundos](docs/video-prototipo.mp4) navegando pelo protótipo.

## Como abrir

- **Online:** https://painel-cadastro-demo.vercel.app
- **No seu computador:** baixe o arquivo `index.html` e abra no navegador. Ele não precisa de internet nem de instalação.

No protótipo, clique em "Entrar com Google" para entrar. O botão "Menu", no canto superior esquerdo, abre a navegação lateral, e a barra de baixo leva direto a cada tela.

## Tecnologias do sistema original

- Next.js (App Router e Server Actions), React e TypeScript
- PostgreSQL com Drizzle ORM
- Tailwind CSS
- Auth.js com login Google
- Dados sensíveis criptografados no banco (AES-256-GCM)

Este repositório guarda só o protótipo estático, gerado a partir das telas do sistema rodando com dados de exemplo.

## Autor

Feito por José Victor.

## Licença

[MIT](LICENSE)
