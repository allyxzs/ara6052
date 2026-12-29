# Organizador de Limpeza e Coleta · ARA 6052

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6052/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6052/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Limpeza e Coleta logo">

**Registro de descarte de entulho e volumosos.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Registro de descarte de entulho e volumosos. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Entulho e móvel velho vão para o ecoponto ou coleta agendada, nunca na esquina da calçada: anote aqui a data e o protocolo.
- Fotografe cada volumoso antes do descarte e guarde o comprovante: o registro prova que a rua ficou limpa por sua causa.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60520> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Volumosos a registrar** = `40.0`
- **Já registrados** = `10.0`
- **Itens registrados por semana** = `4.0`
- **Semanas de registro** = `5.0`

Saídas:

- **Falta registrar**: `30.0`
- **Necessário por semana**: `6.0`
- **Projeção de registrados**: `30.0`
- **Progresso do registro (%)**: `25.0`

```console
$ ./bin/ara6052 demo
Cleaning & Collection Organizer
{"agent": "ara6052", "name": "Cleaning & Collection Organizer", "inputs": [40.0, 10.0, 4.0, 5.0], "result": [30.0, 6.0, 30.0, 25.0]}
$ ./bin/ara6052 calculate 40.0 10.0 4.0 5.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Rota | Descrição |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6052","port":60520}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Dias de coleta, ecopontos e manejo de árvores seguem os serviços da sua cidade: confira os horários oficiais antes de agir. Entulho e móvel velho vão para o ecoponto ou coleta agendada, nunca na esquina da calçada: anote aqui a data e o protocolo.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, exportar/importar local, página trilíngue, exemplo de acessibilidade - link de pulo, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## License

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
