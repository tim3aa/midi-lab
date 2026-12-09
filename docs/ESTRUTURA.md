# Estrutura proposta do repositório

```
midi-lab/
├── index.html                  # página do painel (entrada do GitHub Pages)
├── css/
│   └── style.css               # estilos do painel
├── js/
│   ├── app.js                  # lógica do painel / editor de switches
│   ├── webmidi.js              # conexão Web MIDI (real) + simulação
│   ├── learn.js                # MIDI Learn no host
│   ├── expression.js           # testador/calibração de expressão e TRS
│   └── export.js               # exportação JSON / resumo .fcp.txt
├── assets/                     # imagens/diagramas próprios (sem material de fabricante)
├── docs/
│   ├── ESTRUTURA.md            # este arquivo
│   ├── HOSPEDAGEM-GITHUB-PAGES.md
│   ├── CHECKLIST-PUBLICACAO.md
│   └── ROADMAP.md
├── .nojekyll                   # GitHub Pages serve os arquivos como estão
├── .gitignore
├── LICENSE                     # MIT (proposta)
└── README.md
```

## Regras da estrutura

- **Site estático puro** (HTML/CSS/JS, sem build): o GitHub Pages publica a
  raiz do branch `main` (ou a pasta `/docs`, se preferir separar — ver
  hospedagem). Sem framework obrigatório; se um dia entrar build, o resultado
  compilado vai para a raiz/`docs` e o fonte fica em `src/`.
- **Nada de binários de firmware** (`.fwsc`, `.bin`, dumps) no repo: só
  documentação, hashes e offsets quando necessário.
- **Nada de material de fabricante** (manuais, imagens, logos). Diagramas são
  desenhados pelo projeto.
- Caminhos **relativos** em HTML/CSS/JS (o Pages serve em
  `https://<usuario>.github.io/<repo>/`, subpasta — caminho absoluto `/...`
  quebra).
- `index.html` na raiz é o ponto de entrada; o painel atual (artefato
  "Midi Lab") deve ser exportado/copiado para cá na publicação, substituindo
  o placeholder.
