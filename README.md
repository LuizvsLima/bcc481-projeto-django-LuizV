# Demo Django — Programação Web (BCC481)

Aplicação web desenvolvida para a disciplina **Programação Web (BCC481)** com **Django**, **Tailwind CSS**, **SQLite** e **Docker Compose**.

## Identificação

* **Aluno:** Luiz Victor da Silva Lima
* **Matrícula:** 22.2.4070
* **Disciplina:** Programação Web — BCC481


## O que tem no código

* **Modelos e banco de dados (`home/models.py` e `home/migrations/`):**
  * `Mensagem`: armazena título, conteúdo, autor, data de criação e relacionamento com categoria e tags.
  * `Categoria`: classifica as mensagens por categoria.
  * `Tag`: permite associar múltiplas tags normalizadas às mensagens.
* **Painel administrativo e formulários (`home/admin.py` e `home/forms.py`):**
  * Registro dos modelos no Django Admin (`/admin/`).
  * `MensagemForm` para criação e edição de mensagens pela interface web.
* **Rotas e views (`home/urls.py` e `home/views.py`):**
  * `index`: página inicial com listagem das mensagens cadastradas, categorias, tags, autor e data.
  * `sobre`: página institucional (`sobre.html`).
  * `nova_mensagem`: cadastro de nova mensagem com processamento de tags (`_aplicar_tags` com `slugify`).
  * `editar_mensagem`: edição de mensagem existente e atualização das suas tags.
  * `remover_mensagem`: confirmação e exclusão de mensagem via requisição `POST`.
* **Interface (`templates/home/`):**
  * Páginas `index.html`, `nova.html`, `editar.html`, `remover.html` e `sobre.html` estilizadas com Tailwind CSS.

## Como executar

```bash
docker compose up --build
```