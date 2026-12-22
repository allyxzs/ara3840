# Auditoria da Ordem de Foco · ARA 3840

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Auditoria da Ordem de Foco logo">

**Avaliador de acessibilidade em teclado e atalhos com checklist local e relatório exportável.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Avaliador de acessibilidade em teclado e atalhos com checklist local e relatório exportável. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Checklist é ponto de partida, não auditoria profissional de acessibilidade: teste com pessoas reais e tecnologia assistiva.
- Corrija barreiras críticas primeiro: um bloqueio pode excluir alguém por completo.
- Registre o passo exato onde a barreira aparece para a correção poder ser conferida.
- A taxa de aprovação só melhora quando os mesmos itens são reconferidos depois da correção.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38400> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Itens do checklist conferidos** = `36.0`
- **Itens aprovados** = `22.0`
- **Barreiras críticas encontradas** = `3.0`
- **Minutos para corrigir um item** = `23.0`

Saídas:

- **Taxa de aprovação (%)**: `61.11`
- **Itens a corrigir**: `14.0`
- **Tempo estimado de correção (min)**: `322.0`
- **Parcela crítica das falhas (%)**: `21.43`

```console
$ ./bin/ara3840 demo
Focus Order Audit
{"agent": "ara3840", "name": "Focus Order Audit", "inputs": [36.0, 22.0, 3.0, 23.0], "result": [61.11, 14.0, 322.0, 21.43]}
$ ./bin/ara3840 calculate 36.0 22.0 3.0 23.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3840","port":38400}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
