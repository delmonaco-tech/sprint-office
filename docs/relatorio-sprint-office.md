# Relatório do jogo Sprint Office

Atualizado em 01/12/2026. Versão em PDF: [relatorio-sprint-office.pdf](relatorio-sprint-office.pdf).

## Identificação

**Sprint Office** é um jogo digital de gerenciamento para 1 jogador (na apresentação, a turma vota as decisões): montar uma equipe, planejar 5 sprints em 5 a 10 minutos e levar o processo ao nível G do MR-MPS-SW sem perder o cliente nem esgotar a equipe.

- **Grupo:** João Pedro Delmonaco, Arlley Sousa e Igor Duim.
- **Recursos:** navegador; o jogo está publicado em [delmonaco-tech.github.io/sprint-office](https://delmonaco-tech.github.io/sprint-office/) e o código, com instruções, em [github.com/delmonaco-tech/sprint-office](https://github.com/delmonaco-tech/sprint-office). O arquivo único `index.html` também roda sem instalação nem internet. Modo demonstração com sorteio fixo (semente 2026). Feito em HTML, CSS e JavaScript, com apoio de IA, como o enunciado permite.

## Regras, mecânicas e fim de jogo

1. **Equipe:** escolher 3 de 5 candidatos, cada um com nível de 1 a 5 em cinco especialidades e um custo por hora (teto de R$ 270/h).
2. **Planejamento:** aceitar demandas, atribuir (3h por pessoa), esclarecer requisitos vagos e decidir o que revisar.
3. **Evento** (a partir do sprint 2): mudança do cliente ou falta de alguém.
4. **Execução:** um dado de 100 faces por demanda contra a chance mostrada no radar.
5. **Diagnóstico e retrospectiva:** conferir as evidências de GPR (ninguém acima das horas), REQ (requisitos esclarecidos e mudanças analisadas) e CAP (ninguém mais de 1 nível abaixo em cada especialidade) e adotar uma melhoria que muda as regras.

- **Risco:** base 10% (5% com nível G) + requisito vago 40% + sobrecarga 25% + mudança sem análise 30% + 10% por nível de déficit, até 30%. Quem atende ao nível gasta 1h a menos e gera +2 de valor.
- **Defeito:** a revisão pega 70% (metade do valor e 1h de retrabalho). No cliente: perde o valor, 2h de retrabalho e reciclagem de quem fez (1h no sprint seguinte e +1 nível).
- **Pessoas e custo:** entregar acima do próprio nível dá 30% de chance de +1 nível (50% com CAP); sobrecarga tira 20 de moral. Receita de R$ 60 por ponto entregue; lucro = receita − custo (indicador).
- **Fim:** vence com nível G, satisfação ≥ 55 e moral média ≥ 40 após o sprint 5; perde se a moral média cair abaixo de 30. Em 4.000 partidas simuladas por estilo, quem segue o processo vence 84% das vezes e quem joga sem processo não vence.

## Conceitos e como viraram mecânicas

| Conceito | Mecânica | Consequência observada |
| --- | --- | --- |
| MR-MPS-SW | Nível G = GPR, REQ e CAP adotados **e** executados no mesmo sprint; VV, MED e GCO (nível F) liberam depois | Adotar sem executar não dá nível; com o G, o risco base cai para 5% |
| GPR | Escopo, horas disponíveis, estimativa de custo e monitoramento | Plano inviável: +25% de risco, moral em queda e custo fora do estimado |
| REQ | Requisito vago e mudança do cliente (analisar, aceitar ou recusar) | Vago: +40% de risco; mudança sem análise: +30% |
| CAP e MR-MPS-RH | Radar de níveis, escolha de 3 entre 5, aprender fazendo, reciclagem, moral e faltas | +10% de risco por nível de déficit; a falta de quem dominava uma área expõe a dependência |
| VV | Revisão antes da entrega | Defeito pego cedo custa metade e evita a reciclagem |

## Como as consequências geram aprendizado

O radar explica a chance antes do dado, então cada resultado aponta a decisão que o causou.

- O registro mostra dado, chance e causa com o código do conceito, como "déficit em Aut. · CAP".
- Detectar tarde custa mais: retrabalho, satisfação perdida e alguém em reciclagem.
- O diagnóstico separa "adotado" de "executado"; a hora extra resolve um sprint sem mudar o processo.

## Referências

- SOFTEX. *Guia Geral MPS de Software:2024* (seções 8 e 9) e *Guia Geral MPS de Gestão de Pessoas:2016* (seções 8 e 9.1).
- ISO/IEC/IEEE 12207:2017 e WASHIZAKI, H. (org.). *SWEBOK v4.0a*. IEEE Computer Society, 2026 (capítulos 1 e 9).
- Material da disciplina EGSW230021, UniFil, 2026 (aulas de MPS.BR, GPR, REQ e MR-MPS-RH).
- Inspiração de mecânica: *Overcooked* (Team17) e o radar de *Dispatch* (AdHoc Studio).
