# ISSO Digital White Box para Home Assistant

Integração personalizada que lê medidores de energia da [ISSO Digital](https://isso.digital) pelo link
público do painel White Box (`https://whitebox.isso.digital/XXXXXXXXXXXX/`) e cria um **dispositivo** por
medidor, com 27 sensores.

> Usa o mesmo endpoint da interface "Essentials" do painel público. Não é uma API oficial: se a ISSO mudar o
> site ou revogar o link, a integração para de funcionar.

## Sensores

| Grandeza | Sensores |
|---|---|
| Energia | consumo hoje (kWh, zera à meia-noite), consumo do mês |
| Tensão | fases A, B, C |
| Corrente | fases A, B, C, neutro |
| Potência ativa | fases A, B, C, total |
| Potência aparente | fases A, B, C, total (soma vetorial) |
| Potência reativa | fases A, B, C, total (soma vetorial) |
| Fator de potência | fases A, B, C, médio |
| Outros | frequência da rede, temperatura do medidor (diagnóstico) |

O dia é lido a cada 5 min (o ritmo do medidor) e o total do mês a cada 30 min.

## Instalação (HACS)

1. HACS → menu ⋮ → **Repositórios personalizados** → cole a URL deste repositório, categoria **Integração**.
2. Procure **ISSO Digital White Box** no HACS, instale e reinicie o Home Assistant.
3. **Configurações → Dispositivos e serviços → Adicionar integração → ISSO Digital White Box**.
4. Cole o link público do medidor e dê um nome (ex.: "Ar-condicionado"). Repita para cada medidor.

## Painel Energia

Em **Configurações → Painéis → Energia → Consumo da rede elétrica**, adicione o sensor **Consumo hoje** de
cada medidor. Se um medidor estiver a jusante de outro, use **Consumo de dispositivos individuais** para o
de baixo. Não use o **Consumo mês** no painel Energia.

## Desenvolvimento

Precisa de Python 3.14 (exigido pelo `pytest-homeassistant-custom-component` fixado).

```sh
python3.14 -m venv .venv
./.venv/bin/pip install -r requirements_test.txt -r requirements_lint.txt
./.venv/bin/ruff check . && ./.venv/bin/ruff format --check .
./.venv/bin/pytest
```

Os testes usam um código de link e um número de série fictícios. Não coloque o link de um medidor real no
repositório: quem tem o código lê os dados do medidor. Pelo mesmo motivo, logs e mensagens de erro mostram só
os 4 últimos caracteres do código.

### CI

O workflow [CI](.github/workflows/ci.yml) roda em todo PR, a cada push no `main` e toda segunda-feira:

| Check | O que faz |
|---|---|
| Ruff | lint (inclui as regras de segurança do Bandit) e formatação |
| Testes | pytest com o Home Assistant fixado em `requirements_test.txt` |
| hassfest | validador de integrações do Home Assistant |
| HACS | validador do HACS (o check `brands` fica de fora: a integração não tem ícone próprio) |

As versões das ferramentas e das actions são fixadas e o Dependabot abre PRs mensais para atualizá-las.

### Como lançar uma versão

1. Em um PR, suba o `version` em [manifest.json](custom_components/whitebox/manifest.json).
2. Faça o merge no `main`.

Com todos os checks verdes, o job **Release** do CI cria a tag `vX.Y.Z` e a release no GitHub, com as notas
geradas a partir dos PRs. Se a versão do manifest já tiver release, ele não faz nada. O HACS oferece a release
nova como atualização; merges sem mudança de versão não chegam aos usuários.

## Licença

[MIT](LICENSE).
