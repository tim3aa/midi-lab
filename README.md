# Midi Lab

Painel web (configurador) para controladores MIDI de pé — pensado primeiro para o
**M-VAVE Chocolate Plus (firmware 142)** e para o **M-VAVE Tank Pro**, com ideias
reunidas da pesquisa de engenharia reversa feita pelo projeto.

> Projeto comunitário, independente. Não é afiliado, endossado ou suportado pela
> M-VAVE / Cuvave / Sinco, JieLi ou qualquer fabricante citado.
> Nenhum firmware oficial é distribuído neste repositório (os pacotes 71/150 são modificações próprias, não oficiais).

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
  - **Dual footswitch por faixas do CC11** (ladder no Tip): o modo dual é
    um **toggle explícito que nasce desligado** (restaura desarmado entre
    sessões); ligado, reserva o CC11 para o dual e suspende Learn/tradução
    do 2º pedal por CC11. Faixas: repouso ~63
    (zona morta 59–65, arma o dual), **66–127 → Tip** (padrão CC20),
    **0–58 → Ring** (padrão CC21), borda entra 127 / sai 0, emitido pela
    saída Web MIDI. Teste real 2026-12-09: resistor de ~463 Ω saturava
    (repouso 0–1, sem faixa intermediária) — varredura a partir de 10 kΩ.
    Tip/Ring como dois contatos digitais independentes segue **não
    comprovado** no V142 (jack é expressão analógica).
- **Segundo pedal de expressão** usando um Chocolate (V1) como fonte extra,
  além da porta de expressão original do Tank Pro: calibração, curva,
  inversão e teste ao vivo/simulado.
- **Mapa MIDI do Tank Pro V40**: funções/CCs conhecidos, com Learn por função.
- **Monitor MIDI ao vivo** e **exportação** da configuração (JSON e resumo
  `.fcp.txt`); importação/exportação de `.fcp` no roadmap.
- **Comparativo de controllers**: Sonicake Pocket Control, LIVTRA NEXFOOT e
  Mooer GTRS GWF4 — o que cada um faz bem e o que dá para aprender deles.

## Transporte (USB × Bluetooth)

- **Prioridade USB > Bluetooth**: Web MIDI (USB) é o caminho principal.
- **BLE é opcional** (checkbox *Modo BLE*): desmarcado, o Bluetooth é
  *fallback* (só entra sem entrada USB); marcado, soma ao USB com dedupe
  da mesma mensagem entre transportes (150 ms). A conexão Bluetooth
  (pareamento pelo botão) funciona **independente do checkbox**.
- **Saída MIDI**: seletor manual (Automática/Nenhuma/porta específica),
  persistente entre sessões; no automático a porta é escolhida por nome
  correspondente, sem chute arbitrário, e porta ausente não cai para outra.
- **Read pedal**: ping `00 59 11 00 00 00 ff` via BLE; o loader espera a
  resposta ou timeout de 4 s (resposta confirma o link, não é a
  configuração decodificada).
- **Keep awake**: keep-alive BLE a cada 10 s + WakeLock de tela quando o
  navegador permite.

## Versão modificada "150" (não oficial)

Nome de trabalho para um firmware modificado do Chocolate Plus a partir da
base 142 (`FootCtrlPlus_150`): o número maior que 142 evita confusão com
versões oficiais e downgrade acidental. Patches candidatos:

- Rotas MIDI USB ↔ BLE — pacote 150 **flashado e testado em hardware em
  2026-12-09** (rota BLE→USB comprovada no Plus; anuncia-se como 142).
  O pacote 71 (Chocolate V1, rotas TRS↔BLE) também foi flashado/testado
  via Bluetooth. As variantes 150b/71b foram flashadas, sem validação
  funcional confirmada ainda;
- Comando no *press* imediato (não só no *release*), debounce/latência;
- Double-tap sem punir o toque curto; momentary/toggle claros;
- Curva/calibração do pedal de expressão; LED/display;
- Dual footswitch SPST Tip/Ring — só se a elétrica permitir.

⚠️ Qualquer instalação de firmware modificado exige backup do stock, plano
de rollback e decisão explícita do dono do pedal. Os pacotes 71/150 estão
para download no próprio painel (seção Downloads), cada um para **um**
equipamento só.

## Como usar

Requer navegador com **Web MIDI** para conexão real com o pedal
(Chrome/Edge via USB). Sem aparelho conectado, o painel roda em
**simulação**, sinalizada na tela.

- Online: repositório `tim3aa/midi-lab` (GitHub Pages — ver
  [`docs/HOSPEDAGEM-GITHUB-PAGES.md`](docs/HOSPEDAGEM-GITHUB-PAGES.md)).
- Local: sirva a pasta com qualquer servidor estático, por exemplo
  `python3 -m http.server 8000` e abra `http://localhost:8000`.
  (Web MIDI exige contexto seguro: `https://` ou `localhost`.)

## Estrutura do repositório

Ver [`docs/ESTRUTURA.md`](docs/ESTRUTURA.md).

## Publicação

Checklist em [`docs/CHECKLIST-PUBLICACAO.md`](docs/CHECKLIST-PUBLICACAO.md).
O repositório `tim3aa/midi-lab` existe e recebe os pushes do painel.

## Licença

MIT — ver [`LICENSE`](LICENSE). O código do painel é livre para
uso, cópia e modificação, sem garantia. Marcas e nomes de produtos citados
pertencem aos respectivos donos; nenhum firmware, binário ou material de
fabricante é incluído.
