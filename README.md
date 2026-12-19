# Animais Peçonhentos

Catálogo educativo de animais peçonhentos, desenvolvido durante as aulas de JavaScript no curso de Análise e Desenvolvimento de Sistemas do IFTM. O projeto usa HTML, CSS e JavaScript para montar as fichas dos animais a partir de um arquivo JSON.

[Explore o catálogo no GitHub Pages](https://joaogabrielrochasilva.github.io/Animais-Peconhentos/).

![Página inicial de Animais Peçonhentos com busca, três categorias e a foto de uma serpente verde](docs/imagens/captura-do-catalogo.webp)

## Funcionalidades

- Busca por nome com sugestões enquanto você digita.
- Navegação pelas categorias **Não Letais**, **Letais** e **Extremamente Letais**, conforme a organização do catálogo.
- Fichas com foto e descrição. Use **Mais Informações** para abrir o texto completo e **Resumo** para voltar à versão curta.

## Executar localmente

Com o Python 3 instalado, clone o repositório e inicie um servidor HTTP para que o JavaScript consiga ler o arquivo JSON do catálogo.

```bash
git clone https://github.com/JoaoGabrielRochaSilva/Animais-Peconhentos.git
cd Animais-Peconhentos
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra [http://127.0.0.1:8000/](http://127.0.0.1:8000/) no navegador.

## Estrutura

- [`index.html`](index.html) contém a busca e as seções do catálogo.
- [`style.css`](style.css) define a aparência da página principal.
- [`script.js`](script.js) carrega os dados, gera as fichas e controla a busca e a navegação.
- [`js/dados.json`](js/dados.json) reúne os nomes, as categorias e as descrições dos animais.
- [`imagens-animais-peconhentos/`](imagens-animais-peconhentos/) reúne as imagens exibidas no catálogo.

## Licença

O código está disponível sob a [licença MIT](LICENSE).
