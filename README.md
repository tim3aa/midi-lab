# Midi Lab

Painel web (configurador) para controladores MIDI de pé — pensado primeiro para o
**M-VAVE Chocolate Plus (firmware 142)** e para o **M-VAVE Tank Pro**, com ideias
reunidas da pesquisa de engenharia reversa feita pelo projeto.

> Projeto comunitário, independente. Não é afiliado, endossado ou suportado pela
> M-VAVE / Cuvave / Sinco, JieLi ou qualquer fabricante citado.
> Nenhum firmware oficial é distribuído neste repositório.

## O que o Midi Lab faz

- **Painel do Chocolate Plus** no estilo do Web Panel do firmware 142:
  4 footswitches (A–D), páginas/bancos, editor de switch (PC/CC/Note/SysEx,
  single-step, short/long press, momentary/toggle).
- **MIDI Learn no host**: arme um footswitch/função e capture a próxima
  mensagem MIDI (real via Web MIDI ou simulada), gravando só naquele bloco —
  sem precisar de MIDI Learn no firmware do pedal.
- **Pedal de expressão × TRS separado**: explicação da ligação, diagrama do
  plugue TRS (Tip/Ring/Sleeve), roteiro de medição com multímetro e testador
  de expressão (calibração, curvas, inversão, gráfico).
  - Expressão no Chocolate Plus: **comprovada** como um canal analógico
    (ADC10/PC2, amostragem ~10 ms).
  - Tip e Ring como **dois footswitches SPST independentes** (dois CCs):
    **hipótese ainda não comprovada** — depende da medição elétrica do Ring
    (se o Ring for alimentação ~3,3 V, exige mod de hardware). Não ligue um
    switch no Ring antes de medir.
- **Segundo pedal de expressão** usando um Chocolate (V1) como fonte extra,
  além da porta de expressão original do Tank Pro: calibração, curva,
  inversão e teste ao vivo/simulado.
- **Mapa MIDI do Tank Pro V40**: funções/CCs conhecidos, com Learn por função.
- **Monitor MIDI ao vivo** e **exportação** da configuração (JSON e resumo
  `.fcp.txt`); importação/exportação de `.fcp` no roadmap.
- **Comparativo de controllers**: Sonicake Pocket Control, LIVTRA NEXFOOT e
  Mooer GTRS GWF4 — o que cada um faz bem e o que dá para aprender deles.

## Versão modificada "150" (proposta, não oficial)

Nome de trabalho para um firmware modificado do Chocolate Plus a partir da
base 142 (`FootCtrlPlus_150`): o número maior que 142 evita confusão com
versões oficiais e downgrade acidental. Patches candidatos:

- Rotas MIDI USB ↔ BLE (patch de 4 bytes já preparado e validado offline;
  **não testado em hardware**);
- Comando no *press* imediato (não só no *release*), debounce/latência;
- Double-tap sem punir o toque curto; momentary/toggle claros;
- Curva/calibração do pedal de expressão; LED/display;
- Dual footswitch SPST Tip/Ring — só se a elétrica permitir.

⚠️ **Nada aqui autoriza flash.** Qualquer instalação de firmware modificado
exige backup do stock, plano de rollback e decisão explícita do dono do pedal.

## Como usar

Requer navegador com **Web MIDI** para conexão real com o pedal
(Chrome/Edge via USB). Sem aparelho conectado, o painel roda em
**simulação**, sinalizada na tela.

- Online (após publicação): GitHub Pages — ver
  [`docs/HOSPEDAGEM-GITHUB-PAGES.md`](docs/HOSPEDAGEM-GITHUB-PAGES.md).
- Local: sirva a pasta com qualquer servidor estático, por exemplo
  `python3 -m http.server 8000` e abra `http://localhost:8000`.
  (Web MIDI exige contexto seguro: `https://` ou `localhost`.)

## Estrutura do repositório

Ver [`docs/ESTRUTURA.md`](docs/ESTRUTURA.md).

## Publicação

Checklist completo em
[`docs/CHECKLIST-PUBLICACAO.md`](docs/CHECKLIST-PUBLICACAO.md).
Este pacote foi preparado offline: **nenhum repositório foi criado e nenhum
push foi feito** a partir dele.

## Licença

MIT (proposta) — ver [`LICENSE`](LICENSE). O código do painel é livre para
uso, cópia e modificação, sem garantia. Marcas e nomes de produtos citados
pertencem aos respectivos donos; nenhum firmware, binário ou material de
fabricante é incluído.
