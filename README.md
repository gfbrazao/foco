# Foco

Pomodoro com diário de distrações. Uma página só, sem dependências, sem
instalação, sem servidor.

A ideia: quando algo puxa sua atenção durante um bloco de foco, você **anota
em vez de ir atrás**. No fim do dia você vê o que estava te interrompendo.

## Como usar

Baixe o `index.html` e abra no navegador. É isso — não precisa de Node, de
`npm install` nem de conexão com a internet.

## O timer

Três modos, alternáveis pelos botões no topo:

| Modo | Padrão |
|---|---|
| Foco | 25 min |
| Pausa | 5 min |
| Pausa longa | 15 min |

A cada 4 pomodoros concluídos, a pausa seguinte é longa. Os controles são
**Começar / Pausar**, **Zerar** (reinicia o bloco atual) e **Pular** (vai
direto para o próximo bloco, sem contar o atual).

O tempo restante aparece também no título da aba, então dá para acompanhar
com a aba em segundo plano.

## O diário de distrações

Escreva no campo de texto e pressione Enter. A anotação entra na lista com o
horário. Se você anotar durante uma pausa, ela recebe a etiqueta `na pausa` —
útil para separar o que te interrompeu de fato do que só passou pela cabeça
enquanto você descansava.

Para apagar uma anotação, clique no `×` ao lado dela.

## Atalho

Barra de espaço (fora do campo de texto) inicia ou pausa o timer.

## Resumo do dia

Os três números no meio da tela contam pomodoros concluídos, minutos de foco
e distrações anotadas.

O botão **Copiar resumo do dia** coloca na sua área de transferência um texto
pronto para colar em qualquer lugar:

```
Resumo de foco — 28 de agosto de 2026

Pomodoros: 4
Minutos de foco: 100
Distrações anotadas: 3

O que te puxou pra fora:
  09:41  checar e-mail
  10:15  responder o grupo
  11:02  buscar café  (na pausa)
```

## Ajustes

Na seção **Ajustes**, no rodapé, dá para mudar a duração dos três blocos e de
quantos em quantos ciclos a pausa longa acontece. Há também duas opções:

- **Emendar o próximo bloco sozinho** — o timer segue direto para o bloco
  seguinte, sem esperar você clicar.
- **Tocar aviso no fim** — um aviso sonoro quando o bloco termina. Ao ativar,
  o navegador pode pedir permissão para mostrar notificações.

## Onde ficam os dados

Tudo fica no `localStorage` do próprio navegador. Nada é enviado para lugar
nenhum — o app não faz nenhuma requisição de rede.

Duas consequências práticas:

- Os dados são **por navegador e por dispositivo**. O que você anotou no
  computador não aparece no celular.
- Abrir em janela anônima, limpar os dados do site ou trocar de navegador
  faz o histórico sumir.

As anotações são guardadas por dia, na chave `foco.dia.AAAA-MM-DD`, e os
ajustes em `foco.cfg`. A tela mostra sempre o dia de hoje; o botão **Apagar
dados de hoje** limpa apenas o dia atual.
