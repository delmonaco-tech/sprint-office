# Sprint Office

Jogo educativo da disciplina **Qualidade de Software: Normas, Modelos e Melhoria Contínua** (UniFil, EGSW230021).
O jogador lidera uma pequena software house, planeja 5 sprints e precisa levar o processo ao **nível G do MR-MPS-SW**
sem perder o cliente nem esgotar a equipe.

**Jogar agora:** https://delmonaco-tech.github.io/sprint-office/

**Relatório do trabalho:** [PDF](docs/relatorio-sprint-office.pdf) · [texto](docs/relatorio-sprint-office.md)

## Como executar

- **Online:** abra o link acima em qualquer navegador, no computador ou no celular.
- **Sem internet:** baixe o arquivo `index.html` e abra no navegador. Não precisa instalar nada.
- **Apresentação:** na tela inicial, ligue o *Modo demonstração* para o sorteio ficar sempre igual (semente 2026).

Uma partida dura de 5 a 10 minutos, para 1 jogador (na sala, a turma pode votar as decisões).

## Regras em resumo

1. **Equipe:** escolha 3 de 5 candidatos. Cada um tem nível de 1 a 5 em Frontend, Backend, API, Autenticação e Dados e um custo por hora; a equipe custa no máximo R$ 270/h.
2. **Planejamento:** aceite demandas do cliente, atribua cada uma a alguém (3h por pessoa), esclareça requisitos vagos e decida o que revisar.
3. **Evento:** do sprint 2 em diante, o cliente pede uma mudança ou alguém falta.
4. **Execução:** cada demanda rola um dado de 100 faces contra a chance de sucesso mostrada no radar.
5. **Diagnóstico e retrospectiva:** o jogo verifica se GPR, REQ e CAP foram executados, e você adota uma melhoria que muda as regras.

**Vitória:** nível G alcançado, satisfação de pelo menos 55 e moral média de pelo menos 40 ao fim do sprint 5.
**Derrota:** moral média abaixo de 30.

## Conceitos da disciplina no jogo

| Conceito | Mecânica |
| --- | --- |
| MR-MPS-SW | Nível G só com GPR, REQ e CAP adotados e executados no mesmo sprint; VV, MED e GCO (nível F) liberam depois |
| GPR | Escopo, horas disponíveis, estimativa de custo e monitoramento |
| REQ | Requisito vago e mudança do cliente (analisar, aceitar ou recusar) |
| CAP e MR-MPS-RH | Radar de níveis, escolha da equipe, aprender fazendo, reciclagem, moral e faltas |
| VV | Revisão antes da entrega |

O nível mostrado no jogo é um diagnóstico interno inspirado no Guia Geral MPS de Software:2024 (SOFTEX), não uma avaliação oficial.

## Código

Tudo está em um único arquivo, `index.html` (HTML, CSS e JavaScript, sem bibliotecas). O script tem três partes:

- **Regras** (entre `INICIO REGRAS` e `FIM REGRAS`): estado da partida e decisões, sem desenho. Os números de equilíbrio ficam no topo, em "Configuração".
- **Interface:** painel de decisões e placar.
- **Escritório isométrico:** desenho em canvas da equipe, do quadro de tarefas e do quadro de maturidade.
