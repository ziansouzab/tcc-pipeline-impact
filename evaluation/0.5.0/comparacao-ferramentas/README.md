# Comparação focal com gawd, ravelact e actionlint

As execuções de gawd e ravelact em 28/11/2026 retomaram os mesmos três pares sintéticos da [comparação com actionlint](actionlint/comparacao.json). Os seis YAMLs pertencem ao [protocolo da versão 0.5.0](../README.md) na revisão `4136275e6beb28739faf96c7cb169ad9201d3b41`. Seus hashes foram conferidos com os registros da rodada anterior. Os resultados do Pipeline Impact correspondem à revisão `257759e60c96fc1c23597d276ab54dfb3d996421`, com relatórios no esquema 0.6 e os dois contextos de evento previstos no protocolo.

## Comparação com gawd

O [gawd 1.1.1](https://pypi.org/project/gawd/1.1.1/) comparou diretamente os arquivos `before.yml` e `after.yml` de cada caso, com as opções de correspondência padrão e saída JSON. O programa registrou uma operação sintática por par.

| Caso | Operação do gawd | Resultado do Pipeline Impact 0.5.0 |
| --- | --- | --- |
| E02 | [`removed`](gawd/E02.json) em `jobs.preparar.needs`, cujo valor era `gerar`. | Alerta novo R02 na etapa 1 de `consultar`, vinculado à retirada da dependência intermediária que assegurava a precedência de `gerar`. |
| E05 | [`changed`](gawd/E05.json) em `jobs.resumir.needs`, de `[rotular, organizar]` para `organizar`. | Alerta novo R06 na etapa 1 de `resumir`, vinculado à remoção da dependência direta de `rotular`. A precedência transitiva via `organizar` permaneceu. |
| E09 | [`added`](gawd/E09.json) de `jobs.checagem.name`. | O alerta R02 na etapa 1 de `ler` apareceu nas duas versões e permaneceu sem vínculo com a adição do nome de exibição. |

## Comparação com ravelact

O comando `impact` do [ravelact 0.0.9](https://github.com/wadackel/ravelact/releases/tag/v0.0.9) recebeu o caminho alterado em cada caso. Os seis YAMLs foram usados sem edição, com um repositório Git por par e um único arquivo `.github/workflows/case.yml` em dois commits consecutivos. A análise percorreu as relações de chamada no estado proposto. Como o comando exclui o arquivo fornecido e os repositórios dos casos não continham outros workflows ou ações locais, as listas de consumidores ficaram vazias.

| Caso | Saída do ravelact `impact` | Resultado do Pipeline Impact 0.5.0 |
| --- | --- | --- |
| E02 | [0 workflows e 0 ações locais](ravelact/E02.json). | Perda de precedência dentro do workflow alterado, com alerta R02 e vínculo. |
| E05 | [0 workflows e 0 ações locais](ravelact/E05.json). | Referência à saída sem dependência direta dentro do mesmo workflow, com alerta R06 e vínculo. |
| E09 | [0 workflows e 0 ações locais](ravelact/E09.json). | Alerta R02 preexistente no workflow alterado, sem vínculo com a adição do nome. |

## Comparação com actionlint

A rodada original usou [actionlint 1.7.12](https://github.com/rhysd/actionlint/releases/tag/v1.7.12), com ShellCheck e Pyflakes desativados. Os [registros de execução](actionlint/comparacao.json) incluem os comandos, os diagnósticos e os códigos de saída das seis análises.

| Caso | Achados na versão anterior | Achados na versão proposta |
| --- | --- | --- |
| E02 | [0](actionlint/E02-before.stdout.json) | [0](actionlint/E02-after.stdout.json) |
| E05 | [0](actionlint/E05-before.stdout.json) | [1](actionlint/E05-after.stdout.json), `expression`, linha 21, coluna 21. |
| E09 | [0](actionlint/E09-before.stdout.json) | [0](actionlint/E09-after.stdout.json) |

O gawd localizou as diferenças de configuração e o actionlint encontrou a referência inválida do E05 na nova versão. O Pipeline Impact reuniu a mudança e a consequência observada dentro de cada workflow, distinguindo os alertas novos do alerta preexistente. A execução do ravelact documenta o retorno do comando `impact` para o arranjo dos três casos, que ficaram restritos a mudanças internas de um único workflow. Ela não avalia a detecção de alcance entre arquivos.

## Reprodução

As versões, o SHA-256 do executável do ravelact e os hashes dos YAMLs estão em [execucao.json](execucao.json). Da raiz do repositório, com Python 3.12 e as dependências registradas, execute:

```sh
python -m pip install gawd==1.1.1 ruamel.yaml==0.19.1
for caso in E02 E05 E09; do
  par="evaluation/0.5.0/casos/$caso"
  python -m gawd --json "$par/before.yml" "$par/after.yml"
done
```

Para o ravelact, instale o binário oficial 0.0.9 para Linux x86_64, conferindo seu SHA-256. Com `ravelact` no `PATH`, execute da raiz do repositório:

```sh
protocolo="$(pwd)/evaluation/0.5.0"
execucao=$(mktemp -d)
for caso in E02 E05 E09; do
  repo="$execucao/$caso"
  caminho=".github/workflows/case.yml"
  mkdir -p "$repo/.github/workflows"
  git -C "$repo" init -q
  for revisao in before after; do
    cp "$protocolo/casos/$caso/$revisao.yml" "$repo/$caminho"
    git -C "$repo" add "$caminho"
    git -C "$repo" -c user.name=Evaluation -c user.email=evaluation@example.invalid commit -qm "$revisao"
  done
  printf '\n%s\n' "$caso"
  (cd "$repo" && git diff --name-only HEAD^ HEAD | ravelact impact --format json)
done
```
