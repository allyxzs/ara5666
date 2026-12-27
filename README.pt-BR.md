# Organizador de Segurança no Trânsito e do Pedestre · ARA 5666

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5666/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5666/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Segurança no Trânsito e do Pedestre logo">

**Organizador de segurança no trânsito e do pedestre com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de segurança no trânsito e do pedestre com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo no seu lugar: kit, documentos e contatos nomeados uma vez, e a emergência para de começar com busca em gavetas.
- Segurança no trânsito é hábito de olhar: pare, olhe para os dois lados duas vezes, atravesse onde o motorista espera você e guarde o celular até o outro lado.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56660> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (rotinas de segurança no trânsito)** = `22.0`
- **Já organizados** = `5.5`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `9.0`

Saídas:

- **Falta organizar**: `16.5`
- **Necessário por semana**: `1.83`
- **Projeção de organizados**: `22.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5666 demo
Road & Pedestrian Safety Organizer
{"agent": "ara5666", "name": "Road & Pedestrian Safety Organizer", "inputs": [22.0, 5.5, 2.0, 9.0], "result": [16.5, 1.83, 22.0, 25.0]}
$ ./bin/ara5666 calculate 22.0 5.5 2.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5666","port":56660}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança no trânsito é hábito de olhar: pare, olhe para os dois lados duas vezes, atravesse onde o motorista espera você e guarde o celular até o outro lado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
