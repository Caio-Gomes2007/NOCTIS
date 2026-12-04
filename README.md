# NOCTIS

Um caderno digital minimalista, local e offline, desenvolvido para organizar anotações em Markdown.

## Sobre o projeto

O NOCTIS é um editor de Markdown pensado para funcionar como um ambiente pessoal de escrita e organização de conhecimento.

A proposta é oferecer uma aplicação simples, leve e independente de serviços externos, na qual o usuário possa criar cadernos, escrever páginas e organizar suas anotações localmente.

O projeto será desenvolvido gradualmente, priorizando a compreensão de cada componente e mantendo uma arquitetura modular.

## Filosofia

- **Minimalismo:** interface limpa, sem elementos desnecessários.
- **Autonomia:** os dados permanecem armazenados localmente.
- **Simplicidade:** organização intuitiva de cadernos e páginas.
- **Desempenho:** aplicação leve, adequada a computadores modestos.
- **Organização:** código modular e arquivos em formatos abertos.

## Tecnologias

| Tecnologia | Função |
|---|---|
| Python | Lógica e backend |
| Flask | Servidor local |
| HTML | Estrutura da interface |
| CSS | Estilização |
| JavaScript | Interatividade |
| Markdown | Formato das anotações |
| Git | Controle de versão |

## Funcionalidades planejadas

- Criação e gerenciamento de cadernos.
- Criação, edição e exclusão de páginas.
- Editor de texto Markdown.
- Visualização renderizada das anotações.
- Salvamento local dos arquivos.
- Pesquisa entre páginas.
- Interface minimalista e personalizável.
- Funcionamento offline.

## Estrutura planejada

```text
NOCTIS/
├── core/
│   ├── notebooks.py
│   ├── pages.py
│   ├── markdown_handler.py
│   └── search.py
├── templates/
│   └── index.html
├── static/
│   ├── css/
│   └── js/
├── data/
├── docs/
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Desenvolvimento

O desenvolvimento será dividido em etapas:

1. Preparação do ambiente e estrutura do projeto.
2. Construção da interface inicial.
3. Criação e gerenciamento de cadernos e páginas.
4. Integração entre frontend e backend.
5. Implementação do editor e da visualização Markdown.
6. Salvamento e pesquisa de anotações.
7. Refinamento, testes e documentação.

## Plataforma

Desenvolvimento inicial em
